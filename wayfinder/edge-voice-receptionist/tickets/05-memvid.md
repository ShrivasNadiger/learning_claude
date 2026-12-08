---
title: "What does Memvid .mv2 support for building, incremental rebuild and retrieval latency on edge hardware?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# What does Memvid .mv2 support for building, incremental rebuild and retrieval latency on edge hardware?

## Question

How is an .mv2 file built from documents, which embedding models does it use or allow (and can they run on-device), can it be updated incrementally or must it be rebuilt, what is retrieval latency at small-business scale, does its SDK run on ARM64/Jetson, and what is its licence?

## Resolution

**Yes, with conditions: Memvid v2 (.mv2, Rust core, Apache-2.0) works as the Knowledge Pack only as full rebuild → new file → swap between calls, never in-place edits of the live pack.** The single file holds compressed chunks, BM25, HNSW vectors, time index and WAL; the QR-in-video v1 is deprecated. Offline build works: Python `put_file` reads PDF/DOCX/XLSX/PPTX (not HTML/MD/CSV); fixed ~1,200-char chunking, so pre-chunk ourselves; local ONNX embeddings (BGE-small default) with weights preloaded (`MEMVID_MODELS_DIR`, `MEMVID_OFFLINE=1`). Must override: telemetry on by default (`MEMVID_TELEMETRY=0`), and semantic search auto-enables only with `OPENAI_API_KEY`, so pin the local model and search mode explicitly. 50 MB content cap without a memvid.com ticket (pack est. 3–15 MB). Updates: deletes are tombstones, `vacuum()` doesn't shrink, write-path bugs, cross-version open hang (#225); exclusive writer / shared reader locks. Retrieval est. 10–30 ms incl. CPU query embedding (vendor: <1 ms/1k docs); its "hybrid" is vector re-rank of lexical hits, so run lexical + vector separately and fuse ourselves; exact-keyword drop bug (#265); Python `find()` holds the GIL, so retrieval runs in its own process. **Main risk: project health**: no code release since 2026-05-27, ~20 unmerged fix PRs, 19 unpatched dependency advisories (1 critical); pin 2.0.160, vendor the sdist, put a thin retrieval interface in front (LanceDB / sqlite-vec swap-in). Lifecycle: sandboxed builder parses + chunks → writes new .mv2 → verifies + runs 20–50 golden questions → atomic rename → Knowledge Pack process swaps when no call is active, keeps previous for roll-back. Unmeasured: Linux latency and 500-page rebuild time (local Windows build failed with a Tantivy access error).

Findings: branch [`research/memvid`](https://github.com/ShrivasNadiger/learning_claude/blob/research/memvid/research/memvid.md) → `research/memvid.md`
