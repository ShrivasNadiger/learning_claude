---
title: "Voice framework: which voice-agent framework fits a custom modem audio transport with interruption handling and MCP?"
ticket: wayfinder/edge-voice-receptionist/tickets/06-voice-framework.md
date: 2026-12-09
status: findings
---

# Voice-agent framework for the Edge Voice Receptionist

The question: which orchestration layer should sit between the modem audio and the local models? The options are Pipecat, LiveKit Agents, a custom asyncio pipeline, or something else. The fixed inputs from earlier tickets:

- **Audio:** 8 kHz (EC25-E) or 16 kHz (SIM7600) 16-bit mono PCM, carried over USB as either a UAC/ALSA card or a raw serial tty.
- **Models:** Nemotron streaming 0.6B (NeMo) → Qwen3.5-4B INT4 (llama.cpp, OpenAI-compatible) → Kokoro-82M, all on one RTX 3060 12GB.
- **Turn-taking:** Backchannel, Hold Request and Barge-in rules from the GLOSSARY.
- **Integrations:** Integrations are MCP servers.
- **Latency target:** p50 < 1 s.

**How claims are labelled.**
- **[M]**: measured or observed by the cited source.
- **[C]**: claimed by the vendor or project (docs, README, release notes).
- **[S]**: read directly from the source code.
- **[E]**: my estimate or inference, with the reasoning shown.

Nothing here was run on our hardware. Every latency figure is [C] or [E] until the prototype in ticket 12/13 measures it.

## Recommendation

**Use Pipecat (BSD-2-Clause, Python) as the voice engine.** Connect the modem through a small **custom Pipecat transport**, and run Nemotron **in-process** through a custom NeMo STT service modelled on NVIDIA's own Pipecat-based NeMo Voice Agent. Do not use the Riva/NIM gRPC server.

Why Pipecat over the alternatives:

1. **Transport.** Pipecat is transport-agnostic by design. A transport is a pair of `BaseInputTransport`/`BaseOutputTransport` subclasses. The shipped PyAudio `LocalAudioTransport` does exactly what we need, about 250 lines [S]:
   - It pushes `InputAudioRawFrame`s from a device thread.
   - It implements `write_audio_frame()` for output.

   The pipeline handles resampling with built-in SOXR stream resamplers [S]. It needs no WebRTC, no server and no cloud account. Pipecat also ships a native **SIP transport** (v1.17.0, Nov 2026) [C], which matches the "SIP later behind the telephony adapter" plan.
2. **Turn-taking hooks match our GLOSSARY almost one-to-one** [C]:
   - **Pluggable start and stop strategies.** `MinWordsUserTurnStartStrategy` stops "okay/yeah" from interrupting while the bot speaks. `ExternalUserTurnStartStrategy` and custom `BaseUserTurnStartStrategy` subclasses can put our own Backchannel and Hold classifier in charge. Turns can be speculated and then withdrawn.
   - **Local Smart Turn v3 end-of-turn model.** About 8M parameters, BSD-2-Clause, CPU, 10–65 ms [C].
   - **Barge-in drops unspoken text.** The assistant aggregator keeps only the words actually spoken before an interruption (v1.17.0) [C].
3. **MCP is native.** `MCPClient` supports stdio, SSE and streamable HTTP, with tool filters, output filters and hidden fixed arguments [C]. Function calls have per-tool `cancel_on_interruption`, timeouts, async long-running calls, and `on_function_calls_started`. Handlers can push a `TTSSpeakFrame` as filler speech [C].
4. **Model coverage is closest.** Pipecat ships `KokoroTTSService` (kokoro-onnx, local, streaming) [C] and an `OpenAILLMService` with `base_url` for llama.cpp/vLLM [C]. NVIDIA maintains an **Apache-2.0 Pipecat pipeline** (NeMo Voice Agent) that runs `nvidia/nemotron-speech-streaming-en-0.6b` in-process with cache-aware streaming, Kokoro TTS and a backchannel-phrase filter [C]. We can lift its `NemoSTTService` and `NeMoTurnTakingService` patterns instead of writing them from scratch.
5. **Offline and low overhead.** Pipecat has no account and no cloud dependency, and tracing is opt-in OpenTelemetry [C]. The framework is in-process asyncio frame passing, so it should add well under 10 ms per turn compared with the models [E: no media server, no codec hop; the only added work is queue hops and resampling].

**Why not LiveKit Agents.** It can technically run without a room:
- `AgentSession.start(room=...)` is optional, and custom `io.AudioInput`/`AudioOutput` can be attached [S].
- Console mode runs "without connecting to LiveKit" [C].

But the documented path is a LiveKit room (WebRTC). Its best turn-taking features run **in LiveKit Cloud**:
- The full `TurnDetector v1` model [C].
- **Adaptive interruption (backchannel) handling**, which authenticates against a LiveKit Cloud project. Self-hosted use draws on a metered development allowance and falls back to VAD when unavailable [C].

That conflicts with "all processing on the device". What remains locally (the `v1-mini` turn detector, `min_words`/`min_duration`, false-interruption resume) is fine, but no better than Pipecat's. It also has no native Kokoro plugin [C], and its NVIDIA plugin targets Riva gRPC [C]. Its MCP support is good (`MCPToolset`) [C], but that alone does not tip the choice.

**Why not a fully custom asyncio pipeline.** It is feasible: every hard part is already a library (NeMo, llama.cpp server, Kokoro, `mcp` SDK, Silero/Smart Turn). We would re-implement what Pipecat already has:
- frame and interruption propagation;
- the context aggregator that truncates to spoken words;
- tool-call cancellation;
- turn strategies;
- metrics.

That is an estimated 2–4 developer-weeks before the first call [E], and we would own every bug. Keep it as the **fallback** if Pipecat's API churn or abstractions get in the way (see risks). If the core stays framework-thin, that migration is cheap.

**Others.**
- **TEN Framework** is excluded by its licence. It is Apache-2.0 plus extra conditions that forbid hosting "on end-user devices" and deployments that compete with Agora [C].
- **Vocode** is unmaintained: last push Nov 2024 [C].
- **Bolna** is MIT and active, but built around hosted telephony providers (Twilio/Plivo/Exotel) with no custom-transport story [E].

### How the modem plugs in

```
┌ telephony adapter (own process, Python) ─────────────┐      ┌ voice engine (Pipecat process) ─────────────────────────┐
│ AT control: RING/ATA/CHUP/CHLD/CLCC, DTMF, Handover  │      │ ModemInputTransport ─► (SOXR 8k→16k) ─► Silero VAD /    │
│ audio: ALSA (UAC) or tty raw PCM, 20 ms frames       │◄────►│   turn strategies ─► NemoSTT ─► user aggregator ─►       │
│ exposes: events + audio over a local socket          │      │   LLM (llama.cpp, OpenAI API, MCP tools) ─► Kokoro TTS ─►│
└──────────────────────────────────────────────────────┘      │   assistant aggregator ─► ModemOutputTransport (24k→8k)  │
                                                               └──────────────────────────────────────────────────────────┘
```

- **Option A (simplest, recommended for v1).** Put the modem audio inside the Pipecat process as `ModemInputTransport`/`ModemOutputTransport`, modelled on `LocalAudioTransport`:
  - A reader thread reads 20 ms (320 B at 8 kHz) chunks from ALSA (`pyalsaaudio`/PyAudio) or the tty (`pyserial`). It calls `push_audio_frame()` through `run_coroutine_threadsafe`.
  - `write_audio_frame()` writes paced 20 ms chunks through a one-worker executor.
  - Set `audio_in_sample_rate=8000` (or 16000) and `audio_out_sample_rate=8000` (or 16000).
  - Call control (AT commands) stays in a separate thin adapter that tells the voice engine "call started/ended/held" over a local socket.
- **Option B (cleaner process boundary, later SIP).** The telephony adapter is its own process and streams PCM over a local WebSocket. Pipecat consumes it through `WebsocketServerTransport` with a tiny custom `FrameSerializer`, the same way it already handles Twilio/Telnyx 8 kHz streams. This adds roughly 1–3 ms per hop on localhost [E]. In exchange, a modem or USB crash cannot take down the model process, and a SIP adapter can stand in behind the same socket.
- **Resampling.** Upsample 8 → 16 kHz for Silero VAD, Smart Turn (16 kHz only [C]) and Nemotron (16 kHz model [C, ticket 02]). Downsample Kokoro's 24 kHz to 8/16 kHz on output. Set the SOXR stream resampler's `clear_after_secs=None` for an irregular serial feed [C].
- **No acoustic echo canceller.** The modem delivers caller audio and agent audio on separate digital paths, so no local AEC is needed. Far-end handset echo on the cellular leg is still possible [E]; ticket 12 should check that the agent does not barge itself in.

### How the GLOSSARY behaviours map onto Pipecat

| Behaviour | Mechanism | Built-in or custom |
|---|---|---|
| **Backchannel** does not stop the agent | `MinWordsUserTurnStartStrategy(min_words=2–3)` while the bot speaks, plus a phrase-list filter like NeMo's `NeMoTurnTakingService` (78-phrase YAML, exact normalised match, suppressed only while the bot speaks) [C]. Keep the phrase out of the LLM context. | Built-in strategy + ~100 lines of custom code [E] |
| **Hold Request** pauses silently | Custom start strategy or processor matches "wait / one sec / hold on". It interrupts TTS like a Barge-in, then suppresses the reply (run no LLM turn) and starts a hold timer (`UserIdle`-style) that re-prompts after N s. | Custom (~150 lines) [E] |
| **Barge-in** stops the agent and discards unspoken text | Default start strategy `enable_interruptions=True`. The assistant aggregator keeps only the spoken words (v1.17.0) [C]. | Built-in |
| Agent emits its own **Backchannels** | A processor watches long user turns (`UserSpeakingFrame` cadence, every 0.2 s [S]) and injects short pre-rendered "mm-hm" audio frames on the output path. They must be marked so they don't count as bot speech for interruption logic. | Custom, non-trivial; no framework has this built in [E] |
| **Filler speech** during tools and retrieval | `on_function_calls_started` or the handler pushes `TTSSpeakFrame("One moment…")`. RAG lookups go in a tool or processor that does the same. | Built-in hooks |
| End of turn | Silero VAD + `TurnAnalyzerUserTurnStopStrategy(LocalSmartTurnAnalyzerV3)` [C] | Built-in |

## Comparison

| Criterion | **Pipecat** | **LiveKit Agents** | **Custom asyncio** |
|---|---|---|---|
| Licence | BSD-2-Clause [C] | Apache-2.0 (framework) [C]. `v1-mini` turn detector under the "LiveKit Model License" [C]. | Ours |
| Maturity / activity (2026-12-09) | 17.7k★, 604 open issues. Releases v1.16 (Nov 12), v1.17 (Nov 22), v1.18 (Dec 5): ~2-week cadence [C]. 1.x APIs are deprecating toward 2.0. | 15.5k★, 1,152 open issues. 1.8.11 → 1.9.1 between Nov 5 and Dec 2: ~weekly [C]. | n/a |
| Custom PCM transport (serial/ALSA, no WebRTC) | **First-class.** Subclass Base{Input,Output}Transport. `LocalAudioTransport` is the template [S]. WebSocket and SIP transports also exist [C]. | **Possible but off the documented path.** `start()` without a room plus custom `io.AudioInput/Output` [S]. Console mode uses local devices and no server [C]. Workers in dev/start mode connect to a LiveKit server [C]. Bridging into a self-hosted `livekit-server` adds a WebRTC/Opus hop, ~20–60 ms [E]. | Trivial (we write it) |
| Resampling 8k/16k | Built-in SOXR stream resampler; telephony serializers default to 8 kHz [C] | Built-in (`rtc.AudioResampler`) [E: SDK class] | `soxr` library |
| Nemotron streaming STT | `NvidiaSTTService` = gRPC to Riva/ASR NIM [C], which needs an NVIDIA AI Enterprise licence for production [C]. **Better:** in-process `NemoSTTService` from NVIDIA's Apache-2.0 NeMo Voice Agent (Pipecat-based, cache-aware, 80 ms steps) [C]. | `nvidia.STT` = Riva gRPC [C] (same licence issue). Custom `stt.STT` plugin needed for in-process NeMo [E]. | Direct NeMo call |
| Local LLM (llama.cpp) | `OpenAILLMService(base_url=…)`, Ollama service [C] | `openai.LLM(base_url=…)` / Ollama [C] | `openai` client |
| Kokoro TTS | Native `KokoroTTSService` (kokoro-onnx, streaming) [C] | No plugin; use OpenAI plugin → Kokoro-FastAPI. Community report of "no audio frames were pushed" [C] | Direct `kokoro` / onnx |
| VAD / semantic end-of-turn (local) | Silero + Smart Turn v3.2 (8M params, audio-only, 16 kHz, CPU 10–65 ms, BSD-2, open data) [C] | Silero + `v1-mini` (local CPU, ~310–340 MB RAM) [C]. Full `v1` needs LiveKit Inference [C]. | Same libraries, wired by hand |
| Backchannel handling | `MinWords` strategy. Krisp backchannel classifier (needs proprietary SDK) [C]. Custom strategies. NeMo phrase filter reference [C]. | `min_words`/`min_duration`, false-interruption resume (local) [C]. **"Adaptive" backchannel model is LiveKit Cloud-hosted, metered for self-host** [C]. | Hand-built |
| Discard unspoken reply on Barge-in | Yes (aggregator keeps spoken words, v1.17) [C] | Yes (transcript synced to playout) [E: documented behaviour of chat-context truncation; not re-verified] | Hand-built |
| Hold / own backchannels | Custom processors (hooks exist) | Custom (`session.interrupt()`, manual turn control) [C] | Hand-built |
| Tool calling + filler | `register_function`, `cancel_on_interruption`, `timeout_secs`, async results, parallel calls, `on_function_calls_started` [C] | `function_tool`, `RunContext`, `session.say()` in tools, background tools, `max_tool_steps=3` [C] | Hand-built |
| MCP client | Native `MCPClient` (stdio/SSE/streamable HTTP, filters, hidden args); one client per server, merged manually [C] | Native `MCPToolset` + `MCPServerHTTP`/`MCPServerStdio`, parallel init, failures logged not fatal [C] | Official `mcp` SDK (~200 lines) [E] |
| Offline / telemetry | No account. OTel tracing opt-in [C]. | Fully offline only if you avoid `inference.*`, adaptive interruption and Cloud recording/log export [C/S]. | Fully ours |
| Framework latency / footprint | In-process frames: <10 ms/turn [E]. Pure Python + onnxruntime deps. Python 3.11–3.14 [C]. | Similar in-process [E]. Pulls the `livekit` rtc native wheel even if unused [E]. | Minimal |
| Effort to first call (our stack) | ~1–2 weeks: transport ~250 lines, STT service ported from NeMo VA, Hold/backchannel processors [E] | ~2–3 weeks: room-less IO is undocumented, custom STT and Kokoro plugins [E] | ~3–5 weeks [E] |

## Main integration risks

1. **API churn.** Pipecat releases every ~2 weeks and is deprecating 1.x names toward 2.0 (`register_tools`, `trigger_*`, `PipelineTask` → `PipelineWorker`) [C]. *Mitigation:* pin an exact version, keep our processors thin, and upgrade deliberately.
2. **Nemotron at 8 kHz in-process.**
   - NeMo Voice Agent ships Parakeet-realtime-EOU as its default and lists Nemotron only as a commented-out option [C].
   - Nemotron emits no EOU tokens, so end-of-turn comes from VAD `stop_secs` or Smart Turn [C].
   - NeMo VA's own default end-of-turn path gives ~0.8–1.0 s end-to-end [C], which uses up most of our budget.

   *Mitigation:* use Smart Turn as the stop strategy with a short VAD `stop_secs` (~0.2 s), and tune in ticket 13.
3. **Avoid the Riva/NIM path.** Pipecat's and LiveKit's NVIDIA STT services talk to a NIM/Riva gRPC server. Production self-hosting of that server needs an NVIDIA AI Enterprise licence [C]. Run NeMo in-process instead (model under NVIDIA's open model licence; check it in ticket 09).
4. **Smart Turn and Silero need 16 kHz** [C]. The EC25-E's 8 kHz audio must be upsampled. Upsampling adds no information, so Smart Turn accuracy on 8 kHz telephone audio is unmeasured [E].
5. **Backchannel vs Barge-in is the hard part, and no framework solves it offline.**
   - LiveKit's adaptive model is cloud-hosted [C].
   - Krisp's is a proprietary SDK [C].
   - The `MinWords` and phrase-list approach waits for STT text, which adds ~160–320 ms before a real Barge-in stops the agent [E: one or two 160 ms STT chunks].

   Tune this in ticket 07/13. A small local audio classifier could come later.
6. **GPU sharing.** NeMo (PyTorch), llama.cpp (CUDA) and Kokoro (onnxruntime, Pipecat's service, CPU by default [C]; GPU through onnxruntime-gpu [E]) all share one 12 GB GPU, which can cause contention spikes [E]. Pipecat's Kokoro is kokoro-onnx, not the PyTorch `kokoro` package. Check its streaming time-to-first-byte against ticket 02's numbers.
7. **Serial PCM pacing.** Raw tty audio has no clock recovery. The output writer must pace 20 ms frames and keep the modem's buffer from underrunning or overrunning [E]. Interruptions must flush both Pipecat's output queue and any bytes already queued for the modem.
8. **Own backchannels and filler audio must not self-interrupt.** Injected audio must bypass the "bot speaking" logic, or be accounted for in it. This is custom code and the least-supported area in every framework [E].
9. **MCP failures mid-call.** Pipecat's `MCPClient` keeps a persistent connection. How it surfaces a server disconnect isn't documented [C]. Wrap each tool call with a timeout and a spoken fallback.

## Open questions

- Does Pipecat's Smart Turn v3.2 stay accurate on 8 kHz-sourced (upsampled) telephone audio? This needs measuring in ticket 13.
- Can the NeMo Voice Agent's `NemoSTTService` be used as a library (pip-installable), or do we vendor the code? Its licence is Apache-2.0 [C], but the repo is small (16★) and labelled "labs".
- Kokoro on GPU via onnxruntime-gpu vs the PyTorch package: which gives lower time-to-first-audio on the RTX 3060?
- Option A (in-process transport) vs Option B (adapter process + WebSocket serializer): decide in ticket 14 (integration contract).

## Sources

Pipecat
- Supported services (transports, STT/LLM/TTS list): https://docs.pipecat.ai/server/services/supported-services
- NVIDIA STT service (Riva/NIM gRPC, local `localhost:50051`): https://docs.pipecat.ai/api-reference/server/services/stt/nvidia.md
- Kokoro TTS service (kokoro-onnx, streaming): https://docs.pipecat.ai/api-reference/server/services/tts/kokoro.md
- OpenAI LLM service (`base_url`, `on_function_calls_started`): https://docs.pipecat.ai/api-reference/server/services/llm/openai.md
- User turn strategies (MinWords, External, Krisp, Smart Turn, custom): https://docs.pipecat.ai/server/utilities/turn-management/user-turn-strategies
- MCP client: https://docs.pipecat.ai/server/utilities/mcp/mcp
- Function calling: https://docs.pipecat.ai/guides/learn/function-calling
- LocalAudioTransport source: https://reference-server.pipecat.ai/en/latest/_modules/pipecat/transports/local/audio.html
- BaseInputTransport source: https://reference-server.pipecat.ai/en/latest/_modules/pipecat/transports/base_input.html
- SOXR stream resampler: https://reference-server.pipecat.ai/en/latest/_modules/pipecat/audio/resamplers/soxr_stream_resampler.html
- OpenTelemetry (opt-in): https://docs.pipecat.ai/api-reference/server/utilities/opentelemetry
- Releases (v1.16–v1.18, SIP transport, interruption changes): https://github.com/pipecat-ai/pipecat/releases
- Repo / README (licence, Python 3.11–3.14): https://github.com/pipecat-ai/pipecat
- Smart Turn: https://github.com/pipecat-ai/smart-turn

NVIDIA NeMo Voice Agent (Pipecat-based)
- Repo (Apache-2.0): https://github.com/NVIDIA-NeMo/labs-Voice-Agent
- Architecture: https://docs.nvidia.com/nemo/labs-voice-agent/about/architecture.md
- Speech recognition (in-process Nemotron, cache-aware config): https://docs.nvidia.com/nemo/labs-voice-agent/about/core-concepts/speech-pipeline/speech-recognition.md
- Turn taking and backchannels: https://docs.nvidia.com/nemo/labs-voice-agent/about/core-concepts/speech-pipeline/turn-taking-backchannels.md
- Release notes: https://docs.nvidia.com/nemo/labs-voice-agent/about/release-notes.md
- Daily blog, NVIDIA open models with Pipecat: https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models/
- Riva/NIM licensing (Developer Program vs AI Enterprise): https://www.nvidia.com/en-us/ai-data-science/products/riva/faq , https://docs.nvidia.com/nim/riva/asr/latest/eula.html

LiveKit Agents
- Turns and interruptions: https://docs.livekit.io/agents/build/turns/
- Adaptive interruption handling (Cloud-hosted, metered self-host): https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling.md
- Turn detector (`v1` vs `v1-mini`, licence): https://docs.livekit.io/agents/logic/turns/turn-detector.md
- Sessions (`mcp_servers` deprecated → `MCPToolset`, `max_tool_steps`, preemptive generation): https://docs.livekit.io/agents/logic/sessions.md
- MCP: https://docs.livekit.io/agents/logic/tools/mcp.md
- Tools overview: https://docs.livekit.io/agents/build/tools/
- Startup modes / console mode: https://docs.livekit.io/agents/server/startup-modes.md
- `AgentSession.start` source (room optional): https://github.com/livekit/agents/blob/main/livekit-agents/livekit/agents/voice/agent_session.py
- NVIDIA plugin (Riva): https://docs.livekit.io/agents/models/stt/nvidia.md
- Kokoro via OpenAI plugin: https://docs.livekit.io/agents/models/tts/kokoro.md ; community issue: https://community.livekit.io/t/openai-tts-plugin-returns-no-audio-frames-were-pushed-with-openai-compatible-endpoints-kokoro-deepinfra/1465
- Releases: https://github.com/livekit/agents/releases

Others
- TEN Framework licence (end-user-device restriction): https://github.com/TEN-framework/ten-framework/blob/main/LICENSE
- Vocode (last push 2024-11-15): https://github.com/vocodedev/vocode-core
- Bolna: https://github.com/bolna-ai/bolna
- Repo metadata (stars, licence, push dates) via the GitHub REST API, `api.github.com/repos/<owner>/<repo>`, retrieved 2026-12-09.
