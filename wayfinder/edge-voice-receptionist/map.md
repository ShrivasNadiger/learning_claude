---
title: "Edge Voice Receptionist"
labels: [wayfinder:map]
---

# Edge Voice Receptionist

## Destination

A **build-ready architecture spec** for an on-device voice agent that answers calls to a company's SIM: chosen components and models, the interfaces between them, and a phased build plan, ready to hand to developers or agents.

## Notes

- Vocabulary: see [GLOSSARY.md](../../GLOSSARY.md) (Caller, Receptionist, Knowledge Pack, Booking, Integration, Handover, Alert, Message, Backchannel, Hold Request, Barge-in, Deployment).
- Skills: grilling + domain-modeling for grilling tickets; research for research tickets; prototype for prototype tickets.
- Standing constraints settled while charting:
  - All speech and LLM processing runs **on the device**; a cloud LLM is an optional fallback only.
  - Hardware: as cheap as possible, **≤ 8GB GPU memory**, about **$500** ceiling per device.
  - A **physical SIM** in a cellular modem is required; the phone line sits behind a telephony adapter so SIP can be added later.
  - **One company per Deployment**, **one call at a time** per SIM, **English only**.
  - Latency: **p50 < 1 s, p95 < 1.5 s** from end of Caller speech to agent audio; never more than ~1.5 s of dead air (filler speech during tool calls and retrieval).
  - Turn-taking: Backchannels don't stop the agent; Hold Requests pause it silently; Barge-ins stop it and discard the unspoken reply. The agent does **not** emit its own Backchannels (dropped after turn-detection research: phone round-trip makes them land late).
  - Knowledge Pack: admin uploads in the device web UI → background rebuild → activated between calls → previous pack kept for roll-back.
  - Every Integration, the built-in Booking calendar included, is an **MCP server**; companies with their own system plug in their MCP server instead.
  - First target: appointment-based small businesses (clinic, salon, service desk) with a generic Booking shape.
  - Escalation by default is **Alerts and Messages only**: the Caller asks for a human or two attempts fail → offer a Message plus a high-priority Alert; emergency → Emergency Alert, "staff will call you back, call 112 if life-threatening"; Alert-only for Bookings, unhappy Callers, and off-topic or unanswered questions; callbacks to Callers are made by humans, never by the agent (TRAI 2026). A live **Handover** (conference-and-stay to one Receptionist number) is an **opt-in add-on** per Deployment, never used for emergencies; details in [Define Handover mechanics on the phone line](tickets/17-handover-mechanics.md).
  - Strictly on-topic. Transcripts stored by default; audio recording optional per Deployment and announced; retention set per Deployment.
  - Agent core in **Python**; the Receptionist console is a device-served web app (LAN first) talking to the core over WebSocket, with push Alerts to phones.

## Decisions so far

<!-- one line per closed ticket -->

- [Is a 4B-class speech-to-speech model viable for this agent?](tickets/01-s2s-viability.md): No; cascaded pipeline, with full-duplex S2S only as a possible later turn-taking front-end ("Haru 4B" = higurashi-ai/Haru-4B, no tool calling, ~12GB).
- [Which streaming STT, tool-calling LLM and TTS models fit 8GB and meet the latency target?](tickets/02-cascade-models.md): Nemotron streaming 0.6B STT → Qwen3.5-4B INT4 → Kokoro-82M; meets latency on RTX 4060, not with a 4B LLM on Jetson Orin Nano; 8 kHz WER is the main risk.
- [Which cellular modem carries call audio to Linux on Indian VoLTE networks, and can it transfer or conference calls?](tickets/03-modem-voice.md): Quectel EC25-E primary, SIMCom SIM7600G-H fallback (16 kHz); Handover via conference-and-stay, callback fallback; end-to-end Indian VoLTE audio unproven.
- [What does Memvid .mv2 support for building, incremental rebuild and retrieval latency on edge hardware?](tickets/05-memvid.md): Usable offline as full-rebuild-and-swap only; ~10–30 ms retrieval (est.) in its own process; disable telemetry; project maintenance stalled, so pin 2.0.160 behind a swappable retrieval interface.
- [What fits and what does it cost: Jetson Orin Nano Super 8GB vs an RTX 4060 8GB mini-PC?](tickets/04-hardware-options.md): Neither; a used RTX 3060 12GB x86 box (~$550–795, ~$515 all-used) meets latency; Jetson is now pricier and slower; ceiling likely ~$650.
- [Which voice-agent framework fits a custom modem audio transport with interruption handling and MCP?](tickets/06-voice-framework.md): Pipecat with a custom modem transport and in-process Nemotron STT (reusing NVIDIA NeMo Voice Agent); native MCP; Hold Request handling is custom code.
- [Which VAD, turn-detection and backchannel models can tell Backchannel, Hold Request and Barge-in apart fast enough?](tickets/07-turn-detection.md): Silero VAD v6.3 + Smart Turn v3.2 on CPU, keyword rules on streaming STT text for Backchannel/Hold/Barge-in; agent Backchannels risky over phone latency (recommended off by default).
- [What Indian rules govern AI-answered business calls, call recording consent and Caller data?](tickets/08-india-rules.md): DPDP bites 13 May 2027 (SPDI until then); two-layer notice with spoken AI disclosure; ≥1-year retention floor; no AI-voiced callbacks or SMS (TRAI 2026); clinics: no medical advice, cloud off; 8 points for a lawyer.
- [Define Handover mechanics on the phone line](tickets/17-handover-mechanics.md): No live Handover by default (Alerts and Messages only; emergency → Alert, callback, 112 advice); opt-in add-on = conference-and-stay muted to one number, ~25 s ring, voice "yes" whisper to accept, fall back to a Message; call waiting off; forwarding safety net.

## Not yet specified

- **Component architecture**: process and service boundaries on the device (telephony adapter, voice engine, dialogue/agent core, Integration host, Knowledge Pack service, console) and the events between them. Becomes specifiable once the speech pipeline and framework are settled (Handover mechanics now are).
- **Cloud LLM fallback policy**: what triggers fallback (latency, failure, low confidence), what data may leave the device, and how a Deployment turns it on.
- **Dialogue design**: persona, greeting, on-topic guardrails, the exact on-topic refusal wording, and how the agent confirms Booking details by voice (spelling names, reading back dates and phone numbers).
- **Deployment configuration bundle**: the single config package per Deployment (SIM, Knowledge Pack, Integrations, persona, Receptionists, retention, Handover hours, the Handover add-on on/off and its Receptionist number) that a future fleet tool would push, plus the one-off setup checklist (conditional call forwarding as a device-down safety net, call waiting off, TRAI A2P pre-declaration before the Handover add-on is turned on).
- **Testing and evaluation**: how calls are simulated and scored for latency, grounding, tool-call correctness and turn-taking before a Deployment goes live. Needs a labelled set of a few hundred Caller overlaps (Backchannel / Hold Request / Barge-in / noise / echo) from real or role-played Indian-English calls.
- **Device security**: access control for the console and admin UI, secrets for company MCP servers.
- **Phased build plan**: the order of building, written last once the components are fixed.

## Out of scope

- Fleet management: remote updates and config for many Deployments from one place. The spec only ensures a single per-Deployment config bundle exists.
- Languages other than English.
- More than one simultaneous call per SIM, and more than one company per device.
- Agent-emitted Backchannels ("mm-hm" while the Caller talks): dropped by the user after [turn-detection research](tickets/07-turn-detection.md) showed 300–800 ms phone round-trip makes them land as the Caller resumes.
