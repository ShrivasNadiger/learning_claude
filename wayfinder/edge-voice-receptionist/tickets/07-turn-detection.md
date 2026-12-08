---
title: "Which VAD, turn-detection and backchannel models can tell Backchannel, Hold Request and Barge-in apart fast enough?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# Which VAD, turn-detection and backchannel models can tell Backchannel, Hold Request and Barge-in apart fast enough?

## Question

Survey on-device VAD (e.g. Silero), semantic turn detectors (e.g. LiveKit turn detector, Pipecat smart-turn) and any backchannel classifiers. What latency and accuracy do they reach, and can they run on CPU beside the GPU models? How do existing agents emit their own Backchannels while the Caller talks?

## Resolution

**All turn-taking on CPU (~1–2 cores, no GPU memory): Silero VAD v6.3 (MIT, native 8 kHz) → 0.2 s silence → Smart Turn v3.2 (8M, BSD-2, int8, ~10–70 ms CPU) decides end of turn, with a 0.8–1.0 s silence fallback and a speculative LLM start at silence onset; est. ~0.25–0.3 s commit, ~0.75–0.9 s device total.** Backchannel / Hold Request / Barge-in: keyword rules on streaming STT text in v1 (as NeMo voice agent and Vapi do): agent keeps talking while classifying; hold phrases → stop and wait silently; trigger words ("no", "actually", "but") → Barge-in; backchannel-only utterances ("hmm", "okay", "haan", "achha", "ji") ignored; else ≥2 other words or >0.8 s speech → Barge-in; est. ~0.4–0.65 s to decide. Agent Backchannels: no production system documents a method; recommend timing rules + cached Kokoro clips behind a per-Deployment flag **off by default** (300–800 ms round trip makes "mm-hm" land late), which conflicts with the charting decision that the agent emits its own Backchannels; ticket 13 must settle. Echo: no local loop over USB PCM; guard with raised VAD threshold while speaking + own-words text match; add WebRTC AEC3 only if prototype recordings show echo. Upgrade path: NVIDIA parakeet_realtime_eou_120m on GPU (160 ms median EOU). Rejected: TEN VAD/turn (16 kHz, licence, 7B), WebRTC VAD (noise), LiveKit turn detector (licence tied to LiveKit Agents), LiveKit adaptive interruption (cloud), Krisp (paid). Open: no Indian-English / 8 kHz benchmarks; need a labelled overlap set of a few hundred clips from real or role-played calls.

Findings: branch [`research/turn-detection`](https://github.com/ShrivasNadiger/learning_claude/blob/research/turn-detection/research/turn-detection.md) → `research/turn-detection.md`

_Follow-up (user decision, 2026-12-09): agent-emitted Backchannels are dropped entirely, not just defaulted off._
