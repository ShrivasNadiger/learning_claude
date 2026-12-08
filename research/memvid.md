---
title: "Memvid .mv2: building, incremental rebuild and retrieval latency on edge hardware"
ticket: wayfinder/edge-voice-receptionist/tickets/05-memvid.md
date: 2026-12-09
status: findings
---

# Memvid `.mv2` as the Knowledge Pack

**How claims are labelled**

- **[M]** measured or observed: by the cited source, or by me where marked "(here)".
- **[C]** claimed by the project in its docs, README or release notes.
- **[S]** read directly in the source code. Mostly this is the `memvid-sdk` 2.0.160 sdist, which bundles `memvid-core` and the Python bindings.
- **[E]** my estimate, with the reasoning shown.

**Version looked at:** `memvid-sdk` 2.0.160 (PyPI) and `memvid-core` 2.0.140 (crates.io), both released 2026-05-27. Both are still the latest releases on 2026-12-09.

## Verdict

**Memvid v2 (`.mv2`) works as the Knowledge Pack, with conditions.** For a single small business it does what we need:

- **It runs fully offline.** Core, Python SDK and CLI are all Apache-2.0. It has local BM25 and local HNSW vector search, local ONNX embeddings (BGE-small by default), and wheels for Linux x86_64 and aarch64.
- **The pack stays small.** 50–500 pages should come to roughly 2–15 MB [E].
- **Retrieval should be a few milliseconds.** The vendor claims under 1 ms for 1K docs and under 10 ms for 100K docs [C]. Add about 5–20 ms on the CPU to embed the query [E]. That leaves a wide margin inside our ~100 ms retrieval budget.

Nothing was measured on Linux yet. The one measurement attempted here, on the Windows dev box, failed (see §4).

These are the gaps we have to design around. None of them blocks the plan, but each one rules something out:

1. **Don't edit the live pack in place.** Incremental `put`/`update`/`remove` exist, but they are where the open bugs are:
   - a WAL checksum bug after region growth, fixed in 2.0.140, with a follow-up PR (#267) still open;
   - `vacuum()` does not reclaim space (open PR #239);
   - deletes are soft (tombstones), so the file only grows;
   - a file made with an older SDK version hung on open with a newer one (#225).

   **Always rebuild a fresh `.mv2` from source and swap it in between calls.** At our scale a rebuild should take seconds to a minute [E].
2. **One writer per file, and readers block writers.** Readers take a shared OS lock and writers an exclusive one [S]. So never write to the file the agent is reading. Build into a separate file.
3. **A free-tier cap is enforced in code.** A file is capped at **50 MB of frame payload** unless a capacity ticket signed by memvid.com is applied [S]. The docs say "1 GB free" [C]; the code says 50 MB [S]. Our pack is far below 50 MB, so we need no account, API key or network. Still, add a size guard to the build.
4. **The Python SDK sends telemetry by default.** It POSTs command events with a hashed machine ID to `memvid.com/api/analytics/ingest` unless `MEMVID_TELEMETRY=0` [S]. Set that variable and also firewall the egress.
5. **Embeddings and search modes need explicit settings.** By default, embeddings and semantic search turn on only if `OPENAI_API_KEY` is set [S]. We must pin a local model (`bge-small`), set `MEMVID_MODELS_DIR`, pre-seed the model files and set `MEMVID_OFFLINE=1`. The SDK's "hybrid" mode is **lexical candidates re-ranked by vector**, not a true fusion [S]. A lexical sketch prefilter can also drop exact matches (#265).
6. **Python `find()` holds the GIL.** Only `put_many` releases it [S]. Run retrieval in a **separate Knowledge Pack process**, not inside the Pipecat process, so a search or query embedding never stalls audio frames.
7. **Project health is the biggest risk.** There has been no code release since 2026-05-27, about 20 PRs sit unmerged (WAL fixes, security bumps), and 19 dependency advisories (#260) are unpatched. Pin the version, keep the sdist, and be ready to build from source. Put a thin `KnowledgePack.search()` interface in front, so LanceDB or sqlite-vec can replace it (§6).

**Recommended approach.** Make the pack an immutable, versioned build artifact:

- parse the documents ourselves in a sandboxed builder process;
- write a fresh `.mv2` with BM25 plus BGE-small vectors;
- verify it and run golden questions against it;
- switch an atomic `current` pointer between calls;
- keep the previous pack for roll-back.

The full recipe is in §7.

---

## 1. What `.mv2` is

**Memvid v1 is a different product.** v1 was the 2025 Python library that encoded text chunks as QR codes in MP4 video, released as v0.1.x in May–June 2025. It is **deprecated**: "If you are referencing QR codes, you are using outdated information" [C, README]. v2, released 2026-01-05, is a Rust rewrite with a new binary single-file format. The changelog says it "Removed … QR code video encoding" [C]. Everything below is about v2 / `.mv2`.

**File layout** [C, MV2_SPEC.md v2.1]. One file contains:

| Section | Contents |
|---|---|
| 4 KB header | Magic `MV2\0` |
| Embedded WAL | 1–64 MB, sized by capacity |
| Data segments | Zstd- or LZ4-compressed "frames" |
| Lex index | Tantivy, BM25 |
| Vec index | HNSW, cosine distance, M=16, ef_construction=200 |
| Time index | Chronological order of frames |
| TOC footer | Segment checksums (SHA-256 / BLAKE3) |

**Frames.** A frame is one stored item [C, MV2_SPEC.md]. It holds:

- a `uri` (`mv2://path`);
- a title;
- a timestamp;
- tags or metadata as key/value pairs;
- a status (active or tombstoned);
- a payload checksum.

Long text is split into chunks automatically, and each chunk can have its own embedding [S].

The spec promises "no `.wal`, `.lock`, `.shm` … sidecar files. Ever." In practice, parallel ingestion writes a temporary `<name>.manifest.wal` next to the file and cleans it up on close [S, `lib.rs`]. I observed this file here (Windows) [M]. Build in a staging directory.

**Other features** [C/S]:

- time-travel queries (`as_of_frame`, `as_of_ts`);
- ACL-scoped retrieval;
- optional AES-256-GCM encryption (`.mv2e`);
- Ed25519-signed tickets;
- CLIP and Whisper (feature-gated).

None of these are needed for the Knowledge Pack.

**SDKs and maturity** [C, README; registries]:

| Package | Version (2026-12) | Notes |
|---|---|---|
| `memvid-core` (Rust, crates.io) | 2.0.140, 2026-05-27 | The only code in the GitHub repo. About 34K downloads. |
| `memvid-sdk` (PyPI) | 2.0.160, 2026-05-27 | PyO3 bindings plus a Python layer. Wheels: manylinux_2_35 x86_64 (glibc ≥ 2.35, i.e. Ubuntu 22.04+), manylinux_2_28 aarch64, macOS, Windows. Binding source ships only in the sdist. |
| `@memvid/sdk`, `memvid-cli` (npm) | 2.0.160 | Prebuilt binaries for linux-x64, linux-arm64, darwin, win32-x64. |

v2 is under a year old. All the version numbers are 2.0.x, and SDK and core versions are numbered differently. Judge maturity as **early**.

## 2. Building a pack

**Input types.**

- **Python `put_file()`** handles PDF, DOCX, XLSX and PPTX through `pypdf`, `python-docx`, `openpyxl` and `python-pptx` (the `[documents]` extra) [S]. A PDF becomes one frame per page, with `page_number` in the metadata; a DOCX becomes one frame; a sheet or slide becomes one frame each.
- **PDF fallback.** If `pypdf` fails, the Rust `pdf_extract` path stores the PDF as one frame [S]. That frame holds the PDF bytes, which counts against the 50 MB cap (§3).
- **No HTML, Markdown or CSV reader.** Pass these as `text=`. Markdown tables and code blocks get structure-aware chunking [S].
- **CLI `put --input`** documents `.txt`, `.pdf` and stdin [C].

**Chunking.** Text of 2,400 characters or more is split into chunks of about 1,200 characters. Markdown tables are split between rows, with the header repeated in each chunk [S, `memvid/chunks.rs`]. Chunk size is a crate-private constant, so **it cannot be configured**. To control chunking, pre-chunk the text ourselves and `put` each chunk as its own frame under 2,400 characters. Give each chunk a URI such as `mv2://kp/<doc>/<n>` and metadata such as `doc_id`, `source` and `page`.

**Embedding models** [C README; S bindings]:

- **Local, through fastembed (ONNX Runtime, CPU):**

  | Model | Dimensions | Size |
  |---|---|---|
  | `bge-small` (BAAI/bge-small-en-v1.5) | 384 | ~120 MB |
  | `bge-base` | 768 | ~420 MB |
  | `nomic` | 768 | ~530 MB |
  | `gte-large` | 1024 | ~1.3 GB |

- **Cloud:** OpenAI (`api_embed` feature).
- **Your own vectors:** the Python layer has embedder classes for OpenAI, Cohere, Voyage, NVIDIA, Gemini, Mistral, Ollama, local HuggingFace sentence-transformers, and a hash embedder. You can also pass precomputed `embeddings=`.
- **Model pinning:** `set_vec_model()` binds a file to one model, and later mismatches fail with `ModelMismatch` [C].

**Offline use** [S, bindings `lib.rs`]:

- fastembed downloads the weights from Hugging Face on first use into `MEMVID_MODELS_DIR` (default `~/.memvid/models`).
- With `MEMVID_OFFLINE=1` and an empty cache it errors out ("allow one connected run…").
- So **pre-seed the model directory in the device image.**
- Embedding is CPU-only through ONNX Runtime; no GPU path is exposed.
- Estimated cost [E: typical ONNX figures for a 33M-parameter model]:
  - about 200–300 MB RAM;
  - about 5–20 ms per short query on one or two cores;
  - about 50–200 chunks/s for build-time batches.

  This is acceptable on spare CPU cores and leaves the 12 GB GPU untouched.
- **Known bug:** `put_many(embedder=…)` loses vectors for documents short enough not to be chunked (#264, open, with a proposed patch). Prefer the core's internal `enable_embedding=True, embedding_model="bge-small"` path, or verify vectors after the build (§7).

**Defaults that phone home or need keys** [S]:

| Default | Effect | What we do |
|---|---|---|
| Embeddings and `find(mode="auto")` | Semantic search turns on only when `OPENAI_API_KEY` is set; otherwise lexical only | Always pass `enable_embedding`, `embedding_model` and `mode` explicitly |
| `MEMVID_API_KEY` | If set, the SDK calls `memvid.com/api/ticket` and `/auth/capacity`, and tracks query usage | Never set it |
| Telemetry (Python `_analytics.py`) | On by default. Batches `{anon_id (SHA-256 of hostname + user + home), file_hash, command, success, timestamp}` to `https://memvid.com/api/analytics/ingest` every 5 s, and **falls back to an unverified TLS context** if certifi is missing | `MEMVID_TELEMETRY=0`; the CLI documents the same variable [C] |
| Rust core | Has no telemetry; its only network code is OpenAI embeddings | Nothing needed |

## 3. Updating, concurrency, crash safety, size

**Incremental updates exist** [S/C]:

- `put` / `put_many` append frames;
- `update_frame` replaces a payload and keeps the URI;
- `remove(frame_id)` soft-deletes: a tombstone "remains in the file for audit purposes";
- `correct()` adds boosted correction frames;
- `vacuum()` rewrites the active frames.

The frames themselves are append-only and immutable.

**Why not to rely on them for the Knowledge Pack:**

- **Tombstones and superseded frames stay in the file.** `vacuum()` rebuilds the indexes but "never truncated the file" (PR #239, open since 2026-07) [M by PR author].
- **WAL bugs.** WAL corruption after region growth (#230) was fixed in 2.0.140. A follow-up, "Preserve pending WAL records at the end of the region" (#267), is open, as are batch-mode WAL replay fixes (#249).
- **Version upgrades.** A file made with 2.0.152 hung forever on open with 2.0.159 on a 4 GB ARM64 box (#225, open) [M by reporter]. Rebuilding from source with the deployed SDK version removes this risk.
- **Rebuilds are cheap.** The docs claim `put_many` ingests 500–1,000 docs/s, while single `put` runs at 1–10 docs/s [C, FAQ]. Embedding time dominates [E]. So a 500-page pack should rebuild in well under a minute on CPU [E].

**Concurrency.**

- The docs say "multiple readers allowed simultaneously; single writer; writers use OS-level exclusive locks" [C, FAQ].
- In code, `open()` takes an **exclusive** `fs2` lock and `open_read_only()` takes a **shared** lock [S, `lock.rs`, `lifecycle.rs`]. A writer therefore can't open a file that the agent is reading.
- Read-only open still opens the file read+write at the OS level [S]. The file must not be on a read-only mount, though the handle won't mutate it.
- Concurrent writers are an open feature request (#218).
- **Building into a new file avoids all of this.**

**Crash safety and versioning** [C/S]:

- The embedded WAL is replayed on open.
- Commits rewrite the TOC footer and header and then `fsync`.
- Every segment is checksummed.
- `verify(deep=True)` and `doctor()` exist.
- Inside a file, time-travel (`as_of_*`) gives history.

For whole-pack versioning, the file-per-version approach (§7) is simpler and is what roll-back needs.

**Size and the capacity cap** [S, `types/common.rs`, `memvid/mutation.rs`, bindings `lib.rs`]:

- Every file has a tier derived from its WAL size: Free = 50 MB, Dev = 2 GB, Enterprise = 10 GB.
- A new file is Free.
- A put fails with `CapacityExceeded` when the **payload region** would pass the limit, unless a ticket raises it.
- Signed tickets come from memvid.com and need an API key and network access.
- An unsigned `apply_ticket` still exists but is deprecated.
- The Python error text says "exceeds 1GB free tier limit", and the docs FAQ lists Free as 1 GB [C]. The code says 50 MB. Treat the 50 MB in the code as the real limit.

**Estimated pack size for 50–500 pages** [E]:

- **Text.** About 3 KB per page, roughly 0.15–1.5 MB, which zstd shrinks to about 0.1–0.6 MB. Only the payload counts against the cap.
- **Vectors.** About 1,300 chunks × 384 × 4 B ≈ 2 MB, plus the HNSW graph.
- **Tantivy index.** About 1–3 MB.
- **WAL.** 1–4 MB.
- **Total:** about 3–15 MB.

Storing raw PDF bytes (the fallback path) or images could approach 50 MB, so feed extracted text only.

## 4. Retrieval

**Modes in the Python `find()`** [S, bindings `lib.rs`]:

- `lex`: Tantivy BM25 over body, title, URI and tags.
- `sem`: HNSW cosine search. The query is embedded by the core's fastembed model, auto-detected from the file's embedding identity, or by a passed `query_embedding` / `embedder`.
- `hybrid` / `auto`: BM25 top-k, then re-scored with vector similarity. It falls back to pure vector search **only when BM25 returns nothing**.

There is no cross-encoder reranker [S] and no RRF-style fusion in this path [S]. For phone calls, STT errors and paraphrases ("what time do you open Sunday") may give BM25 hits that are wrong, which then just get re-ordered. Mitigation [E]: run `lex` and `sem` separately and fuse them ourselves with RRF over k≈5 each; this costs about 2× a few ms. Also store each FAQ as a frame whose `search_text` includes the question's paraphrases.

**Filters** [S/C]:

- `scope`: a URI-prefix filter, e.g. `mv2://kp/faq/`;
- `as_of_frame` / `as_of_ts`;
- ACL context;
- `adaptive` / `min_relevancy` cut-offs.

There is no arbitrary metadata-equality filter in Python `find()`. Encode categories in the URI path. Tags are indexed in the lexical index.

**Known retrieval bug.** The lexical "sketch" prefilter can drop documents that contain the exact query token before BM25 runs. `no_sketch` exists in the core but the Python SDK does not expose it (#265, open) [M by reporter]. Include exact-term cases (clinic name, doctor names, service names) in the golden-question test.

**Latency.**

- **README:** "0.025 ms P50 / 0.075 ms P99" [C]. No method is given; memvidbench reports only LoCoMo accuracy. Treat it as marketing.
- **Docs FAQ:** search under 1 ms for 1K docs and under 10 ms for 100K docs [C].
- **Our estimate for about 1–2K chunks** [E]:
  - BM25 plus HNSW: about 1–5 ms;
  - query embedding (BGE-small, CPU): about 5–20 ms;
  - Python and IPC overhead: about 1–2 ms;
  - **time to top-k: about 10–30 ms p50.**

  That fits well within the ~100 ms budget. Opening the file and loading the HNSW and Tantivy indexes happens once per activation, not per query.
- **Memory** [E]: the pack is memory-mapped or read into RAM (well under 50 MB), plus about 250 MB for the ONNX embedder. All of it is CPU RAM, no GPU.
- **Measured here [M]:** on Windows 10 x64 with Python 3.12 and `memvid-sdk` 2.0.160, `put_many` failed with `MV999: Tantivy error: … Access is denied (os error 5)` on every attempt: 100 and 1,500 synthetic docs, with and without parallel segments, and with lex nominally disabled. This looks related to Windows Tantivy temp-dir handling (#215, fixed in 2.0.140, though apparently not fully). Linux is the target, so this is not a blocker. But **I have no measured Linux latency**; that is the first prototype task.

**GIL.** Only the `put_many` path calls `py.allow_threads` [S]. `find()` and query embedding run while holding the GIL. In the same process as Pipecat, a 10–20 ms embed would pause every Python thread, including audio frame handling. Put retrieval in a separate process behind a local socket, and keep one warm read-only handle in it.

## 5. Licence, health, platforms

**Licence.** Apache-2.0 for the core (GitHub, crates.io), the PyPI SDK (sdist `LICENSE`, classifiers) and the npm packages. Commercial use is allowed [C].

- The commercial lever is the **capacity tier and ticket system** (50 MB free). It is not the licence, and at our size it doesn't affect us.
- Under Apache-2.0 we may legally patch or rebuild the SDK if we ever need to.
- Do not set `MEMVID_API_KEY`. That brings in subscription checks that can block writes when a plan lapses [S].

**Health** (GitHub API, 2026-12-09) [M]:

- 17.4K stars.
- Two main maintainers (`sharafdin`, `Olow304`), about 10 contributors in total.
- Last code commit and release: 2026-05-27. Only README edits since (July).
- 46 open issues and PRs. Since June, community PRs have queued up unmerged: WAL fixes (#231, #249, #267), vacuum (#239), and dependency security bumps (#256, #261–263). The bumps cover 19 advisories in zip/zstd, 1 critical (#260), plus lopdf, quick-xml and calamine (#242).
- The PyPI sdist contains a test script with a hard-coded Gemini API key (`bindings/python/testing_chunk.py`). That is a release-hygiene signal.

**Assessment:** usable and Apache-licensed, but maintenance looks stalled. Plan to pin, vendor and possibly fork.

**Platforms:**

- **Linux x86_64:** the wheel is manylinux_2_35, so it needs glibc ≥ 2.35 (Ubuntu 22.04+, Debian 12+) [M, PyPI file list].
- **Linux aarch64:** wheel manylinux_2_28; npm `linux-arm64` binaries exist. The docs list "Linux (x86_64 and ARM64)" [C].
- fastembed / ONNX Runtime support aarch64 in general, but I could not confirm that the aarch64 wheel ships the `fastembed` feature [unverified].
- Windows ships without fastembed ("CRT mismatch" comment in `Cargo.toml`) [S], and failed in the test above [M].

## 6. Alternatives (brief, if Memvid falls short)

| Option | Why it might replace Memvid | Trade-off |
|---|---|---|
| **LanceDB** (Apache-2.0, embedded) | Vector plus full-text search with hybrid and RRF reranking; table versions with `checkout`/`restore` give roll-back natively; multi-reader | A directory, not one file; larger dependency |
| **sqlite-vec + SQLite FTS5** (MIT/Apache, single file) | One `.db` file; SQLite WAL gives readers alongside a writer; BM25 via FTS5; tiny footprint; very mature storage layer | Fusion, chunking and embedding are ours to write; sqlite-vec is brute-force (fine at ~2K chunks) |
| **Chroma** (Apache-2.0) | Familiar API, local persistent mode | Heavier (SQLite plus HNSW plus server-ish design); no lexical BM25 by default |

All three sit behind the same `KnowledgePack.search(query, k) -> [chunk]` interface. The build pipeline (our own parsing, chunking and BGE-small embedding) and the activation scheme in §7 carry over unchanged.

## 7. Recommended Knowledge Pack build, update and activation

1. **Source of truth.** Keep this outside Memvid:
   - the uploaded files;
   - an FAQ table (question, paraphrases, answer);
   - a manifest with a version number and content hashes.

   The admin web UI edits this. The `.mv2` is a derived artifact and is never edited in place.
2. **Builder.** Run it as a separate, low-priority (`nice`) process, sandboxed with no network, `MEMVID_TELEMETRY=0` and `MEMVID_OFFLINE=1`:
   1. Parse the documents ourselves (pypdf / python-docx / BeautifulSoup / markdown). This avoids the vulnerable Rust parsers (#242, #260) and the raw-PDF fallback. Normalise the text.
   2. Chunk to about 500–900 characters with heading context, each chunk under 2,400 characters so Memvid doesn't re-chunk it. Make **one frame per FAQ entry**, with `search_text` = question + paraphrases + answer.
   3. `create` → `put_many` with `enable_embedding=True, embedding_model="bge-small"` → `set_vec_model` → `seal()`. Write into `packs/staging/<ver>.mv2`. URIs: `mv2://kp/faq/<id>` and `mv2://kp/doc/<doc>/<n>`. Metadata: `doc_id`, `source`, `page` and `content_hash`.
   4. **Verify:**
      - `verify(deep=True)`;
      - frame count = expected chunk count;
      - every frame has a vector (guards against #264);
      - file size well below 50 MB, so the build fails loudly near the cap.
   5. **Golden questions.** Run 20–50 admin-approved Q→expected-URI checks in both `lex` and `sem`, including exact-name queries (guards against #265). Require top-3 recall ≥ a set threshold and p95 latency under 50 ms.
   6. On pass, `rename()` the file atomically to `packs/<ver>.mv2` and mark it *ready*.
3. **Activation between calls.** The Knowledge Pack service (a separate process with one warm read-only handle) is told "ready <ver>". When the call state is idle:
   1. open the new pack read-only;
   2. run a warm-up query;
   3. swap the handle;
   4. close the old one;
   5. atomically repoint the `packs/current` symlink, so a restart loads the same pack.

   If a call starts mid-swap, finish the swap afterwards. The old handle stays valid until it is closed.
4. **Roll-back.** Keep `current` and `previous` (or the last N). Roll-back = repoint to `previous` and send the same idle-time swap.
5. **Query path per turn.**
   1. Pipecat sends the query to the KP service over a Unix socket.
   2. The service embeds it (BGE-small, CPU).
   3. It runs `lex` k=5 and `sem` k=5, fused with RRF.
   4. It returns the top 3–5 chunks with URI and source.

   Target ≤ 30 ms p50 [E]. Filler speech covers any outlier.
6. **Version pinning.** Pin `memvid-sdk==2.0.160`, or a patched fork that carries #264, #265 and the security bumps. Store the sdist and the BGE-small ONNX files in the device image. Every SDK upgrade triggers a full rebuild rather than reopening old files (#225).

## Open questions

- **Linux latency and build time, measured:** p50/p95 `find` on the RTX 3060 box's CPU for about 1.5K chunks, cold and warm open, rebuild time for 500 pages. This is the first prototype task; the Windows attempt failed.
- **aarch64 embeddings:** does the aarch64 wheel include fastembed (local embeddings)? This matters only if ARM returns as a target.
- **Fork or wait:** fork and apply the open fixes (#264, #265, #267, #260), or wait on upstream? It depends on whether maintenance resumes. Watch the repo through Q1 2027.
- **Retrieval quality:** is BGE-small good enough on Indian-English STT output (names, local place names), or should we use bge-base (768-d, about 3× slower embedding)? Decide on the golden-question set.
- **The cap:** confirm with Memvid (contact@memvid.com) whether the 50 MB vs 1 GB free-tier gap is intended. It doesn't matter at our size, but it matters if packs ever carry images or audio.

## Sources

- Memvid repo, README (SDK table, feature flags, embedding models, file format, v1 deprecation): https://github.com/memvid/memvid
- MV2 file format spec v2.1: https://github.com/memvid/memvid/blob/main/MV2_SPEC.md
- CHANGELOG (v2.0.0 Rust rewrite, QR removal): https://github.com/memvid/memvid/blob/main/CHANGELOG.md
- Releases and commits (GitHub API): https://api.github.com/repos/memvid/memvid/releases , https://api.github.com/repos/memvid/memvid/commits
- `memvid-sdk` on PyPI (versions, wheels, licence) and sdist 2.0.160 (source read: `bindings/python/src/lib.rs`, `memvid_sdk/__init__.py`, `memvid_sdk/_analytics.py`, `memvid_sdk/embeddings.py`, `crates/memvid-core/src/{lock.rs, memvid/lifecycle.rs, memvid/mutation.rs, memvid/chunks.rs, memvid/ticket.rs, types/common.rs}`): https://pypi.org/project/memvid-sdk/
- `memvid-core` on crates.io: https://crates.io/crates/memvid-core
- npm `memvid-cli` and `@memvid/sdk`: https://www.npmjs.com/package/memvid-cli , https://www.npmjs.com/package/@memvid/sdk
- Docs FAQ (tiers, concurrency, performance claims, platforms): https://docs.memvid.com/faq/general
- Docs CLI reference: https://docs.memvid.com/cli/index
- v1 deprecation notice: https://docs.memvid.com/memvid-v1-deprecation
- memvidbench (LoCoMo accuracy only): https://github.com/memvid/memvidbench
- Issues and PRs: #264 https://github.com/memvid/memvid/issues/264 , #265 https://github.com/memvid/memvid/issues/265 , #225 https://github.com/memvid/memvid/issues/225 , #230 https://github.com/memvid/memvid/issues/230 , #267 https://github.com/memvid/memvid/pull/267 , #239 https://github.com/memvid/memvid/pull/239 , #249 https://github.com/memvid/memvid/pull/249 , #218 https://github.com/memvid/memvid/issues/218 , #215 https://github.com/memvid/memvid/issues/215 , #207 https://github.com/memvid/memvid/issues/207 , #242 https://github.com/memvid/memvid/issues/242 , #260 https://github.com/memvid/memvid/issues/260
- Alternatives: LanceDB https://lancedb.github.io/lancedb/ , sqlite-vec https://github.com/asg017/sqlite-vec , Chroma https://docs.trychroma.com/
