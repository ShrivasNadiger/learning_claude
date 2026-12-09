---
title: "Define Handover mechanics on the phone line"
labels: [wayfinder:grilling]
parent: ../map.md
status: closed
assignee: ShrivasNadiger
blocked_by: [03]
---

# Define Handover mechanics on the phone line

## Question

Given what the modem and carrier allow, how does a Handover actually move the live call (transfer, conference, or callback), what does the Caller hear while it rings, and what happens on no answer?

_Context from Indian-rules research: the Handover dial-out to the Receptionist may need declaring to the operator under the TRAI TCCCPR Third Amendment; the device must not place AI-voiced callbacks to Callers in v1._

## Resolution

**Default: no live Handover. The agent escalates through Alerts and Messages only. A live Handover is an opt-in add-on per Deployment, done as conference-and-stay (muted) to a single Receptionist number.**

### Every Deployment (the default)

- **Caller asks for a human:** the agent says *"I'll let the staff know right away. Can I take a message so they can call you back?"* If the Caller says yes, it takes a **Message** (name, callback number confirmed, defaulting to the incoming number, and the reason) and raises a **high-priority Alert**. If the Caller declines, it still raises an Alert ("Caller asked for a human, no message left") with the number. **Two failed attempts** at the same question are treated the same way.
- **Emergency:**
  1. Raise an **Emergency Alert** at once, ranked above every other Alert.
  2. Say *"I've alerted the staff and someone will call you back to help. If this is life-threatening, please call 112 now."*
  3. Confirm the Caller's name and callback number in one quick question.
  4. **Never attempt a Handover**, even with the add-on, so the line stays free for the callback.
- Callbacks are always made by a human, never by the device (TRAI 2026).
- **Handover hours:** each Deployment has a weekly schedule plus holidays. Outside those hours, a request for a human goes straight to the Message flow.
- **Other calls while the line is busy:** call waiting is off, so new Callers hear busy. The device raises a **missed-call Alert** with the number.
- **Safety net if the device is down:** a Deployment setup step sets conditional call forwarding (unreachable / no reply) to the Receptionist number, from a handset or through the operator (USSD activation is suspended). Keep it simple.

### The Handover add-on (only for Deployments that ask for it)

- **Prerequisite:** the business pre-declares A2P use for the SIM to its operator ("call transfer to own staff"), pending the lawyer's confirmation.
- **Offer:** the agent says it is connecting the Caller to staff and also offers a Message instead.
- **Mechanism:** conference-and-stay, muted. The device puts the Caller on hold (`AT+CHLD=2`), dials the **one** configured Receptionist number (`ATD`), and lets it ring for about **25 s**. ECT is left out of v1 entirely.
- **What the Caller hears:** first *"Connecting you to the staff now, this can take up to half a minute. Please stay on the line."*, then the carrier's hold audio (to be confirmed in the modem prototype). There are no check-ins while it rings.
- **How the Receptionist accepts:** the device speaks a one-line whisper (*"Call from Priya about rescheduling. Say yes to take it."*) and merges (`AT+CHLD=3`) only when STT hears "yes". Voice is used because DTMF detection on VoLTE is unproven. Silence, voicemail or "no" drops that leg.
- **No answer or decline:** the agent returns to the Caller with *"Sorry, nobody could pick up"* and goes into the Message flow.
- **After the merge:** the device stays on the line muted, stops transcription and recording (India rules C4), logs "Handover connected", and hangs up when either the Caller or the Receptionist leaves.

Glossary: added **Message**; **Handover** is now marked as offered only by Deployments that enable it.
