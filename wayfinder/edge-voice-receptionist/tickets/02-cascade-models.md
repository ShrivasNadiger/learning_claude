---
title: "Which streaming STT, tool-calling LLM and TTS models fit 8GB and meet the latency target?"
labels: [wayfinder:research]
parent: ../map.md
status: open
assignee:
blocked_by: []
---

# Which streaming STT, tool-calling LLM and TTS models fit 8GB and meet the latency target?

## Question

For a cascaded English pipeline on an 8GB GPU (Jetson Orin Nano Super shared memory, or an RTX 4060): which streaming speech-to-text, 3–4B tool-calling LLM (with quantisation and runtime, e.g. llama.cpp / TensorRT-LLM / vLLM) and streaming TTS candidates fit together, and what time-to-first-token / time-to-first-audio does each reach on that hardware? Include telephone-band (8 kHz) STT accuracy where known.
