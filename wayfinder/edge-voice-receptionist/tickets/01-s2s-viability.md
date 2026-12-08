---
title: "Is a 4B-class speech-to-speech model viable for this agent?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# Is a 4B-class speech-to-speech model viable for this agent?

## Question

Survey current small speech-to-speech models, including the one the user knows as "Haru 4B" (verify its real name, licence and status). For each: does it fit in 8GB alongside a retrieval index, what voice-to-voice latency does it reach, how reliable is its **tool calling** and its grounding in retrieved text, and does it support **Barge-in**? Judge against: tool calling + Knowledge Pack grounding, fits 8GB, p50 < 1 s / p95 < 1.5 s, handles interruptions.

## Resolution

**Not viable now; at most a later swap-in as a turn-taking front-end, never the tool-calling or Knowledge Pack brain.** "Haru 4B" exists (higurashi-ai/Haru-4B, Apache-2.0, full-duplex on Qwen3.5-4B), but it is a research base model with no tool calling, needs ~12GB at bf16 and has no official quantisation. No open small speech-to-speech model meets tool calling + grounding + 8GB + latency together; none is tested on 8 kHz telephone audio or on Jetson/RTX 4060. Recommendation: cascaded STT → ~4B text LLM → streaming TTS, keeping a voice-engine boundary that could later host a full-duplex front-end (arXiv 2609.19334 frontend-backend pattern).

Findings: branch [`research/s2s-viability`](https://github.com/ShrivasNadiger/learning_claude/blob/research/s2s-viability/research/s2s-viability.md) → `research/s2s-viability.md`
