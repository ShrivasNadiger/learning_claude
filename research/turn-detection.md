---
title: "Turn detection: VAD, end-of-turn and Backchannel / Hold Request / Barge-in classification"
ticket: wayfinder/edge-voice-receptionist/tickets/07-turn-detection.md
date: 2026-12-09
status: findings
---

# Turn detection for the Edge Voice Receptionist

The question: which VAD, turn-detection and backchannel models can tell a **Backchannel**, a **Hold Request** and a **Barge-in** apart fast enough? What latency and accuracy do they reach? Can they run on CPU next to the GPU models (Nemotron streaming STT, Qwen3.5-4B, Kokoro)? And how do existing agents produce their own Backchannels?

The setting is 8 kHz modem PCM (16 kHz possibly on a SIM7600), English with Indian accents, one call at a time, an RTX 3060 12 GB, and spare CPU cores.

**How the numbers are labelled:**
- **[M]**: measured by the cited source on stated data or hardware. This includes vendor-run measurements, which are flagged where relevant.
- **[V]**: a vendor's or author's claim, or a documented default, that nobody has reproduced.
- **[E]**: my estimate, with the reasoning shown.

## Recommendation

1. **VAD: Silero VAD v6.x (v6.3, Nov 2026), on CPU, run directly on the 8 kHz stream.**
   - It is MIT-licensed and handles 8 kHz natively.
   - Cost: under 1 ms per 30 ms chunk on one thread [V], so about 3 % of one core [E].
   - v6 matches v5 on call audio and is far better at rejecting noise. On noisy calls with no speech, it scores 0.71 accuracy against 0.44 for v5 and 0.15 for WebRTC [M, Silero's own benchmark].
   - Reject TEN VAD: 16 kHz only, plus a licence clause that bars uses that compete with Agora.
   - Reject WebRTC VAD: much worse on calls and on noise.
2. **End-of-turn: Silero `stop_secs` ≈ 0.2 s → Pipecat Smart Turn v3.2 (int8 CPU build, BSD-2) on the last ≤ 8 s of audio, upsampled to 16 kHz.**
   - If Smart Turn says "incomplete", fall back to a hard timeout of about 0.8–1.0 s of total silence. This mirrors NVIDIA's NeMo voice-agent defaults.
   - Start the LLM **preemptively** at VAD stop and discard the output if the Caller carries on.
   - Expected endpoint cost: about 0.25–0.35 s from the Caller's last phoneme to "turn committed" [E].
   - Reject LiveKit's open turn detector: its licence allows use *only inside the LiveKit Agents framework*. Reject TEN Turn Detection: it is a 7B model and too big. Keep NVIDIA `parakeet_realtime_eou_120m-v1` as a GPU upgrade path.
3. **Backchannel vs Hold Request vs Barge-in: a rule-based overlap classifier on the streaming STT partials, gated by VAD. No ML model in v1.**
   - When the agent is speaking and VAD fires (≥ ~150 ms of speech), enter **OVERLAP-PENDING** and keep talking. Then classify the first STT partial words:
     - **Hold list** ("wait", "hold on", "one sec/second/minute", "just a minute", "ek minute" …) → stop TTS, discard the unspoken reply, enter **HOLD**.
     - **Barge-in trigger words** ("no", "not", "actually", "but", "stop", "sorry" …) → immediate Barge-in.
     - **Backchannel list**, an exact whole-utterance match (NVIDIA ships 78 phrases; add Indian-English tokens such as "haan", "achha", "ji", "theek hai") → keep talking, *provided* no further word arrives within about 300 ms.
     - **Anything else**, once it reaches ≥ 2 non-backchannel words or ≥ 0.6–0.8 s of continuous speech → Barge-in.
   - This is the design NVIDIA's NeMo voice agent ships (exact-match backchannel list plus a 2-word forced-interrupt buffer) and Vapi's documented `acknowledgementPhrases` / `interruptionPhrases`. LiveKit staff suggest the same thing for self-hosted workers.
   - **Decision latency target:** about 0.4–0.7 s from Caller speech onset for one-word cases, and ≤ 0.8 s for Barge-in [E]. That is on a par with Krisp's audio model, whose mean interruption time is 0.83 s [M, vendor], and well under a 3-word rule at 1.53 s [M, vendor].
4. **Upgrade path if the rules misfire** (measure on recorded calls first):
   - A tiny text classifier (≤ 100 M parameters, CPU) trained on our logged overlaps plus the TEN Turn Detection "wait" data.
   - An audio interruption model: Krisp VIVA IP, which is commercial and needs an SDK licence. LiveKit's *adaptive interruption* model is **cloud-only**, so it is not usable on the device.
5. **Agent Backchannels: timing rules, not a model, in v1, and off by default until measured on real calls.**
   - Emit a pre-synthesised, cached Kokoro clip ("mm-hm", "okay", "I see") only when all of these hold:
     - the Caller has spoken ≥ 5 s in this turn;
     - there is a pause of ≥ 300–400 ms;
     - Smart Turn says "incomplete";
     - the last partial is not a question;
     - it has been ≥ 6–8 s since the last agent Backchannel.
   - The Caller hears it 150–400 ms after it is sent, so it often lands as they resume speaking. Keep it rare and quiet.
   - Inoue et al.'s VAP backchannel model (MaAI, MIT code, English model, real-time on CPU) is the research-grade upgrade. Its weights licence has to be checked first.
6. **Echo: there is no local acoustic loop on a USB-PCM modem, so the risk is *far-end* echo** from the Caller's handset (speakerphone, cheap phones) returning after a 300–800 ms round trip.
   - Use a three-layer guard:
     - (a) **WebRTC AEC3** (via `pywebrtc-audio`, CPU), with the far-end reference set to the exact PCM written to the modem and the bulk delay pre-aligned;
     - (b) a higher VAD threshold while the agent speaks;
     - (c) a **self-transcript guard**: ignore an overlap whose STT partial matches words the agent said ≤ 1 s earlier.
   - SpeexDSP is the fallback. It cannot cancel echo delayed beyond its filter tail, so it needs explicit delay alignment.
   - **Measure echo on the ticket-12 modem prototype before building any of this.**
7. **Placement.** VAD, Smart Turn, the overlap classifier, the Backchannel timer and AEC all run on **CPU** (about 1–2 cores in total [E]). Only STT, the LLM and TTS use the GPU. Optionally, the 120 M EOU model goes on the GPU later (about 0.3–0.5 GB [E]).
8. **Biggest risks:**
   - No published turn-taking or backchannel benchmark exists for Indian-accented English or for 8 kHz telephone audio. Every accuracy number below comes from wideband Western or Japanese data.
   - The STT-partial-based classifier is only as fast as the first stable partial word on 8 kHz audio.
   - Echo behaviour of the EC25 / SIM7600 on Indian VoLTE is unknown.

## 1. VAD candidates

| VAD | 8 kHz? | Frame | CPU cost | Quality (call / noise data) | Licence | Verdict |
|---|---|---|---|---|---|---|
| **Silero VAD v6 (v6.3, 2026-11-23)** | **Yes, native 8 k and 16 k** (8 k since v4 ONNX) [V] | ≥ 30 ms chunk (256 samples @ 8 k, 512 @ 16 k) | < 1 ms per chunk, one thread [V]; ~2 MB model | Earnings-21 calls: ROC-AUC 0.95, acc 0.92. Noisy calls with no speech: acc 0.71 (v5 0.44, WebRTC 0.15). ESC-50 noise: 0.87 (v5 0.61) [M, Silero benchmark, 16 kHz] | MIT | **Use** |
| TEN VAD (Agora) | **No**, 16 kHz only [V] | 10 / 16 ms hop | RTF 0.0086 vs Silero 0.0127 on Xeon [M, vendor]; ~306 KB | "Superior precision" vs Silero / WebRTC (PR curves only). Says Silero lags "several hundred ms" at speech→silence transitions [V, vendor] | Apache-2.0 **plus conditions**: no deployment that competes with Agora's offerings; only for your app and direct users | Reject (licence, 16 k only) |
| WebRTC VAD (GMM) | Yes | 10/20/30 ms | negligible | Earnings-21 ROC-AUC 0.86, acc 0.89. Noise-only acc 0.15 [M, Silero benchmark] | BSD | Reject (false triggers on noise) |
| NeMo MarbleNet / Frame-VAD | 16 k | 20 ms frames | small; GPU or CPU | No telephone benchmark found | NVIDIA / Apache | Not needed; Silero is the community default in Pipecat, LiveKit and NVIDIA's own NeMo voice agent |
| Krisp VIVA VAD | not stated | — | CPU | — | Commercial SDK | Only if Krisp is licensed anyway |

Notes:
- NVIDIA's own reference voice agent uses **Silero** through Pipecat, with confidence 0.6, start_secs 0.1, stop_secs 1.2 (0.2 in `default_nvidia.yaml`) and min_volume 0.2 [V].
- Pipecat's defaults are start_secs 0.2 and stop_secs 0.2 [V].
- TEN's claim that Silero lags at the end of speech matters for endpointing. Silero's `stop_secs` hysteresis is what really sets that lag, and 0.2 s is the common setting [E].

## 2. End-of-turn (semantic or acoustic) detectors

| Detector | Input | Size | Latency | Accuracy (published) | Licence | Fit for us |
|---|---|---|---|---|---|---|
| **Pipecat Smart Turn v3.2** | **Audio only**, 16 kHz mono, ≤ 8 s window, left-padded | ~8 M params (Whisper-tiny encoder + linear head). CPU int8 ≈ 8 MB; GPU fp32 ≈ 32 MB | "as low as 10 ms on some CPUs, < 100 ms on most cloud instances"; ~65 ms on a Pipecat Cloud 1x instance [V]; 36–37 ms on an Apple M5 Pro [M, third party] | Krisp's benchmark: balanced acc 77.4 %, AUC 88.8, FPR 0.09, 63 % of shifts caught within 200 ms [M, competitor-run]. v3.2: 40 % fewer errors on short replies ("yes", "okay") and cafe/office noise added [V]. A third-party paper gives 58.9 % recall and 800–1300 ms median detection latency in its own setup [M, third party] | **BSD-2** | **Use**: runs on CPU, no framework lock-in. Lists Hindi but not Indian English. Never tested on 8 kHz telephone audio, so it must be upsampled and evaluated |
| LiveKit turn detector (text, multilingual) | Text transcript | Qwen2.5-0.5B distilled, int8 ONNX, 396 MB, < 500 MB RAM | 50–160 ms per turn on CPU [V] | English TPR 99.3 % / TNR 87.0 %; Hindi 99.4 / 96.3 [V] | **LiveKit Model License: "can only use them together with the LiveKit Agents framework"** | Only if ticket 06 picks LiveKit Agents. Deprecated in favour of multimodal |
| LiveKit multimodal turn detector (`v1` / `v1-mini`) | Audio (+ agent's last message for v1) | v1-mini ~310–340 MB RAM | v1 runs on LiveKit Cloud Inference; v1-mini on local CPU. Commits the turn if no prediction arrives within ~1 s [V] | Krisp's benchmark of "LiveKit": balanced acc 82.7 %, AUC 88.7 [M, competitor-run] | v1-mini: LiveKit Model License (framework-locked) | Same as above |
| **NVIDIA `parakeet_realtime_eou_120m-v1`** | Audio → streaming ASR emitting `<EOU>` (and `<EOB>`, end of backchannel, in NVIDIA's agent) | 120 M, FastConformer-RNNT, 16 kHz | 80–160 ms ASR. EOU detection latency p50 160 ms, p90 280 ms, p95 320 ms (TTS audio + appended silence) [M, NVIDIA] | EOU accuracy not reported; average WER 9.3 % (Open ASR) | NVIDIA Open Model License (commercial OK) | **Upgrade candidate**: a second, small GPU model next to Nemotron 0.6B (which has no EOU token), or a replacement STT if its WER on 8 kHz is acceptable |
| Krisp VIVA Turn Prediction v3 | Audio | ~9 M params, 30 MB SDK, CPU | 69 % of shifts within 200 ms [M, vendor] | Balanced acc 87.9 %, AUC 94.1, FPR 0.10 [M, vendor] | Commercial (SDK key, pricing not public) | Best published numbers, but a paid SDK and 8 kHz support is not stated |
| TEN Turn Detection | Text | **Qwen2.5-7B (8 B)** | not stated | English: finished 90.6 %, unfinished 98.4 %, **wait 91 %** [M, vendor test set] | Apache-2.0 | Too big for the shared GPU. **Its "wait" class (user asks AI not to speak) and test set are useful training and evaluation data for our Hold classifier** |
| Deepgram Flux / OpenAI semantic_vad | Audio (cloud) | — | — | Flux balanced acc 87.1 % in Krisp's table [M, competitor-run] | Cloud only | Not on-device; reference only |
| Hierarchical EOT (arXiv 2603.13379) | MFCC + per-speaker features, causal | 1.14 M | median 36 ms [M, authors] | backchannel F1 70.6 %, recall 87.7 % vs Smart Turn 58.9 % [M, authors] | Paper; code not checked | Research watch |
| FastTurn (arXiv 2604.01897) | Streaming CTC + acoustic | — | "lower interruption latency" (no numbers in abstract) | Releases a test set with backchannels and overlap | Paper | Research watch; possible evaluation set |

**Reference end-of-turn timings** (NVIDIA NeMo voice agent docs) [V]:
- **Silero + Smart Turn v3:** Smart Turn decides after 0.2 s of silence. The fallback closes the turn at about 0.8 s of total silence. `<EOU>` can end it earlier.
- `default_nvidia.yaml` (stop_secs 0.2): about **0.8–1.0 s** end-of-turn latency, measured as last ASR text to decision.
- `stop_secs` 1.2 config: about 1.8 s or more.

**What this means for our budget** [E]:
- The ticket-02 stack needs about 0.5–0.6 s from turn commit to first audio. So endpointing has to commit within about **0.3–0.4 s** on clear "complete" turns to hit p50 < 1 s.
- That rules out silence-only endpointing (≥ 0.5 s) as the primary mechanism and argues for **preemptive LLM generation at VAD stop**.
- LiveKit and Pipecat both ship this. LiveKit's `preemptive_generation` is on by default [V].

## 3. Telling Backchannel, Hold Request and Barge-in apart

### 3.1 How production systems do it

| System | Mechanism | Defaults / numbers | Available on-device? |
|---|---|---|---|
| **NVIDIA NeMo voice agent** (`turn_taking.type: nemo`) | Silero VAD + ASR `<EOU>`/`<EOB>` tokens. `backchannel_phrases.yaml` (78 phrases, e.g. "uh huh", "mhmm", "okay", "right", "sure", "i see") is matched **exactly** after normalisation, **only while the bot is speaking**. A match is logged as "(uh huh)" and never reaches the LLM. Longer speech, or `max_buffer_size` = **2 completed words**, forces an interrupt without waiting for EOU. `bot_stop_delay` 0.5 s stops a trailing "okay" from opening a new turn | [V] | **Yes**: open source, the closest template to our design |
| **Vapi** `stopSpeakingPlan` | `numWords` (default 0), `voiceSeconds` 0.2 s, `backoffSeconds` 1 s. **`acknowledgementPhrases`** never interrupt: "i understand, i see, i got it, i hear you, im listening, im with you, right, okay, ok, sure, alright, got it, understood, yeah, yes, uh-huh, mm-hmm, gotcha, mhmm, ah, yeah okay, yeah sure". **`interruptionPhrases`** always interrupt at once: "stop, shut, up, enough, quiet, silence, but, dont, not, no, **hold, wait**, cut, pause, nope, nah, nevermind, never, bad, actually" | [V] | Cloud product; the lists are reusable |
| **LiveKit Agents** | `interruption.mode` = `adaptive` (audio barge-in model) or `vad`. `min_duration` 0.5 s, `min_words` 0, `false_interruption_timeout` 2.0 s, `resume_false_interruption` True, `backchannel_boundary` (1.0, 1.0) s. Adaptive model: **86 % precision / 100 % recall at 500 ms overlap, rejects 51 % of VAD barge-ins, ≤ 30 ms inference, median 216 ms of audio to trigger** | [V/M vendor] | **No**: the adaptive model runs in LiveKit Cloud. Staff: "for production level usage we require the agent to be hosted by LiveKit cloud". Suggested self-hosted workaround: VAD mode + a backchannel classifier on interim STT |
| **Pipecat** | User-turn-start strategies: VAD, transcription, **`MinWordsUserTurnStartStrategy(min_words=3)`** (one-word "okay" ignored), or **Krisp VIVA IP** (`threshold` 0.5, 10–32 ms frames, `.kef` model + API key) | [V] | Min-words: yes. Krisp: commercial SDK, local model file |
| **Krisp VIVA Interruption Prediction v1** | Audio model, ~6 M params, 24 MB, CPU | Threshold 0.4: **mean interruption time 0.833 s, FPR 5.9 %**, balanced acc 0.906. vs **3-word rule: MIT 1.528 s, FPR 3.6 %, balanced acc 0.948**. vs **Silero VAD alone: MIT 0.375 s, FPR 66.3 %**. Test set: 1,182 backchannels / 539 interruptions [M, vendor] | Commercial SDK, on CPU |
| **Retell** | `interruption_sensitivity` 0–1 (API default 1, dashboard 0.9); backchannel settings in §4 | [V] | Cloud |
| **OpenAI Realtime** | `server_vad` (threshold, prefix_padding_ms, silence_duration_ms) or `semantic_vad` (eagerness low/medium/high/auto); `interrupt_response` flag. No backchannel concept documented | [V] | Cloud |
| **Deepgram guidance** | Energy VAD fired on 45 % of backchannels or noise (52 % in casual talk). Policy: a lone affirmative (mhmm, uh-huh) → hold; a negative (uh-uh, nuh-uh, mm-mm) → yield; affirmative *followed by more speech* → yield; unmatched → barge-in. "right / yeah / okay" are ambiguous. Listeners backchannel ~7× more often than they interrupt | [M/V vendor] | Policy is reusable |

**Takeaways:**
- (a) Plain VAD barge-in is unusable: about 2 in 3 overlaps are false positives [M, Krisp].
- (b) Word-based rules are the most *accurate* cheap baseline, but a fixed 3-word threshold is slow, at about 1.5 s.
- (c) Audio models (Krisp, LiveKit adaptive) cut that to about 0.2–0.8 s, but neither is open and on-device.
- (d) Every production system that handles Hold Requests does so **lexically**: Vapi's "hold"/"wait" interruption phrases, and TEN's "wait" class.

### 3.2 Recommended overlap state machine (v1, rules on STT partials)

Applies only while the agent is speaking, or within `bot_stop_delay` ≈ 0.5 s after it stops:

| Step | Trigger | Action | Expected decision time from Caller onset [E] |
|---|---|---|---|
| 0 | Silero speech prob ≥ threshold (raised while the agent talks) for ≥ 150 ms | Enter OVERLAP-PENDING; **agent keeps talking**; start a 0.8 s overlap timer | 0.15 s |
| 1 | First partial word ∈ **Hold list** ("wait", "hold on", "hold", "one sec(ond)", "one minute", "just a minute/sec", "give me a (sec/minute)", "ek minute", "ruko") | Stop TTS, discard the unspoken reply, go to **HOLD** (silent). Leave HOLD on the next Caller speech, treated as a normal turn. After ~30–45 s of silence, say "Are you still there?" | 0.4–0.6 s |
| 2 | First partial word ∈ **Barge-in trigger list** ("no", "not", "nope", "actually", "but", "sorry", "stop", "excuse me", "what", "sorry?") | Barge-in: stop TTS, discard the reply, run the normal turn | 0.4–0.6 s |
| 3 | Whole utterance ∈ **Backchannel list** (NVIDIA 78 + Vapi list + Indian English: "haan", "haan ji", "ji", "achha", "theek hai", "okay okay", "hmm", "right right") and no new word within ~300 ms of its end | Drop it (log only); agent continues | 0.5–0.8 s (resolves while the agent keeps talking, so no audible cost) |
| 4 | ≥ 2 non-backchannel words, **or** continuous speech > 0.8 s with no stable partial | Barge-in | ≤ 0.8 s |
| 5 | VAD fired but no words after `false_interruption_timeout` (~1.5–2 s) | Treat as noise; continue (agent never stopped) | — |

**Why rules suffice for v1** [E]:
- Hold Requests and Backchannels are a short, closed vocabulary. The open-ended class (Barge-in) is the default.
- Because the agent *keeps talking* until a decision, a slow decision on a Backchannel costs nothing audible.
- Only Barge-in and Hold decisions are latency-critical. Both are usually decided on the first word or two.

**Where rules break** [E]:
- Code-mixed or accented tokens the STT mis-hears at 8 kHz.
- "Okay, so…" openings.
- "Wait, what about Tuesday?" This is lexically a Hold but semantically a Barge-in. Mitigation: if more speech follows "wait" within ~0.5 s, re-classify as a Barge-in.
- Log every overlap (audio, partials, decision, what the Caller did next) to build the training set for a tiny classifier later. Deepgram recommends the same instrumentation.

**Hold Request when the agent is silent:**
- A Caller "one sec" at the end of their own turn should not trigger an LLM reply.
- Route it through the same Hold list before the LLM, and answer with silence (optionally a cached "Sure, take your time") [E].

### 3.3 Latency budget (agent speaking → Caller barges in)

| Segment | Time | Basis |
|---|---|---|
| Caller onset → device receives audio | 150–400 ms | VoLTE one-way [M, ticket 03] |
| VAD confirm | 100–150 ms | Silero start_secs [V] |
| First word spoken + STT partial (160 ms chunks, GPU) | 250–450 ms | [E]: word duration + one to two chunks |
| Rule check | < 1 ms | [E] |
| Stop TTS playback + modem buffer flush | 20–60 ms | [E, ticket 03 host-path figure] |
| Agent audio stops at the Caller's ear | +150–400 ms | VoLTE one-way |
| **Device-side decision (onset at device → stop)** | **≈ 0.4–0.65 s** | [E] |
| **What the Caller perceives (they start → agent goes quiet)** | **≈ 0.7–1.5 s** | [E]; the network legs dominate and cannot be reduced on-device |

For comparison: Krisp IP has a mean of 0.83 s and the 3-word rule 1.53 s (device-side, no network) [M, vendor].

## 4. Agent-produced Backchannels

| Source | How it decides | Numbers |
|---|---|---|
| **Retell** | `enable_backchannel` (default false), `backchannel_frequency` 0–1 (default 0.8), per-voice word lists (e.g. "okay, uh-huh, mhmm, yah"). The mechanism is not disclosed. Guidance: use natural pauses, sparing cues in long descriptions, **none after a question**, no cheerful cue after bad news, start at low frequency | [V] |
| **NVIDIA NeMo agent, Vapi, LiveKit, Pipecat** | No documented agent-side backchannel feature (they only suppress the user's) | [V, absence in docs] |
| **VAP backchannel prediction** (Inoue, Lala, Skantze, Kawahara 2024/25) | Frame-level (10 Hz) timing and type (continuer vs assessment) from two-channel audio, fine-tuned VAP | Japanese: timing F1 42.9; CPU RTF 0.16–0.23 on an i7-11700 [M, authors]. Multilingual (JA/EN/ZH, ~300 h) version Dec 2025, CPU real-time [V] |
| **MaAI toolkit** (Kyoto) | Real-time VAP turn-taking, backchannel timing/type and backchannel *detection*. English, Chinese and Japanese; single-channel models since Aug 2026 | Code MIT; **model weight licences per model card, commercial use unconfirmed**; no latency numbers [V] |
| EMNLP 2024 study (cited by Deepgram) | Agent backchannels raised engagement, but too many made agents seem *less* attentive | [M, cited secondhand, not checked] |

**Recommended v1 rule** [E]:
- **Conditions to emit:** the Caller's turn so far is ≥ 5 s, VAD silence is ≥ 350 ms, and Smart Turn's p(complete) is < 0.3. The last STT partial must not end in "?" or a wh-question pattern. It must be ≥ 7 s since the last agent backchannel, and the agent must not be in HOLD.
- **Clips:** play one of 3–4 cached Kokoro clips of ≤ 400 ms ("mm-hm", "okay", "I see", "right") at reduced gain.
- **Echo handling:** treat the agent's own backchannel as "bot speaking" for echo and overlap purposes.
- **Upgrade later:** MaAI single-channel English backchannel timing on CPU (RTF ≈ 0.2 [E from the paper]), if the weights licence allows.

**Phone-line risk** [E]:
- The cue reaches the Caller 150–400 ms after the pause began on our side. By then about 300–800 ms of real time has passed since they paused.
- Callers often resume within that window, so the "mm-hm" overlaps their speech or sounds like the agent trying to take the turn. The Caller may then stop, and both sides wait.
- Mitigations:
  - Keep it rare: about one every 7+ s, only in long Caller monologues.
  - Keep it short and quiet.
  - **Ship with agent Backchannels behind a per-Deployment flag, default off**, until A/B listening tests on real VoLTE calls show they help.
- The ~1.5 s dead-air rule is better served by *filler speech before tool calls* (ticket 02) than by Backchannels.

## 5. Echo and self-interruption

| Item | Finding | Tag |
|---|---|---|
| Local echo path | The EC25 (UAC or tty) and SIM7600 (USB serial) carry digital 8 kHz PCM; there is no speaker or microphone on the device, so **no local acoustic loop** | [E from ticket 03] |
| Remaining echo sources | (1) far-end acoustic echo from the Caller's handset, especially on speakerphone or with cheap handsets whose own AEC is weak, arriving after the VoLTE round trip (~300–800 ms); (2) any sidetone or loopback in the modem DSP (unverified) | [E] |
| Why it matters | Echo of the agent's voice triggers VAD and becomes a false Barge-in. Plain VAD already shows 66 % false interruptions on clean data [M, Krisp] | — |
| **WebRTC AEC3** | Has an echo-path delay estimator (matched filters; maximum lag set by `delay.num_filters` × window, so configurable rather than a fixed field). Python: `pywebrtc-audio` (examples at 16 kHz; instances not thread-safe). 8 kHz support is unclear in community reports, so **run it at 16 kHz after upsampling** | [V / E] |
| **SpeexDSP AEC** | Tail ≈ ⅓ of reverb time (100 ms = 800 samples @ 8 kHz); ~20 ms frames. **"Cannot remove a signal that it hasn't yet received"**: delay beyond the tail is not cancelled. A tail that is too long hurts adaptation. So a 300–800 ms network echo needs the reference **pre-delayed** by a measured bulk delay | [V, Speex manual] |
| Reference timing | Feed the AEC the *exact* frames written to the modem, timestamped. A mis-aligned reference breaks AEC (noted by `echoff` for PipeWire setups) | [V] |
| **Cheap extra guards** | (a) Raise the Silero threshold and minimum duration while the agent speaks. (b) **Self-transcript guard**: drop an overlap whose STT partial fuzzy-matches the agent's own words from the last ~1 s. (c) `bot_stop_delay` ≈ 0.5 s | [E]; (c) [V, NVIDIA] |

**Recommendation:**
- Build (a) and (b) first; they are cheap and need no DSP tuning.
- Add AEC3 only if the ticket-12 recordings show measurable echo on real Indian VoLTE calls, using a speakerphone Caller as the worst case.

## 6. Placement and CPU / GPU budget

| Component | Where | Cost [E unless noted] |
|---|---|---|
| Silero VAD v6 (8 kHz stream) | CPU, 1 thread | < 1 ms per 30 ms chunk [V], ~3 % of a core |
| Resample 8 → 16 kHz | CPU | negligible (soxr / scipy polyphase) |
| Smart Turn v3.2 int8 | CPU, invoked only at VAD stop | ~10–70 ms per call [V]; budget 50 ms on a desktop x86 core |
| Overlap rule classifier + hold / backchannel lists | CPU, in the agent core | < 1 ms |
| Agent Backchannel timer + cached clips | CPU | negligible (clips pre-rendered by Kokoro at boot) |
| AEC3 (if needed) | CPU, 1 thread | a few % of a core (10 ms frames) |
| *Optional* parakeet_realtime_eou_120m | GPU | ~0.3–0.5 GB VRAM, fits beside ~6–6.5 GB used on the 12 GB 3060 |
| *Optional later* tiny text classifier (≤ 100 M) | CPU | ~5–20 ms per partial |

Total: about 1–2 CPU cores at most. No GPU memory is needed for the v1 turn-taking stack.

## 7. End-to-end turn budget (agent idle, Caller finishes speaking)

| Segment | p50 target | Notes |
|---|---|---|
| Silero `stop_secs` | 200 ms | [V default] |
| Smart Turn v3.2 inference | 30–70 ms | [V] |
| STT final flush (one 160 ms chunk) | in parallel with the above | [E] |
| **Turn commit** | **≈ 250–300 ms** | Fallback to commit at 0.8–1.0 s of silence if Smart Turn says "incomplete" |
| LLM TTFT + Kokoro first chunk | ≈ 500–600 ms | ticket 02 [E] |
| **Device total** | **≈ 0.75–0.9 s** | Meets p50 < 1 s with little margin. Preemptive LLM start at VAD stop recovers ~100–250 ms |
| p95 drivers | Smart Turn "incomplete" false negatives → 0.8–1.0 s fallback; tool calls | p95 < 1.5 s is at risk on fallback turns. Tune the fallback timeout on real calls |

## 8. Risks and open items for the prototype

1. **Indian-accented English and code-mixing.**
   - No published turn-taking, backchannel or interruption benchmark covers Indian English. Smart Turn and LiveKit list *Hindi*, not Indian English.
   - Backchannel tokens differ ("haan", "achha", "ji", "theek hai", "hmm hmm"), and so do hold phrases ("one minute", "ek second").
   - Action: build the lists from real calls; measure the STT's transcription of these tokens at 8 kHz.
2. **8 kHz audio.**
   - Smart Turn, the parakeet EOU model and the Krisp models are trained and benchmarked at 16 kHz or wideband. The telephone band removes 4–8 kHz cues.
   - Action: evaluate Smart Turn accuracy on upsampled recordings from ticket 12; consider fine-tuning (the training code is open, BSD-2).
3. **First-partial latency of Nemotron on 8 kHz.** The rules depend on the first stable word. Measure onset → first partial on modem audio.
4. **Echo** from far-end handsets and modem DSP is unmeasured. Record speakerphone calls on ticket 12.
5. **Agent Backchannels on a 300–800 ms round trip** may do more harm than good. Default off; run listening tests.
6. **Licences:**
   - LiveKit turn-detector models are locked to the LiveKit Agents framework. This couples to ticket 06.
   - TEN VAD has an anti-competition clause.
   - The Krisp SDK is commercial with no public pricing.
   - MaAI weight licences are unverified.
7. **Evaluation set needed:** at least a few hundred labelled overlaps (Backchannel / Hold / Barge-in / noise / echo) from real or role-played Indian VoLTE calls. This feeds ticket 13 (turn-taking design) and the testing plan.

## Sources

VAD
- Silero VAD repo (MIT, 8/16 kHz, < 1 ms per chunk): https://github.com/snakers4/silero-vad
- Silero VAD version history (v6.0 2025-08-25, v6.3 2026-11-23): https://github.com/snakers4/silero-vad/wiki/Version-history-and-Available-Models
- Silero VAD quality metrics (Earnings-21, noise sets, WebRTC comparison): https://github.com/snakers4/silero-vad/wiki/Quality-Metrics
- TEN VAD repo: https://github.com/TEN-framework/ten-vad ; licence conditions: https://raw.githubusercontent.com/TEN-framework/ten-vad/main/LICENSE

End-of-turn
- Pipecat Smart Turn repo (v3.2, BSD-2, 16 kHz, 8 s window, latency): https://github.com/pipecat-ai/smart-turn
- Smart Turn v3 announcement: https://www.daily.co/blog/announcing-smart-turn-v3-with-cpu-inference-in-just-12ms/
- Smart Turn v3.1: https://www.daily.co/blog/improved-accuracy-in-smart-turn-v3-1/
- Smart Turn v3.2: https://www.daily.co/blog/smart-turn-v3-2-handling-noisy-environments-and-short-responses/
- Smart Turn model card: https://huggingface.co/pipecat-ai/smart-turn-v3
- LiveKit turn detector docs: https://docs.livekit.io/agents/build/turns/turn-detector/
- LiveKit turn detector model card and licence: https://huggingface.co/livekit/turn-detector ; https://huggingface.co/livekit/turn-detector/blob/main/LICENSE
- NVIDIA parakeet_realtime_eou_120m-v1: https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1
- NVIDIA nemotron-speech-streaming-en-0.6b (no EOU token, chunk sizes): https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b
- TEN Turn Detection: https://huggingface.co/TEN-framework/TEN_Turn_Detection
- Krisp turn-taking and interruption prediction benchmarks (May 2026): https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/
- Hierarchical EOT model (arXiv 2603.13379): https://arxiv.org/abs/2603.13379
- FastTurn (arXiv 2604.01897): https://arxiv.org/abs/2604.01897

Interruption and backchannel handling
- NVIDIA NeMo voice agent, turn-taking and backchannels: https://docs.nvidia.com/nemo/labs-voice-agent/about/core-concepts/speech-pipeline/turn-taking-backchannels
- LiveKit turns and interruptions: https://docs.livekit.io/agents/logic/turns/
- LiveKit turn-handling options (defaults): https://docs.livekit.io/reference/agents/turn-handling-options/
- LiveKit tuning guide: https://docs.livekit.io/agents/logic/turns/tuning/
- LiveKit adaptive interruption handling (blog, numbers): https://livekit.com/blog/adaptive-interruption-handling
- LiveKit adaptive interruption docs: https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/
- LiveKit community, adaptive interruption is cloud-only for production: https://community.livekit.io/t/roadmap-for-adaptive-interruption-handling-in-self-hosted-livekit-workers/1172
- Pipecat speech input / VAD defaults: https://docs.pipecat.ai/guides/learn/speech-input
- Pipecat user turn strategies: https://docs.pipecat.ai/server/utilities/turn-management/user-turn-strategies
- Pipecat interruption strategies (MinWords): https://docs.pipecat.ai/server/utilities/interruption-strategies
- Pipecat Krisp VIVA IP strategy: https://reference-server.pipecat.ai/en/latest/api/pipecat.turns.user_start.krisp_viva_ip_user_turn_start_strategy.html
- Vapi speech configuration: https://docs.vapi.ai/customization/speech-configuration
- Vapi assistant API (stopSpeakingPlan phrase lists): https://docs.vapi.ai/api-reference/assistants/create
- OpenAI Realtime VAD guide: https://developers.openai.com/api/docs/guides/realtime-vad
- Deepgram, backchannels vs interruptions: https://deepgram.com/blog/backchannels-vs-interruptions-voice-agents
- Retell interaction configuration: https://docs.retellai.com/build/interaction-configuration
- Retell on backchanneling: https://www.retellai.com/blog/how-backchanneling-improves-user-experience-in-ai-powered-voice-agents

Backchannel prediction research
- Inoue et al., "Yeah, Un, Oh": https://arxiv.org/html/2410.15929v2
- Inoue et al., multilingual backchannel prediction (Dec 2025): https://arxiv.org/abs/2512.14085
- MaAI toolkit: https://github.com/MaAI-Kyoto/MaAI

Echo cancellation
- Speex manual, echo cancellation: https://www.speex.org/docs/manual/speex-manual/node7.html
- WebRTC AEC3 echo path delay estimator: https://webrtc.googlesource.com/src/+/main/modules/audio_processing/aec3/echo_path_delay_estimator.cc
- pywebrtc-audio (Python AEC3 bindings): https://pypi.org/project/pywebrtc-audio/
- echoff (reference-timing note): https://pypi.org/project/echoff/
- Ticket 03 findings (modem audio formats, VoLTE delay): branch `research/modem-voice`, `research/modem-voice.md`
