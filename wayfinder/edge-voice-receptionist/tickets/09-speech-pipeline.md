---
title: "Choose the speech pipeline: speech-to-speech or cascaded, and which models"
labels: [wayfinder:grilling]
parent: ../map.md
status: closed
assignee: ShrivasNadiger
blocked_by: [01, 02]
---

# Choose the speech pipeline: speech-to-speech or cascaded, and which models

## Question

Given the speech-to-speech and cascaded-model findings, which pipeline and which concrete models does the spec commit to, and where does the swappable "voice engine" boundary sit?

## Resolution

_Resolved by grilling with the user, 2026-12-09._

**Cascaded pipeline (STT → text LLM → TTS) behind a Voice Engine boundary; the spec defines model slots with requirements, not fixed models; an 8 GB baseline with an optional 12 GB upgrade; no transcripts stored, only a Call Record.**

1. **Pipeline:** cascaded. A seam is kept so a future full-duplex speech-to-speech front-end could take over turn-taking only. It never does tool calling or Knowledge Pack grounding (per research 01).
2. **GPU memory:** the whole pipeline fits **8 GB** (est. ~6–6.5 GB). A Deployment whose client pays for a 12 GB card gets stronger English models in the same slots. Other languages stay out of scope.
3. **Model slots, chosen per Deployment by the build team:**

   | Slot | Interface | Memory share (8 GB) | Known-good reference |
   |---|---|---|---|
   | STT | streaming; 8 kHz line audio (resampled as needed) in; **partial** and final text out (partials feed the Backchannel / Hold Request / Barge-in rules) | ≈ 1.5 GB | nemotron-speech-streaming-en-0.6b, 160 ms chunk |
   | LLM | OpenAI-compatible chat API with tool calls, served locally (e.g. llama.cpp `llama-server`); non-thinking; streamed reply | ≈ 3.5 GB | Qwen3.5-4B Q4_K_M (alt. Qwen3-4B-Instruct-2507) |
   | TTS | streamed text in; speaks from the first clause; cancellable at once | ≈ 0.75 GB | Kokoro-82M |

   Every slot model must run on the device under a licence that permits commercial on-device use. The reference stack is a starting point, not a mandate. Model choice per slot lives in the Deployment configuration. Before go-live, the build team must check, on that Deployment's hardware, the latency target (p50 < 1 s, p95 < 1.5 s) and accuracy on modem audio.
4. **LLM API:** the same OpenAI-compatible interface makes models swappable without code changes. The optional cloud fallback and the 12 GB upgrade plug into it.
5. **Voice Engine boundary:**
   - The **Voice Engine** owns: modem audio in and out, VAD and turn detection, STT, TTS, and Backchannel / Hold Request / Barge-in classification.
   - It emits Caller text and turn events (end of turn, Barge-in, Hold Request, resumed).
   - It accepts a stream of reply text to speak, plus cancel.
   - The **agent core** owns the LLM, tool calls, Knowledge Pack retrieval and Integrations.
   - The boundary is a code interface inside one Pipecat process, not a process boundary. Process layout is left to the component architecture.
6. **Call Record, not transcripts:**
   - The device stores the Caller number, date and time, duration and outcome (answered / Booking made / Handover / message taken / Alert raised), plus the structured items the call produced (Booking reference, message text, Alert reason).
   - The live transcript is shown on the console during the call and discarded at hang-up.
   - No offline re-transcription.
   - Audio recording stays optional per Deployment.
   - This replaces "transcripts stored by default". Retention is decided in the privacy ticket.
