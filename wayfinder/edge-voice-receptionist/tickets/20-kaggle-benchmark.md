---
title: "Benchmark the text brain and speech stages on a Kaggle T4"
labels: [wayfinder:prototype]
parent: ../map.md
status: open
assignee:
blocked_by: []
---

# Benchmark the text brain and speech stages on a Kaggle T4

## Question

On a Kaggle T4 notebook (Turing, inside the "Turing or newer" spec; the user has no local GPU), what do the recommended pieces actually measure, as throwaway code that blocks nothing on the map?

- **Text brain:** llama.cpp (CUDA) `llama-server` with Qwen3.5-4B Q4_K_M (and Qwen3-4B-Instruct-2507 as fallback): time to first token at realistic prompt sizes, prompt-prefix reuse across turns, and tool-call accuracy on 20–50 scripted Booking conversations against a toy Booking MCP server (Python MCP SDK, stdio).
- **Knowledge Pack:** build a `.mv2` from sample company documents with Memvid 2.0.160 on Linux (the Windows build failed), measure build time and lexical / vector / fused query latency.
- **Speech:** Nemotron streaming STT on recorded WAVs downsampled to 8 kHz (WER and time to final), Kokoro time to first audio.

Not testable here: the modem and phone line (tickets 11–12) and live conversational latency. T4 prefill is slower than an RTX 3060, so treat latencies as indicative. Results can inform, but do not gate, [Choose the speech pipeline](09-speech-pipeline.md) and [Decide when and how the agent searches the Knowledge Pack](19-retrieval-strategy.md).
