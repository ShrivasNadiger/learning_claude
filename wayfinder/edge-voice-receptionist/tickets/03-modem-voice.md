---
title: "Which cellular modem carries call audio to Linux on Indian VoLTE networks, and can it transfer or conference calls?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# Which cellular modem carries call audio to Linux on Indian VoLTE networks, and can it transfer or conference calls?

## Question

Indian carriers are largely VoLTE-only. Which modem modules (e.g. Quectel EC25/EG25-G, SIMCom SIM7600) support VoLTE voice on Jio/Airtel/Vi bands, expose call audio to Linux (USB audio class, PCM/I2S, or serial), and support answering, DTMF, call transfer and three-way conference via AT commands? What carrier-side features (call forwarding, conference) does a Handover depend on?

## Resolution

**Primary: Quectel EC25-E (mPCIe on USB carrier, ~₹6,700; EG25-G equivalent) — all Indian bands incl. Jio's B5 plus 2G, VoLTE conference documented, audio over USB (UAC or raw PCM on serial) but 8 kHz only. Fallback: SIMCom SIM7600G-H dongle (₹4.5–6.5k), PCM over USB serial switchable to 16 kHz, but no India VoLTE evidence. Buy both for the prototype.** No source shows end-to-end Indian VoLTE call + host audio on a module; the prototype must prove it. Handover most likely to work: **conference-and-stay (muted)**: hold Caller, dial Receptionist, merge, device stays on the call (Jio 5+1 conferencing is pre-activated; the initiator likely can't drop). Line-releasing transfer (ECT) is unconfirmed on Indian carriers; callback is the guaranteed fallback; USSD call-forwarding activation suspended by DoT since Apr 2024. Use an ordinary voice SIM, test Airtel first (Jio riskiest). Latency: USB audio ~20–60 ms each way (est.), cellular network 150–400 ms each way, so the Caller perceives ~0.3–0.6 s more than the device budget. Software: thin Python adapter over AT + audio with ModemManager kept off the modem; asterisk-chan-quectel as reference. Nine risks for the prototype listed in the findings (incl. DTMF on VoLTE).

Findings: branch [`research/modem-voice`](https://github.com/ShrivasNadiger/learning_claude/blob/research/modem-voice/research/modem-voice.md) → `research/modem-voice.md`
