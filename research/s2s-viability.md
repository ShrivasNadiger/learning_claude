# Is a 4B-class speech-to-speech model viable for the Edge Voice Receptionist?

Ticket: [wayfinder/edge-voice-receptionist/tickets/01-s2s-viability.md](../wayfinder/edge-voice-receptionist/tickets/01-s2s-viability.md)
Researched: 2026-12-09. Primary sources are model cards, official repos and arXiv papers. The URLs are listed at the end.

## Verdict

**Not viable now. A speech-to-speech (S2S) model may be worth trying later, but only as the *front end* of a hybrid design. It should not be the agent's brain.**

- **"Haru 4B" exists.** Its real name is **Haru-4B**, from **higurashi-ai** (Tokyo). It is Apache-2.0 and was released in November 2026. It is a full-duplex model with 133 ms frames, built on Qwen3.5-4B. Its own card calls it a **"pretrained base model, released for research"** that "is not a reliable source of facts and does not follow instructions the way an assistant does". It has **no tool calling**. It lists **5B parameters in BF16 and recommends about 12 GB of GPU memory**, and there is no official quantised build. It fails three of the four criteria: tool calling with Knowledge Pack grounding, fitting in 8 GB, and (by implication) reliable behaviour. **Not viable.**
- **No small open S2S model meets all four criteria.** The criteria are: (1) tool calling plus grounding in retrieved text, (2) fits in 8 GB alongside the retrieval index, (3) p50 < 1 s / p95 < 1.5 s, (4) Barge-in, Backchannel and Hold Request handling. Full-duplex models (Haru, Moshi, PersonaPlex) handle criterion 4 well and have low latency, but they have no tool calling and no grounding, and they don't fit in 8 GB at BF16. The only open full-duplex model with native tool calling, **NVIDIA NemotronLabs VoiceChat**, is **11B**, **research-only**, targets datacenter GPUs, and reaches only **44 % argument accuracy / 33 % Pass@1** on tool tasks.
- **Even the best cloud S2S systems are not yet reliable at tool calls.** On FDB-v3, GPT-Realtime reaches 0.60 Pass@1 and Gemini Live 3.1 reaches 0.54. A Booking agent that gets dates, names or phone numbers wrong roughly half the time is not acceptable.
- **Recommendation for the spec:** plan a **cascaded pipeline**: streaming ASR, then a text LLM of about 4B (tool calling plus RAG over the Knowledge Pack), then streaming TTS, with a separate VAD and turn-taking classifier. Keep an **S2S swap-in slot** for the *frontend-backend delegation* pattern (arXiv 2609.19334). In that pattern a duplex speech frontend handles turn-taking and Backchannels, and hands tool and knowledge turns to a text backend LLM. Revisit if a quantised, commercially licensed, sub-5B duplex model ships with delegation or tool tokens.

| Candidate | Size (as published) | Fits 8 GB + index? | V2V latency (published) | Tool calling | Grounding in retrieved text | Barge-in / full-duplex | Licence | Verdict |
|---|---|---|---|---|---|---|---|---|
| **Haru-4B** (higurashi-ai) | 5B BF16 (Qwen3.5-4B backbone) | **No**: ~12 GB recommended; no official quant | 133 ms frame step; no end-to-end number on the card | **None** | None ("not a reliable source of facts") | Yes, true full-duplex | Apache-2.0 | **Not viable** |
| **NemotronLabs VoiceChat** (NVIDIA) | 11B | **No**: A100/H100/B200/RTX-6000 only | ~450 ms turn-taking (H100) | Yes, but weak: 82.5 % tool selection, 44.2 % args, 33 % Pass@1; ≤5 tools; no parallel calls | Not reported | Yes (100 % takeover on interruption). Backchannels "not systematically" handled; cannot be interrupted during a tool call | OpenMDW-1.1, **"research purposes only"** | **Not viable** (later swap-in if a small commercial variant appears) |
| **PersonaPlex-7B** (NVIDIA, Moshi-based) | 7–8B | **No** at BF16 (tested on A100 80 GB) | 0.17 s turn-taking, 0.24 s interruption (FDB) | **None** (community fine-tune only) | Persona text prompt only | Yes: "interruptions, barge-ins, overlaps" | NVIDIA Open Model Licence (commercial OK) | **Not viable** as agent; candidate *duplex frontend* later |
| **Moshi / Moshiko** (Kyutai) | ~8B | **No** at BF16 | 160 ms theoretical, 200 ms practical | **None** ("cannot access tools") | No ("limited abilities for complex tasks") | Yes | CC-BY-4.0 | **Not viable** |
| **MiniCPM-o 4.5** (OpenBMB) | 9B (Qwen3-8B backbone) | **No**: 11 GB int4; ≥12 GB GPU for llama.cpp half-duplex | 0.6 s TTFT (not voice-to-voice) | Not documented | Not documented | Full-duplex claimed; the PyTorch full-duplex speech demo is "under development" | Apache-2.0 | **Not viable** |
| **LFM2.5-Audio-1.5B** (Liquid AI) | ~1.5B | **Yes**: small, GGUF builds for llama.cpp | Liquid claims < 100 ms end-to-end (LFM2-Audio blog) | **None in the base model**; liquid-audio trainer can fine-tune for function calling | Not documented; VoiceBench 54.9 (weak reasoning) | Interleaved turn-based; **not full-duplex** | LFM Open License v1.0 (check its revenue threshold) | **Not viable now**; possible later swap-in after fine-tuning |
| **Qwen2.5-Omni-3B** (Alibaba) | ~6B total | Marginal at best (18 GB BF16 with video; audio-only is less) | Streaming, no V2V figure | Not native (3rd-party ~43 % scenario accuracy) | Via text prompt, as an LLM | Chunked streaming; not full-duplex | **qwen-research (non-commercial)** | **Not viable** (licence) |
| **Qwen3.5-Omni** (Alibaba) | Plus/Flash/Light | API only; **no open weights found** | n/a | Function calling via API (docs inconsistent) | n/a | Realtime API | Proprietary API | **Not viable** (not on-device) |

## The four criteria in detail

### 1. Tool calling and Knowledge Pack grounding

This is the deciding criterion.

- **Haru-4B, Moshi and PersonaPlex have no tool interface at all.** Their only control is a text "character card" or persona prompt plus a voice clip. Haru's README warns that behaviour "depends heavily on the card and reference clip". They also have no mechanism for inserting retrieved passages mid-call in a way the model reliably follows. Moshi's card says it "cannot access tools".
- **NemotronLabs VoiceChat** is described as "the first open full-duplex model to support tool calling". It has a separate output channel for tool scripts. Its published numbers are AU-Harness BFCL-v3 average 56.1 % (Parallel-Multiple 27.5 %) and FDB-v3 tool selection 82.5 %, argument accuracy 44.2 %, Pass@1 33 %. NVIDIA's own caveats are: at most 5 tools per session, no reliable multiple or simultaneous calls, and "the user cannot interrupt the agent during tool calling execution". A Booking flow (check availability, then create, change or cancel) is exactly the multi-step chained case these numbers say is weak.
- **Cloud ceiling.** FDB-v3 (arXiv 2604.04847) measures real disfluent speech across chained API tasks. The best Pass@1 is GPT-Realtime at 0.600, and self-correction ("Tuesday, no, Wednesday") is the most consistent failure mode. Small on-device models should be expected to score below this.
- **What works better:** delegation. arXiv 2609.19334 (NVIDIA authors) keeps a duplex speech frontend for turn-taking. The frontend emits a *delegation token* and forwards the streaming ASR transcript to a text backend LLM that makes the tool call. The result is fed back through "prefill-and-repeat", then spoken by streaming TTS. The paper reports 92–97 % single-turn tool-call recall and 81.2 % correct rejection of irrelevant calls. In other words, the text LLM does the tool calling and grounding, which is the cascaded design with a duplex front.

### 2. Fits in 8 GB alongside a retrieval index

- **Jetson Orin Nano Super 8 GB** shares memory between CPU and GPU, so the OS, the telephony stack, the Memvid index and embeddings, and the model all share 8 GB. In practice about 5–6 GB is left for models. On an **RTX 4060 8 GB**, VRAM is separate from system RAM, which helps.
- BF16 weights take about 2 bytes per parameter. Haru-4B at 5B params needs about 10 GB for weights alone, which matches its ~12 GB recommendation. Moshi and PersonaPlex at 7–8B need about 15–16 GB. NemotronLabs VoiceChat at 11B needs about 22 GB. MiniCPM-o 4.5 needs 11 GB even at int4.
- A 4-bit quant of Haru-4B would be around 3 GB in principle. **No official quantised build exists.** I found no evidence on how its continuous 64-dim acoustic latents behave under quantisation. Doing that work would be a research project, not a build step.
- Only **LFM2.5-Audio-1.5B** clearly fits, and it lacks tool calling and full-duplex.

### 3. Latency: p50 < 1 s, p95 < 1.5 s

- On the raw speech-in to speech-out loop, the full-duplex models easily beat the target *on datacenter GPUs*: Moshi ~200 ms, PersonaPlex 170 ms, NemotronLabs ~450 ms on H100, Haru at a 133 ms frame step. **None publishes a figure for a Jetson Orin Nano or RTX 4060.** NVIDIA lists only A100/H100/B200/RTX-6000 for VoiceChat and A100/H100 for PersonaPlex.
- Tool turns break the target regardless of model. FDB-v3 task-completion latencies are 4–10 s even for cloud systems. The map already plans filler speech during tool calls and retrieval, so S2S does not remove the need for that.

### 4. Barge-in, Backchannels and Hold Requests

- This is where S2S is strongest. Haru, Moshi and PersonaPlex are true dual-stream models that listen while speaking. PersonaPlex reports user-interruption takeover 0.95 and backchannel scores. VoiceChat reports 100 % takeover after interruptions and resumes after backchannels 93 % of the time (FDB-1.5).
- Gaps remain. VoiceChat "may not yet be able to systematically handle user backchannelling" and cannot be interrupted during tool execution. None of the cards documents the **Hold Request** behaviour (pause silently until the Caller returns); it would need prompting or fine-tuning.
- A cascaded pipeline can still meet this criterion with a streaming VAD plus a small turn-end or backchannel classifier. That is more engineering, but it is deterministic and testable.

### Telephone-band robustness (8 kHz)

- **No candidate reports any narrowband or telephone evaluation.** Their audio front ends are all wideband: Haru 24 kHz (VibeVoice tokenizer), Moshi and PersonaPlex 24 kHz (Mimi), VoiceChat 16 kHz in / 22.05 kHz out, MiniCPM-o 16 kHz in, LFM2.5 24 kHz out. 8 kHz calls would have to be upsampled. Missing 4–8 kHz energy plus AMR/codec artefacts is an untested domain shift. This matters most for full-duplex models, whose turn-taking was learned from wideband conversation audio.
- Cascaded ASR has a clearer path here: telephone-trained or fine-tunable ASR models exist, and fine-tuning ASR on 8 kHz audio is routine.

## Notes on "Haru 4B"

- The official model is `higurashi-ai/Haru-4B` on Hugging Face, with code at `github.com/higurashi-ai/Haru`. `hyperakrep/Haru-4B` is a duplicate ("Duplicated from higurashi-ai/Haru-4B"), not the official repo.
- **Architecture:** Qwen3.5-4B text backbone (32 layers, hidden size 2560) and a causal VibeVoice-based acoustic tokenizer (24 kHz, 3200 samples per latent, 7.5 Hz). User audio, model audio and model text are summed into one LM position, so "listening and speaking never wait for each other".
- **Languages:** nine, including English. **Voice** comes from a 3 s–3 min reference clip. **Persona** comes from a fixed-layout "character card".
- **Sibling model:** Haru-122B-A10B-Preview (MoE, 10B active). Its GGUF build needs about 14–20 GiB of VRAM plus 48–64 GB of RAM. Far out of budget.
- **Parameter count is inconsistent:** the name says 4B, but safetensors metadata says 5B, which presumably includes the audio modules. The card does not explain the gap.
- **Release date:** secondary sources say November 2026. The HF card does not state a date.

## Open questions

1. Will higurashi or the community publish a quantised (INT4/INT8) Haru-4B, and does audio quality survive it? This is the only route to 8 GB.
2. Will NVIDIA ship a smaller or commercial-licence VoiceChat, or release the delegation-token frontend from arXiv 2609.19334 as weights? That frontend is the natural "later swap-in" component.
3. Is the LFM Open License v1.0 acceptable for commercial Deployments (revenue threshold)? Is a tool-calling fine-tune of LFM2.5-Audio worth prototyping?
4. Real 8 kHz performance of any S2S model is unmeasured. A prototype ticket could run recorded calls through Haru/PersonaPlex on an RTX 4060, if quantised builds exist.

## Sources

- Haru-4B model card: https://huggingface.co/higurashi-ai/Haru-4B
- Haru README (official repo): https://raw.githubusercontent.com/higurashi-ai/Haru/main/README.md (repo: https://github.com/higurashi-ai/Haru)
- Haru-4B duplicate: https://huggingface.co/hyperakrep/Haru-4B
- NemotronLabs VoiceChat paper: https://arxiv.org/abs/2609.21967
- NemotronLabs VoiceChat NGC model page: https://catalog.ngc.nvidia.com/orgs/nim/nvidia/models/nemotron-labs-voicechat/-
- Frontend-backend tool calls in full-duplex models: https://arxiv.org/abs/2609.19334
- Full-Duplex-Bench-v3: https://arxiv.org/abs/2604.04847 (results: https://arxiv.org/html/2604.04847v1)
- PersonaPlex-7B model card: https://huggingface.co/nvidia/personaplex-7b-v1
- Moshiko model card: https://huggingface.co/kyutai/moshiko-pytorch-bf16
- MiniCPM-o 4.5 model card: https://huggingface.co/openbmb/MiniCPM-o-4_5 ; tech report: https://arxiv.org/abs/2604.27393
- LFM2.5-Audio-1.5B model card: https://huggingface.co/LiquidAI/LFM2.5-Audio-1.5B ; LFM2-Audio blog: https://www.liquid.ai/blog/lfm2-audio-an-end-to-end-audio-foundation-model ; liquid-audio repo: https://github.com/Liquid4All/liquid-audio
- Qwen2.5-Omni-3B model card: https://huggingface.co/Qwen/Qwen2.5-Omni-3B
- Qwen3.5-Omni (API only): https://arxiv.org/abs/2604.15804 ; https://help.aliyun.com/en/model-studio/qwen3-5-omni-flash
