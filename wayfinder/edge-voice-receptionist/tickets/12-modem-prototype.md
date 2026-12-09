---
title: "Prove call audio in and out, answering and transfer on the modem"
labels: [wayfinder:prototype]
parent: ../map.md
status: open
assignee:
blocked_by: [11]
---

# Prove call audio in and out, answering and transfer on the modem

## Question

On the dev kit: can the device answer a call to the SIM, stream the Caller's audio into software, play synthesised audio back, and transfer or conference the call to another number? Measure audio quality and added latency.

_Since [Define Handover mechanics on the phone line](17-handover-mechanics.md): live Handover is an opt-in add-on (conference-and-stay only, no ECT), so the conference test matters only for that add-on. Also record what the Caller hears on carrier hold, whether STT catches a whispered "yes" from the Receptionist leg, and confirm that call waiting can be turned off._
