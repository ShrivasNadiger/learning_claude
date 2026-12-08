---
title: "Which voice-agent framework fits a custom modem audio transport with interruption handling and MCP?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# Which voice-agent framework fits a custom modem audio transport with interruption handling and MCP?

## Question

Compare Pipecat, LiveKit Agents and a custom asyncio pipeline: support for a custom audio transport (modem PCM rather than WebRTC), pluggable local STT/LLM/TTS, interruption and turn-detection hooks, MCP client support, and footprint on edge hardware.

## Resolution

**Pipecat (BSD-2, Python), with a small custom modem transport modelled on its LocalAudioTransport (reader thread → 20 ms PCM frames in; paced frames out); no WebRTC, server or cloud.** Built-in resampling covers 8k↔16k; Pipecat v1.17 also has a SIP transport for later. Run Nemotron STT **in-process** (reuse NVIDIA's Apache-2.0 NeMo Voice Agent, itself a Pipecat pipeline with Nemotron streaming + Kokoro + a backchannel filter), not via Riva/NIM, which needs an NVIDIA AI Enterprise licence. Pipecat provides: min-words / custom start strategies (Backchannel tolerance), local Smart Turn v3.2 (8M, CPU), spoken-text-only context on Barge-in, native MCP client (stdio/SSE/streamable HTTP), per-tool cancel-on-interruption, async tools and filler speech. Hold Request and agent Backchannels are custom code in any framework (~100–150 lines each, est.). Rejected: LiveKit Agents (room-less path undocumented; adaptive interruption and full turn detector are cloud/metered; no Kokoro plugin), TEN (licence forbids end-user device hosting), Vocode (dormant), Bolna (no custom transport). Custom asyncio is the fallback (~3–5 weeks vs 1–2 to first call, est.). Risks: pin the Pipecat version (fast API churn before 2.0); Smart Turn/Silero need 16 kHz (upsampling unmeasured); text-based Backchannel detection adds ~160–320 ms before stopping; one shared GPU; serial audio pacing/flush; the agent's own filler/backchannels must not self-trigger interruption.

Findings: branch [`research/voice-framework`](https://github.com/ShrivasNadiger/learning_claude/blob/research/voice-framework/research/voice-framework.md) → `research/voice-framework.md`
