---
title: "What Indian rules govern AI-answered business calls, call recording consent and Caller data?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# What Indian rules govern AI-answered business calls, call recording consent and Caller data?

## Question

Cover DPDP Act 2023 obligations for transcripts and recordings, TRAI/DoT rules relevant to automated answering on a business SIM, recording-announcement requirements, and any rules on disclosing that the Caller is speaking to an AI.

## Resolution

_Research, not legal advice._ **Most DPDP obligations bite on 13 May 2027; until then SPDI Rules 2011 apply (health data = sensitive, written/electronic consent for clinics).** The business is the Data Fiduciary; the vendor is a Data Processor only if it touches Caller data, so ship a template DPA and design for no routine vendor access. Notice: two layers: a short spoken notice at call start (AI, what is kept and why, recording/cloud if on, where the full notice is) plus a written notice online; spoken "yes" with stored proof for recording, retained transcripts and cloud fallback; Booking data likely needs no consent. **Rule 8(3) requires keeping personal/traffic data and processing logs ≥ 1 year**, clashing with short retention; proposed 1-year log + 1-year encrypted transcripts, recording off by default (lawyer to confirm). Recording announcement isn't statutory but DPDP/SPDI make it effectively required. AI disclosure: IT Rules (20 Feb 2026) bind intermediaries only; disclose anyway in the first sentence, never clone a real voice. **Telecom: TRAI TCCCPR Third Amendment (18 Sep 2026) treats software-initiated artificial-voice calls as declared automated calls: no AI-voiced callbacks in v1 (Receptionists call back), declare the Handover dial-out to the operator, no SMS from the device.** Clinics: no symptom collection, no medical advice, emergencies → 112 + Handover, cloud fallback off by default. Eight questions need a lawyer (see findings).

Findings: branch [`research/india-rules`](https://github.com/ShrivasNadiger/learning_claude/blob/research/india-rules/research/india-rules.md) → `research/india-rules.md`
