---
title: "Cascade models: streaming STT, tool-calling LLM and TTS that fit 8GB"
ticket: wayfinder/edge-voice-receptionist/tickets/02-cascade-models.md
date: 2026-12-09
status: findings
---

# Cascade models for the Edge Voice Receptionist

The question: which streaming STT, 3–4B tool-calling LLM and streaming TTS fit together in ≤ 8GB on a Jetson Orin Nano Super 8GB or an RTX 4060 8GB, and can they hit p50 < 1 s / p95 < 1.5 s from end of Caller speech to first agent audio?

**How the numbers are labelled.** Every number has a tag:
- **[M]**: measured by the cited source on the named hardware.
- **[V]**: a vendor's or author's own claim, or self-reported benchmark (not independently reproduced).
- **[E]**: my estimate, with the reasoning shown.

## Recommendation

1. **Default stack (both hardware options):** **NVIDIA `nemotron-speech-streaming-en-0.6b`** (cache-aware streaming RNNT) for STT → **Qwen3.5-4B** in non-thinking mode, INT4 (llama.cpp Q4_K_M or TensorRT Edge-LLM INT4 AWQ) for the LLM → **Kokoro-82M** for TTS. Licences: NVIDIA Open Model License, Apache-2.0, Apache-2.0. Fallback LLM: **Qwen3-4B-Instruct-2507**. It is the best 3–4B *commercially licensed* model on the official BFCL V4 table (35.68 %), and it has measured Jetson runtime numbers.
2. **The RTX 4060 meets the latency target with margin. The Jetson Orin Nano Super does not, with a 4B model.**
   - RTX 4060: about 0.5–0.6 s [E] before the endpointing wait. It also has spare memory, roughly 6–6.5 GB used of 8 GB [E].
   - Jetson: about 1.1–1.4 s [E] with a 4B model, because prefill there is only about 1,200 tok/s [M on the Orin NX 16GB, which has the same GPU]. Memory is also tight, about 7–7.5 GB of the 7.4 GB the OS leaves usable [E].
   - To reach p50 < 1 s on the Jetson you need at least two of these: (a) a 2B-class LLM such as Qwen3.5-2B, measured at 99.5 ms prefill for 62 tokens and 30 tok/s decode on Orin Nano [M]; (b) prompt and KV-prefix caching, so that only the retrieved chunks and the Caller turn are prefilled each turn; (c) a RAG budget of about 300 tokens; (d) TTS started on the first short clause.
   - **Input for tickets 04 and 10:** prefer the RTX 4060 mini-PC unless the Jetson can be proven on a prototype.
3. **STT on 8 kHz is the biggest accuracy risk, not latency.**
   - Every candidate model expects 16 kHz input, so the line audio must be upsampled.
   - The only real-phone-line test found (Telnyx, 8 kHz, Oct 2026) puts Parakeet v3 at 26.6 wrong words per 100 on medical-vocabulary calls, against 15.7 for the best cloud engine [M, vendor-run]. A simulated G.711 test found that the best models lose ≤ 0.3 WER points going from 16 to 8 kHz [M, third party].
   - **Action:** budget an 8 kHz evaluation, and possibly a fine-tune or vocabulary biasing, on real modem recordings before committing. This belongs in ticket 12, the modem prototype.
4. **Tool calls cannot fit inside 1.5 s on either box once the LLM has to emit JSON, wait for MCP, then prefill again.** The map's filler-speech rule ("never more than ~1.5 s of dead air") is mandatory, not optional. Recommendation: a canned filler clip such as "Let me check that for you" plays the moment a tool-call token is detected.
5. **Reject for this build:**
   - Kyutai STT 1B and 2.6B: 0.5 s and 2.5 s built-in delay [V].
   - Orpheus 3B TTS and Kyutai TTS 1.6B: these are billion-parameter LLM-sized models that compete with the LLM for the 8 GB.
   - xLAM-2-3b and other CC-BY-NC models: non-commercial licence.
   - Thinking-only small models (e.g. Nanbeige4-3B-Thinking): their reasoning tokens blow the TTFT budget.
   - Whisper as the *streaming* STT: it is not natively streaming. Keep it only as an offline re-transcription option.

## 1. Streaming STT candidates

All of these models take 16 kHz mono input. 8 kHz telephone audio has to be resampled to 16 kHz, and the 4–8 kHz band will be empty.

| Model | Params / footprint | Streaming latency (algorithmic) | English accuracy | 8 kHz / telephone evidence | Edge runtime | Licence |
|---|---|---|---|---|---|---|
| **nemotron-speech-streaming-en-0.6b** (NVIDIA, cache-aware FastConformer-RNNT) | 0.6B. FP32 weights ≈ 2.4–2.5 GB [M, paper: 2.47 GB]. int8 1.28 GB, int4 0.67 GB [M] | Chunk 80 / 160 / 560 / 1120 ms (selectable at runtime) [V] | Avg WER 8.43 / 7.67 / 7.07 / 6.93 % at those chunk sizes [V, model card]. int4 ONNX on CPU: 8.20 % at 0.56 s delay, RTFx 7.2 on 32 EPYC cores [M] | Fisher and Switchboard (telephone corpora) are in the training data [V]. No 8 kHz WER published | NeMo (PyTorch), ONNX Runtime, NeMo-Speech.cpp GGUF q8_0. Riva/NIM on Jetson Orin is claimed, but no Orin Nano numbers found | NVIDIA Open Model License (commercial use allowed) |
| **parakeet-unified-en-0.6b** (NVIDIA, Apr 2026) | 0.6B, ≈ same as above [E] | 0.16–2.08 s (chunk + right context) [V] | 5.91 % offline. 6.52 % at 0.56 s. 7.35 % at 0.24 s. 8.44 % at 0.16 s [V]. Outputs punctuation and capitalisation | None published | NeMo | NVIDIA Open Model License |
| **parakeet-tdt-0.6b-v3** (offline, but fast; run on endpointed segments) | 0.6B | Not streaming. One shot per segment once the Caller stops | Open ASR avg 6.05 % for v2 [M, leaderboard] | Telnyx, real phone line at 8 kHz: 7.5 (live consultations), 5.7 (file), **26.6 on medical-vocabulary phone calls** (best cloud engine 15.7) [M, vendor-run]. Same test: time to first words 6.7 s in Telnyx's live harness, which reflects their setup, not the model | NeMo, sherpa-onnx | CC-BY-4.0 |
| **Moonshine v2 Streaming** (Tiny 34M / Small 123M / Medium 245M) | < 1 GB, CPU-class | Response latency 50 / 148 / 258 ms after end of speech, **on an Apple M3** [M, paper] | Open ASR avg 12.01 / 7.84 / 6.65 % [V] | None. Card warns of hallucinations and repeats on short or noisy segments [V] | Own C++/ONNX library; runs on CPU, which frees the GPU | MIT (model card) |
| **Kyutai STT** (stt-1b-en_fr / stt-2.6b-en) | 1B / 2.6B | **0.5 s / 2.5 s built-in delay** [V] | Not compared here | 1B fine-tuned on Fisher (telephone) [V] | Rust server, PyTorch, MLX | CC-BY-4.0 weights |
| **Whisper large-v3-turbo / faster-whisper / whisper.cpp** | 0.8B (turbo). base.en ~200 MB under whisper.cpp | Not streaming. Chunked re-decoding only. Whisper large-v3 response latency 11.3 s on M3 vs 258 ms for Moonshine Medium [M, Moonshine paper] | — | Telnyx 8 kHz file test: 9.9 wrong words per 100 vs Parakeet v3 5.7 [M, vendor-run]. Stork simulated G.711: Whisper large-v3 6.1 % (phone line), 8.1 % (phone line + noise) [M, third party] | whisper.cpp CUDA on Orin Nano: "~300 ms for 3 s audio" (base.en) [V, hobby repo, unverified] | MIT |

**STT pick:** nemotron-speech-streaming-en-0.6b at a 160 ms chunk (7.67 % WER). Run it FP16 on the GPU (≈ 1.2 GB weights + cache [E]), or int8 to save memory on the Jetson. The cache-aware design means the final hypothesis is ready about one chunk after the Caller stops, which is why I estimate STT-final at 150–250 ms. Moonshine v2 Small/Medium on the **CPU** is a good fallback when GPU memory runs short on the Jetson. Its accuracy is worse, and it has no telephone evidence.

## 2. Tool-calling LLM candidates (3–4B class)

BFCL V4 scores come from the official Berkeley Function-Calling Leaderboard CSV, last updated 2026-04-12. Self-reported scores are marked, and BFCL v3 and v4 scores cannot be compared with each other.

| Model | Licence | BFCL (overall) | BFCL detail | Other agent scores | Notes |
|---|---|---|---|---|---|
| **Qwen3.5-4B** (Feb 2026, hybrid Gated-DeltaNet + attention, 262k ctx) | Apache-2.0 | **50.3 (BFCL-V4, self-reported)** [V] | — | TAU2-Bench 79.9 [V] | Thinking mode is the default. **Run with `enable_thinking: False`.** The 50.3 is probably a thinking-mode score, so the non-thinking score is unknown. Only 8 of 32 layers are attention layers, so the KV cache is small [E from architecture]. |
| **Qwen3-4B-Instruct-2507** | Apache-2.0 | **35.68 (FC) / 35.52 (Prompt)** official V4 [M, leaderboard] | Non-live AST 87.88, Live 76.39, Multi-turn 22.12, Irrelevance 84.93 | — | Non-thinking by design. Has measured TensorRT Edge-LLM numbers on Jetson (below). |
| **NVIDIA-Nemotron-3-Nano-4B** (Mar 2026, Mamba-2 hybrid) | NVIDIA Nemotron Open Model License | **61.1 (BFCL v3, self-reported)** [V], not comparable with V4 | — | Tau2 airline / retail / telecom 28.0 / 34.8 / 24.9 (reasoning off) [V] | Card lists Jetson Orin Nano as test hardware [V]. vLLM, TRT-LLM, llama.cpp. Measured on Thor only (NVFP4, which Orin cannot run). |
| **Gemma 4 E4B-it** (4.5B effective, 8B with per-layer embeddings) | Apache-2.0 | not on BFCL | — | Tau2 avg 42.2 % [V] | Native tool use. The 8B total parameters cost memory. E2B is what Jetson hobby stacks use. |
| Gemma 4 E2B-it | Apache-2.0 | not on BFCL | — | — | Hobby Orin Nano Super stack: Q4_K_M ≈ 3 GB, "~500 ms" first token [V, unverified] |
| Arch-Agent-3B | "other" (Qwen2.5-3B base) | 35.36 [M] | MT 34.88 | — | Licence needs legal review |
| xLAM-2-3b-fc-r | **CC-BY-NC-4.0** | 41.22 [M] | MT 58.38 | — | **Not usable commercially** |
| Nanbeige4-3B-Thinking-2511 | Apache-2.0 | 51.40 [M] | MT 51.12 | — | **Thinking model**: reasoning tokens before the answer break the TTFT budget |
| Hammer2.1-3b | — | 29.71 [M] | — | — | |
| Llama-3.2-3B-Instruct | Llama 3.2 Community | 21.95 [M] | Live 58.33, Irrelevance 52.06 | — | Weak irrelevance detection. Poor fit for a strictly on-topic agent |
| Gemma-3-4b-it | Gemma terms | 19.62 [M] | — | — | Superseded by Gemma 4 |
| Phi-4-mini-instruct (3.8B) | MIT | not on the V4 table | — | — | Phi-3.5 3B: 38.1 tok/s on Orin Nano Super, MLC INT4 [M] |

For context, Qwen3-8B (FC) scores 42.57 on BFCL V4 [M]. Self-reported scores for the 2026 4B models (Qwen3.5-4B, Nemotron-3-Nano-4B) look higher than Qwen3-4B-2507, but neither appears on the official V4 table.

### Runtime and speed on target hardware

| Platform | Runtime | Model / quant | Prefill | Decode | GPU memory | Tag |
|---|---|---|---|---|---|---|
| Orin Nano 8GB | TensorRT Edge-LLM 0.9/0.10 | Qwen3-1.7B INT4 AWQ | 61 tok in 63–70 ms. 370 tok in 231.5 ms | 36.5–37.4 tok/s | 2,992–3,286 MB | [M] |
| Orin Nano 8GB | TensorRT Edge-LLM 0.9/0.10 | Qwen3.5-2B (LLM) INT4 AWQ | 62 tok in 99.5–101 ms. 377 tok in 445 ms | 29.6–30.0 tok/s | 3,642–4,176 MB | [M] |
| **Orin NX 16GB** (same 1,024-core / 32-tensor-core Ampere GPU and 102 GB/s as Orin Nano Super) | TensorRT Edge-LLM 0.8/0.9 | **Qwen3-4B-Instruct-2507 INT4 AWQ** | 57 tok in 74.9 ms. **364 tok in 306.8 ms (≈ 1,190 tok/s)** | **30.4–31.6 tok/s** | **4,914–4,921 MB** | [M] (an Orin Nano Super proxy, my inference) |
| Orin Nano Super | MLC INT4 | Llama 3.2 3B / Phi 3.5 3B | — | 43.07 / 38.1 tok/s (a forum re-run measured 39.9 for Llama 3.2 3B) | — | [M, NVIDIA] |
| Orin Nano Super | llama.cpp CUDA | Gemma 4 E2B Q4_K_M | — | "~500 ms" first token | ~3 GB | [V, hobby repo] |
| RTX 4060 Ti 8GB (ref.) | llama.cpp, Llama 2 7B Q4_0 | pp512 3,395 (no FA) / 3,803 (FA) tok/s | tg128 64 tok/s | — | [M, llama.cpp scoreboard] |
| **RTX 4060 8GB** | llama.cpp, 4B Q4_K_M | **≈ 4,000–4,500 tok/s** | **≈ 85–95 tok/s** | ≈ 3–3.5 GB (weights 2.5 GB + 4k ctx KV + buffers) | [E: 4060 Ti numbers scaled by SM count 24/34 for prefill and by bandwidth 272/288 GB/s for decode, × 7/4 for parameter count] |

Runtime notes:
- **llama.cpp** is the simplest common runtime for both boxes: CUDA on both, GGUF, an OpenAI-style server, and tool-call grammars.
- **TensorRT Edge-LLM** has the best measured Jetson numbers. It does not support Qwen3.5-4B on Orin Nano: only up to Qwen3.5-2B is listed, plus Qwen3-4B-2507 on Orin NX.
- **MLC** is NVIDIA's historic Jetson benchmark runtime.
- **vLLM** and **Ollama** add memory overhead. vLLM preallocates a KV pool, which is a poor fit for 8 GB shared memory.
- Open point: with hybrid recurrent models (Qwen3.5, Nemotron-H), KV-prefix reuse across turns works differently than in pure-attention models. Check that the chosen runtime can cache the system prompt and tool-schema prefix for these architectures before relying on it.

## 3. Streaming TTS candidates

| Model | Params / memory | Time to first audio | Output | Runtime | Licence |
|---|---|---|---|---|---|
| **Kokoro-82M** v1.0 | 82M. ≈ 0.75 GB above the CUDA context in Kokoro-FastAPI (3.11 GB loaded minus 2.37 GB floor, on an RTX 4060 Ti 16GB) [M] | ~300 ms first token on GPU (RTX 4060 Ti, chunk 400) [V, Kokoro-FastAPI]. fastkokoro (ONNX): 14-word chunk model call p50 **482 ms (CUDA EP) / 101 ms (TensorRT EP) on a GTX 1650** [M]. Vendor blog: 62–105 ms on RTX 4060 [V, inconsistent]. Picovoice: 3,658 ms "first token to speech" on CPU [M, vendor]; this number includes waiting for whole sentences from the LLM | 24 kHz (downsample to 8 kHz for the line) | PyTorch, ONNX/TensorRT, sherpa-onnx. Kokoro-FastAPI ships an arm64 Jetson image | Apache-2.0 |
| **Piper** (piper1-gpl) | ~60 MB (medium voice) | AGX Orin CPU RTF 0.048 (medium) / 0.22 (high) [M, forum]. Picovoice: 1,720 ms first-byte on CPU [M, vendor] | 16–22 kHz | ONNX on CPU, which frees the GPU | **GPL-3.0** (active fork). Original rhasspy/piper is MIT but archived |
| Kyutai Pocket TTS | ~100M, CPU | ~200 ms to first audio; ~6× real time on 2 cores of an M4 [V] | 24 kHz | Python, CPU | CC-BY-4.0 |
| Kyutai TTS 1.6B (actually 1.8B) | 1.8B | 220 ms from first text token to first audio (server GPU) [V]. Streams *text in* | 24 kHz | Rust/PyTorch | CC-BY-4.0. Too big next to a 4B LLM in 8 GB |
| Orpheus 3B | 3B (Llama backbone) | ~200 ms, ~100 ms with input streaming [V] | 24 kHz | vLLM | Apache-2.0. **Too big**: a second 3B LLM |
| NVIDIA Magpie TTS (NIM / Riva) | Riva 2.24 lists ~8.5 GB unified memory for Magpie [secondary, via search; verify] | 78 ms on A100, 32 ms on L40S [M, NVIDIA] | — | Riva/NIM. Orin Nano support on JetPack 7.2 unconfirmed | NVIDIA licence. Memory rules it out on 8 GB |

**TTS pick:** Kokoro-82M on the GPU, using ONNX + TensorRT where available. Start synthesis on the first clause the LLM emits (about 4–8 words), not the first full sentence. Its quality is good, it is small, and it is Apache-2.0. The 8 kHz phone line hides the quality gap to bigger models anyway. If the Jetson runs out of GPU memory, use Piper or Pocket TTS on the CPU. Note that Piper is GPL-3.0 in its maintained fork, which matters if the device software is distributed.

## 4. Proposed combinations

### Combo A: RTX 4060 8GB mini-PC (recommended)

| Component | Choice | VRAM |
|---|---|---|
| STT | nemotron-speech-streaming-en-0.6b, FP16, 160 ms chunk | ≈ 1.5 GB [E: 1.2 GB weights + cache and activations] |
| LLM | Qwen3.5-4B Q4_K_M, non-thinking, llama.cpp, 8k ctx (fallback: Qwen3-4B-Instruct-2507) | ≈ 3.0–3.5 GB [E] |
| TTS | Kokoro-82M ONNX/TensorRT | ≈ 0.75 GB [M-derived] |
| CUDA contexts / runtime overhead | one per process; keep to 1–2 processes | ≈ 0.5–1 GB [E] |
| **Total** | | **≈ 6–6.5 GB of 8 GB** [E] |

**Latency budget**, from the moment the endpointer declares end of turn to the first audio sample on the line:

| Stage | Estimate | Basis |
|---|---|---|
| STT final transcript | 150–250 ms | [E] one 160 ms chunk + compute (RTFx is high on a GPU) |
| RAG retrieval (Memvid) | 20–50 ms | [E], owned by ticket 05 |
| LLM prefill of new tokens (≈ 500: retrieved chunks + Caller turn; system and tools prefix cached) | 110–130 ms | [E] 500 / ≈ 4,200 tok/s |
| LLM decode to the first speakable clause (≈ 8 tokens) | 90–100 ms | [E] 8 / ≈ 90 tok/s |
| TTS first audio for the clause | 60–150 ms | [E] between the GTX 1650 TensorRT measurement (101 ms) and vendor RTX 4060 claims |
| Device → modem transport (20 ms frames, small jitter buffer, resample) | 40–60 ms | [E], owned by tickets 03 and 12 |
| **Total** | **≈ 0.47–0.74 s** | [E] |

The endpointing hangover (silence wait or semantic turn detection) comes before this, and ticket 07 owns it. With 0.74 s worst case, there is ≈ 250 ms of p50 headroom and ≈ 750 ms of p95 headroom for it.

**Turns that call a tool** take longer. There is a second round trip: the tool-call JSON (≈ 30–50 tokens, ≈ 0.4–0.6 s [E]), then the MCP call, then a second prefill. Expect ≈ 1.2–2 s [E] plus the MCP server time, so play filler speech the moment a tool call is detected.

### Combo B: Jetson Orin Nano Super 8GB (possible only with compromises)

| Component | Choice | Memory (shared CPU+GPU) |
|---|---|---|
| OS + Python runtime + agent core | headless JetPack | ≈ 1.0–1.5 GB [E]. The hobby repo reports 7.4 GB visible to apps [V] |
| STT | nemotron-speech-streaming int8 (GPU), or Moonshine v2 Small on the CPU | ≈ 0.8–1.3 GB [E from 1.28 GB int8 weights] |
| LLM | **Qwen3-4B-Instruct-2507 INT4 AWQ (TensorRT Edge-LLM)**. Alternatively Qwen3.5-2B INT4 to reach the latency target | 4.9 GB [M, on Orin NX] / 3.6–4.2 GB [M, on Orin Nano] |
| TTS | Kokoro-82M (GPU) or Piper (CPU) | ≈ 0.3–0.75 GB / ≈ 0.06 GB |
| **Total** | | **≈ 7.0–8.4 GB with 4B: does not fit reliably.** ≈ 6–7 GB with 2B [E] |

| Stage | 4B estimate | 2B estimate | Basis |
|---|---|---|---|
| STT final | 200–300 ms | 200–300 ms | [E] shared GPU with the LLM. No Orin Nano STT measurement exists |
| RAG retrieval | 30–80 ms | 30–80 ms | [E] Arm CPU |
| LLM prefill, ≈ 500 new tokens | **≈ 420 ms** | ≈ 590 ms (TensorRT Edge-LLM shows 2B prefill at ≈ 850 tok/s for 377 tokens, slower per token than the 4B on Orin NX; a different Qwen3.5 architecture) | [E from M]: 364 tok/306.8 ms (4B on NX); 377 tok/445 ms (Qwen3.5-2B on Nano) |
| LLM decode to the first clause (≈ 8 tokens) | ≈ 260 ms (31 tok/s) | ≈ 270 ms (30 tok/s) | [E from M] |
| TTS first audio | 150–300 ms | 150–300 ms | [E] no Kokoro measurement on Orin Nano exists |
| Transport | 40–60 ms | 40–60 ms | [E] |
| **Total** | **≈ 1.1–1.4 s** | **≈ 1.3–1.6 s** | [E] |

Interpretation:
- The Jetson misses p50 < 1 s, before endpointing, unless the per-turn prefill is cut hard. With ≈ 150 new tokens (short top-1 chunk + Caller turn) the 4B total drops to ≈ 0.8–1.0 s [E].
- Measured TensorRT Edge-LLM prefill on the same board is *better per token for Qwen3-1.7B* (370 tok in 231.5 ms, ≈ 1,600 tok/s; 36 tok/s decode, 3.0–3.3 GB). Qwen3-1.7B scores 28.41 on BFCL V4 [M], the weaker tool-calling option.
- Making the Jetson viable means prototyping with short RAG, prefix caching and Qwen3-1.7B or Qwen3-4B.

## 5. Open questions

1. **Real 8 kHz WER** of nemotron-speech-streaming and parakeet on modem audio, and whether vocabulary biasing (names, services, dates, phone numbers) is available in the streaming RNNT path. Test this in ticket 12.
2. **Non-thinking BFCL score for Qwen3.5-4B**, and the official-leaderboard scores for Qwen3.5-4B, Nemotron-3-Nano-4B and Gemma 4 E2B/E4B. None appears on the 2026-04-12 V4 table. Running BFCL locally on the shortlisted models with our own Booking tool schema would settle it.
3. **Prefix and KV cache reuse for hybrid models** (Gated DeltaNet / Mamba) in llama.cpp and TensorRT Edge-LLM. This decides whether the system prompt and tool schemas are prefilled once or every turn.
4. **No measured STT or TTS numbers on the Orin Nano Super exist** in primary sources. If the Jetson stays in contention, a one-day benchmark on a dev kit is needed (ticket 11).
5. **Where "end of Caller speech" is measured.** At the device it depends on the modem audio path and the carrier's one-way delay, which tickets 03, 07 and 12 own; that changes how much of the 1 s is really available.
6. Whether the **RTX 4060 mini-PC** price fits the ~$500 ceiling. Ticket 04 owns this.

## Sources

STT
- NVIDIA nemotron-speech-streaming-en-0.6b model card: https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b
- NVIDIA parakeet-unified-en-0.6b model card: https://huggingface.co/nvidia/parakeet-unified-en-0.6b
- "Pushing the Limits of On-Device Streaming ASR" (Nemotron-0.6B ONNX quantisation, CPU RTFx): https://arxiv.org/html/2604.14493v2
- Moonshine v2 paper: https://arxiv.org/html/2602.12241 ; model card: https://huggingface.co/moonshine-ai/moonshine-streaming-medium
- Kyutai STT: https://kyutai.org/stt ; https://huggingface.co/kyutai/stt-1b-en_fr ; https://github.com/kyutai-labs/delayed-streams-modeling
- Telnyx 8 kHz phone-audio STT benchmark (vendor-run, 2026-10-01): https://telnyx.com/resources/telnyx-stt-vs-elevenlabs-scribe-benchmark
- Stork simulated G.711 phone-line STT test (Nov 2026, German): https://www.stork.ai/blog/de/speech-to-text-phone-audio-test-2026
- Open ASR Leaderboard paper: https://arxiv.org/html/2510.06961v2
- Riva support matrix (memory): https://docs.nvidia.com/deeplearning/riva/user-guide/docs/support-matrix/support-matrix.html

LLM
- Berkeley Function-Calling Leaderboard (V4, updated 2026-04-12): https://gorilla.cs.berkeley.edu/leaderboard.html ; data: https://gorilla.cs.berkeley.edu/data_overall.csv
- Qwen3.5-4B model card: https://huggingface.co/Qwen/Qwen3.5-4B
- Qwen3-4B-Instruct-2507: https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507
- NVIDIA-Nemotron-3-Nano-4B model card: https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B-BF16
- Gemma 4 E4B model card: https://huggingface.co/google/gemma-4-E4B-it
- TensorRT Edge-LLM performance benchmarks (Orin Nano, Orin NX, AGX Orin, Thor): https://nvidia.github.io/TensorRT-Edge-LLM/0.11.1/user_guide/performance/performance-benchmarks.html
- NVIDIA "Jetson Orin Nano Developer Kit gets a Super boost" (specs, MLC tok/s): https://developer.nvidia.com/blog/nvidia-jetson-orin-nano-developer-kit-gets-a-super-boost/
- Jetson AI Lab benchmark archive: https://jetson-ai-lab.com/archive/benchmarks.html
- Jetson Orin NX specs: https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/
- llama.cpp CUDA performance scoreboard: https://github.com/ggml-org/llama.cpp/discussions/15013
- Licences checked via the Hugging Face model API (e.g. https://huggingface.co/api/models/Salesforce/xLAM-2-3b-fc-r)

TTS
- Kokoro-82M: https://huggingface.co/hexgrad/Kokoro-82M ; Kokoro-FastAPI: https://github.com/remsky/Kokoro-FastAPI
- fastkokoro (ONNX/TensorRT latency on GTX 1650): https://pypi.org/project/fastkokoro/0.6.2/
- Picovoice TTS latency benchmark (vendor): https://picovoice.ai/blog/on-device-tts/ ; https://picovoice.ai/docs/benchmark/tts/
- Piper (GPL fork): https://github.com/OHF-Voice/piper1-gpl ; Piper RTF on AGX Orin: https://forums.developer.nvidia.com/t/jetson-ai-lab-home-assistant-integration/288225
- Kyutai TTS: https://huggingface.co/kyutai/tts-1.6b-en_fr ; Pocket TTS: https://huggingface.co/kyutai/pocket-tts
- Orpheus TTS: https://github.com/canopyai/Orpheus-TTS
- NVIDIA TTS NIM performance (Magpie): https://docs.nvidia.com/nim/speech/26.10.0/reference/performances/tts/performance.html

Full-stack reference points
- Hobby Orin Nano Super stack (whisper.cpp + Gemma 4 E2B + Piper; unverified numbers): https://github.com/itsMustafamr/Jarvis-home
- "Little Gemma" sub-second Jetson demo (Orin NX; no numbers published): https://forums.developer.nvidia.com/t/sub-second-voice-latency-on-a-jetson-little-gemma-stack-demo/383005
- Twilio cascaded voice-agent latency guide: https://www.twilio.com/en-us/blog/developers/best-practices/guide-core-latency-ai-voice-agents
