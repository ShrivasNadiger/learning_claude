---
title: "Which streaming STT, tool-calling LLM and TTS models fit 8GB and meet the latency target?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# Which streaming STT, tool-calling LLM and TTS models fit 8GB and meet the latency target?

## Question

For a cascaded English pipeline on an 8GB GPU (Jetson Orin Nano Super shared memory, or an RTX 4060): which streaming speech-to-text, 3–4B tool-calling LLM (with quantisation and runtime, e.g. llama.cpp / TensorRT-LLM / vLLM) and streaming TTS candidates fit together, and what time-to-first-token / time-to-first-audio does each reach on that hardware? Include telephone-band (8 kHz) STT accuracy where known.

## Resolution

**Recommended stack: NVIDIA nemotron-speech-streaming-en-0.6b (STT) → Qwen3.5-4B non-thinking INT4 (LLM; fallback Qwen3-4B-Instruct-2507) → Kokoro-82M (TTS).** On an RTX 4060 8GB it is estimated at ~6–6.5 GB and ~0.47–0.74 s end-of-turn to first audio, meeting p50 < 1 s. On a Jetson Orin Nano Super a 4B LLM misses the target (~1.1–1.4 s estimated, ~4.9 GB measured, from Orin NX prefill/decode data); only a 1.7–2B LLM with capped context could fit. Turns with a tool call run ~1.2–2 s+ on either box, so filler speech is mandatory. Main risk: 8 kHz telephone WER (one vendor test: Parakeet v3 26.6% on medical calls). Open: real modem-audio WER, Qwen3.5-4B BFCL in non-thinking mode with our Booking schema, prompt-prefix caching, and whether a 4060 mini-PC fits ~$500.

Findings: branch [`research/cascade-models`](https://github.com/ShrivasNadiger/learning_claude/blob/research/cascade-models/research/cascade-models.md) → `research/cascade-models.md`
