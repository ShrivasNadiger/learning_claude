---
title: "Design privacy, consent and retention for Caller data"
labels: [wayfinder:grilling]
parent: ../map.md
status: open
assignee:
blocked_by: []
---

# Design privacy, consent and retention for Caller data

## Question

Using the Indian-rules checklist: what exact spoken notice and consent flow opens each call (AI disclosure, recording, cloud fallback), what is stored where and for how long (processing log, transcripts, recordings, Bookings) given Rule 8(3)'s one-year minimum, how erasure requests and proof of consent are handled, what clinic Deployments do differently, and which open points the spec ships with as "lawyer to confirm"?

_Context from the speech-pipeline decision: **no transcripts are stored**; the device keeps a **Call Record** (Caller number, date/time, duration, outcome, plus the Booking reference, message text or Alert reason the call produced). The live transcript exists only on the console during the call. Decide whether the Call Record satisfies the processing-log retention floor and how long it is kept._
