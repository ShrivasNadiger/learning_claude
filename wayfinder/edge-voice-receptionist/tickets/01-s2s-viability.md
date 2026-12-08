---
title: "Is a 4B-class speech-to-speech model viable for this agent?"
labels: [wayfinder:research]
parent: ../map.md
status: open
assignee:
blocked_by: []
---

# Is a 4B-class speech-to-speech model viable for this agent?

## Question

Survey current small speech-to-speech models, including the one the user knows as "Haru 4B" (verify its real name, licence and status). For each: does it fit in 8GB alongside a retrieval index, what voice-to-voice latency does it reach, how reliable is its **tool calling** and its grounding in retrieved text, and does it support **Barge-in**? Judge against: tool calling + Knowledge Pack grounding, fits 8GB, p50 < 1 s / p95 < 1.5 s, handles interruptions.
