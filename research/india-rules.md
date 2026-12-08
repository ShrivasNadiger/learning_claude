---
title: "India rules: AI-answered business calls, call recording consent and Caller data"
ticket: wayfinder/edge-voice-receptionist/tickets/08-india-rules.md
date: 2026-12-09
status: findings
---

# Indian rules for AI-answered business calls, call recording and Caller data

> **This is research, not legal advice.** It is a planning input for the spec, written from primary texts where I could read them. Every item marked **[Lawyer]** needs confirmation by an Indian technology/privacy lawyer before a Deployment goes live. Most of the DPDP regime only starts to bite on **13 May 2027**, and MeitY has publicly considered moving dates earlier. Re-check the timelines before launch.

**How claims are labelled.**
- **[P]**: I read it in the primary text (Gazette, Act, Rules, regulator press release). Section or rule numbers are given.
- **[S]**: secondary source (law-firm note, news report) that I could not check against the primary text.
- **[E]**: my inference or interpretation, with the reasoning shown.

In the checklist, **LEGAL** means a requirement under a law in force or with a notified start date. **RECOMMENDED** means good practice or risk reduction, not a strict legal duty. **[Lawyer]** means the legal position is unclear or depends on interpretation.

---

## Compliance checklist the spec must satisfy

### A. Roles and contracts

| # | Item | Status |
|---|---|---|
| A1 | The **business (clinic, salon, service desk) is the Data Fiduciary**: it decides why and how Caller data is processed. The device vendor is a **Data Processor** only if it processes Caller data on the business's behalf (remote support, log access, a vendor-run cloud fallback). The cloud LLM provider is a Processor engaged by the business, or a sub-processor through the vendor. DPDP Act s.2(i), 2(k); s.8(1) makes the Fiduciary responsible "irrespective of any agreement to the contrary" [P]. | LEGAL (from 13 May 2027) |
| A2 | Processors may only be engaged "under a valid contract" (s.8(2)) [P]. That contract must include security safeguards (Rule 6(1)(f)) [P], erasure when the Fiduciary says so (s.8(7)(b)), stopping processing when consent is withdrawn (s.6(6)), and in practice prompt breach notice to the Fiduciary so it can meet Rule 7. **Ship a template Data Processing Agreement with every Deployment.** | LEGAL (contract), RECOMMENDED (template) |
| A3 | Design so the **vendor needs no routine access** to transcripts or recordings (support by screen-share or on-site; remote diagnostics carry no personal data). This keeps the vendor's Processor role and breach exposure small. | RECOMMENDED |
| A4 | No small Deployment is likely to be a **Significant Data Fiduciary**. That needs a Central Government notification based on volume, sensitivity and risk (s.10(1)) [P], and none targets small clinics or salons [E]. No SDF duties (DPO, annual DPIA and audit, Rule 13) apply by default. | LEGAL (no action) |

### B. Greeting, notice and consent (what the agent says)

| # | Item | Status |
|---|---|---|
| B1 | **Say that it is an AI, in the first sentence.** Example: "Hello, you've reached Sunrise Clinic. I'm the clinic's automated AI assistant." No Indian law found **directly** requires a business to disclose AI on its own inbound calls. The IT Rules 2026 duty to put a "prominently prefixed audio disclosure" on synthetic audio binds **intermediaries** (Rule 3(3)) [P]. But a human-sounding voice that never says it is an AI risks being seen as deception (TCCCPR counts a call made "to deceive the recipient" as UCC [P]; consumer-protection law, cheating). A disclosure up front costs one sentence. | RECOMMENDED (strongly). **[Lawyer]** whether Rule 3(3) can reach the vendor |
| B2 | **Never clone a real person's voice** (for example the doctor's or the owner's) and never claim to be a named human. Rule 3(3)(a)(i)(IV) targets synthetic audio that "falsely depicts … a natural person … voice" [P]. | RECOMMENDED (legal risk if ignored) |
| B3 | **Short oral privacy notice at call start**, before collecting personal data. It names: what is collected (name, phone number, preferred time, reason for visit or notes); why (to book or cancel and answer questions); that **a transcript is kept** (and **the call is recorded**, if recording is on); whether text may go to a cloud AI service; and how to find the full notice. Example: "This call is transcribed [and recorded] so we can manage your booking. You can ask for a person at any time. Full privacy details are at sunriseclinic.in/privacy, or ask us for them." | LEGAL where consent is the basis (s.5, Rule 3, from 13 May 2027); LEGAL now for health data under SPDI Rule 5(3) [P]; RECOMMENDED otherwise |
| B4 | A notice needs: an itemised description of the data, the specified purposes, a **communication link to the website or app**, and how to withdraw consent, exercise rights and **complain to the Data Protection Board** (Rule 3(a)–(c)) [P]. It must be understandable on its own. An oral greeting can't carry all that. **Two-layer notice:** a short oral layer plus a **full written notice on the business's website** (the vendor generates it per Deployment). It must be available in **English or any Eighth-Schedule language** on request (s.5(3), s.6(3)) [P]. **[Lawyer]** whether an oral layer pointing to a URL satisfies Rule 3, and what a business with no website should do. | LEGAL (from 13 May 2027) |
| B5 | **Lawful basis per data use** [E, Lawyer]: (i) name, number, time and notes the Caller gives in order to make a Booking fit **"legitimate use" s.7(a)**: data voluntarily provided for a specified purpose, needing no consent [P]. Illustration (II) of s.7 is a person messaging a broker with their details [P]. (ii) **Transcripts kept after the call, audio recordings, and sending text to a cloud LLM** go beyond what a Caller would assume. Base them on **consent** with notice. | LEGAL (choice of basis); **[Lawyer]** |
| B6 | **Consent must be "free, specific, informed, unconditional and unambiguous with a clear affirmative action"** (s.6(1)) [P]. Staying on the line after an announcement is probably **not** a clear affirmative action [E]. If recording or cloud fallback relies on consent, the agent asks "Is that okay?" and needs a spoken **yes**. If the Caller says no: no recording, no cloud fallback, transcript kept only as needed for the Booking, and the call goes on. | LEGAL (if consent is the basis) |
| B7 | **Keep proof of the notice and consent.** The Fiduciary bears the burden of proving notice and consent (s.6(10)) [P]. Store the greeting version ID, timestamp, the Caller's answer (transcript snippet) and the Deployment config at the time. | LEGAL (evidentiary), RECOMMENDED (how) |
| B8 | **Withdrawal must be as easy as giving consent** (s.6(4)) [P]. The Caller can say "don't record this" or "delete my data" at any point. The agent stops recording, flags the record, and raises an Alert so a Receptionist handles the erasure. | LEGAL (from 13 May 2027) |
| B9 | **Clinics, before May 2027:** under the SPDI Rules (in force until s.44(2) of the DPDP Act omits s.43A of the IT Act on 13 May 2027), health conditions and medical history are *sensitive personal data* (Rule 3) [P]. Collecting them needs "consent in writing through letter or Fax or email" (Rule 5(1)) [P], widened by MeitY's 2011 clarification to "any mode of electronic communication" [S]. An oral yes on a call may not meet that. **Default for clinics:** the agent **does not ask for symptoms or medical details**. It records only "reason for visit" if volunteered, at most one short phrase, and says "you don't need to share medical details now". | LEGAL (SPDI applies now); **[Lawyer]** whether a recorded oral yes counts as electronic written consent |

### C. Recording

| # | Item | Status |
|---|---|---|
| C1 | **No Indian statute requires a party to a call to announce that they are recording it.** The interception rules (Telecommunications Act 2023 s.20, earlier Telegraph Act s.5(2)) restrict the **State and third parties**, not participants [E]. Courts admit participant recordings: R.M. Malkani (1973) test; *Vibhor Garg v Neha* (SC, 14 Jul 2025, 2025 INSC 829) admitted spousal recordings made without consent [S]. Some High Courts have held covert recording to breach Article 21 privacy (e.g. the P&H HC decision reversed in Vibhor Garg) [S]. | Announcing is **not separately required by telecom or evidence law** |
| C2 | **But a recording is personal data**, so DPDP notice and consent duties apply from 13 May 2027, and SPDI Rule 5(3) knowledge duties apply now if health data is captured. In practice **announcing is required** whenever the business relies on consent [E]. The map's "audio recording optional and announced" is the right default. | LEGAL in effect (via DPDP or SPDI), not via a recording statute |
| C3 | **Transcription is processing too**, even with recording off. The greeting must mention the transcript. | LEGAL (same basis as C2) |
| C4 | During **Handover** (three-way conference, device muted on the line), **stop transcription and recording by default** once the Receptionist joins, unless the Deployment opts in and the announcement covered it. The Receptionist's own data is covered by the employment legitimate use (s.7(i)) [P]. The Caller's conversation with a human was not what the notice described [E]. | RECOMMENDED |

### D. Retention and erasure

| # | Item | Status |
|---|---|---|
| D1 | **Rule 8(3), from 13 May 2027:** the Fiduciary "shall retain … such personal data, associated traffic data and other logs of the processing for a **minimum period of one year** from the date of such processing", then erase them unless another law requires longer [P]. The Rule 8 illustrations say this applies even if the person deletes their account, and that the Processor must also keep data for a year [P]. **This conflicts with any short transcript-retention default.** | LEGAL (from 13 May 2027). **[Lawyer]**: does it cover full transcripts and recordings, or only processing logs? |
| D2 | **Proposed spec default:** (a) a **processing log** of time, Caller number, actions taken (Booking created or cancelled, Handover, Alert) and consent record, kept **1 year then auto-erased**; (b) **transcripts** kept 1 year by default (encrypted), configurable, never less than what the lawyer confirms Rule 8(3) needs; (c) **audio recordings** off by default and, when on, kept for the shortest configured period that the lawyer confirms is compatible with Rule 8(3); (d) Booking records follow the business's own needs (for example clinic record rules). Auto-erase at expiry. | RECOMMENDED (shape); LEGAL (1-year floor, subject to lawyer) |
| D3 | **Erase when the purpose is served or consent is withdrawn**, unless law requires retention (s.8(7)) [P]. Rule 8(3) is such a law for its 1-year floor [E]. The fixed "deemed no longer served" periods and the 48-hour pre-erasure warning (Rule 8(1)–(2), Third Schedule) apply **only** to large e-commerce, gaming and social-media platforms [P]. They do not apply here. | LEGAL |
| D4 | Rights handling: access, correction, erasure and nomination requests answered within **90 days**, via a grievance mechanism published on the website or app (Rule 14) [P]. The console needs a "find all data for phone number X → export / correct / erase" function, with a hold-until-1-year marker where Rule 8(3) applies. | LEGAL (from 13 May 2027) |
| D5 | Publish the **business contact information** of a person who can answer data questions, on the website or app, and give it in every reply to a rights request (Rule 9) [P]. | LEGAL (from 13 May 2027) |

### E. Security and breach

| # | Item | Status |
|---|---|---|
| E1 | Minimum safeguards (Rule 6(1)) [P]: **encryption** (or masking or tokenisation), **access control**, **access logs with monitoring**, **backups**, logs kept **1 year**, security terms in the Processor contract, and organisational measures. Spec: full-disk encryption plus encrypted data store, console login with per-user accounts, an audit log of who viewed or exported what. | LEGAL (from 13 May 2027); SPDI Rule 8 now (documented security programme; ISO 27001 is the named example) [P] |
| E2 | **Breach (for example a stolen box):** the Fiduciary tells each affected Caller "without delay" (Rule 7(1)), and tells the Board without delay plus a detailed report **within 72 hours** (Rule 7(2)) [P]. Spec: tamper and theft detection, remote disable, and a breach runbook plus a Caller contact list export for the business. | LEGAL (from 13 May 2027) |
| E3 | Penalties are per breach: up to ₹250 crore for failing to keep reasonable security safeguards, up to ₹200 crore for failing to notify a breach and for child-data breaches, up to ₹50 crore for anything else (DPDP Schedule) [P]. | context |

### F. Children

| # | Item | Status |
|---|---|---|
| F1 | A child is anyone **under 18** (s.2(f)). Processing a child's data needs **verifiable parental consent** first (s.9(1), Rule 10) [P]. | LEGAL (from 13 May 2027) |
| F2 | **Clinics are exempt** for data processed "to the extent necessary for the protection of her health" (Fourth Schedule Part A, item 1: clinical establishment or healthcare professional) [P]. **Salons and service desks are not.** | LEGAL |
| F3 | Spec: the agent does not ask a Caller's age. If a Caller **says or clearly appears** to be under 18 at a non-clinic Deployment, the agent takes no personal data beyond a callback number, asks a parent or guardian to call, and raises an Alert. If a parent books for a child, the parent is the Caller and gives the consent. | RECOMMENDED; **[Lawyer]** |

### G. Data location and the cloud LLM fallback

| # | Item | Status |
|---|---|---|
| G1 | **No general localisation duty.** The DPDP Act uses a negative list: transfer is allowed except to countries the Government notifies (s.16(1)) [P]. **No country is notified** as of late 2026 [S]. Rule 15 adds any conditions the Government sets for data made available to foreign States [P]; none were found [S]. Sector laws that are stricter still apply (s.16(2)) [P]. | LEGAL (no barrier today) |
| G2 | **Before May 2027 (SPDI, health data):** transfer, including abroad, only to an entity with the same level of protection, and only if needed for the contract with the person **or the person consented** (SPDI Rule 7) [P]. | LEGAL now |
| G3 | **Spec conditions for cloud fallback:** off by default; **off and locked for clinics** unless the lawyer clears it; when on, (a) mentioned in the greeting and in the written notice; (b) only after the Caller has said yes (B6); (c) **redact** name, phone number and health terms before sending, so the cloud model sees the question and Knowledge Pack snippets, not identities; (d) send text only, never audio; (e) provider contract: no training on the data, zero or short retention, deletion on request; Indian region preferred; (f) every fallback call recorded in the processing log. | RECOMMENDED (all), LEGAL for (a)/(b) where consent is the basis |
| G4 | Watch: MeitY can notify the s.16 negative list or Rule 13(4) restrictions (SDFs only) at any time. | watch item |

### H. Telecom: SIM, outbound calls and callbacks

| # | Item | Status |
|---|---|---|
| H1 | **No DoT or TRAI rule found that forbids an ordinary (non-M2M) voice SIM in a modem from answering calls automatically.** Inbound calls are not "commercial communication" under TCCCPR [E]. No primary text was found prohibiting a single SIM in an answering device; the M2M SIM rules govern M2M-category connections, not voice SIMs [E]. | No restriction found; **[Lawyer]**: confirm with the chosen operator's terms of use |
| H2 | **KYC:** if the SIM is a **business connection** (in the company's name), DoT's 31 Aug 2023 instructions require **end-user KYC** and physical verification of the business (DoT letter 23 Jun 2025, restating) [P]. SIM swaps need e-KYC or D-KYC [P]. Install guide: the SIM must be the business's own, KYC'd in its name or the proprietor's; **no vendor-supplied pooled SIMs**. | LEGAL |
| H3 | **Agent-initiated outbound calls are "A2P calls".** TRAI's TCCCPR Third Amendment (18 Sep 2026) defines A2P calls as "voice calls initiated by an application, software system or automated platform without direct human dialing, including using autodialing, robo-calls and pre-recorded/artificial voice technologies". Every entity making them must **pre-declare** this to its operator with the CLIs used. A2P calls without that declaration "will be treated as UCC" [P, press release]. The Second Amendment (2025) already required senders to tell the operator in advance about auto-dialer or robo-call use (reg. 4) [P]. | LEGAL |
| H4 | **Callbacks to Callers:** a call from the business to its customer about their Booking is a **"Service Voice Call"**. Under TCCCPR that is a form of commercial communication that is not UCC (reg. 2(bh), 2(bw)) [P]. But reg. 3 (2025) says commercial communication must use **registered headers or special number series**. An unregistered sender's commercial communication "shall be treated as UCC" and can lead to suspension or disconnection of **all** its telecom resources [P]. An AI calling Callers back from the business's ordinary 10-digit number is the riskiest pattern: it could get the business's main number barred. Enforcement is triggered by complaints plus operator AI/ML flags: 3 complaints in 10 days plus an AI flag (Third Amendment) [P]. | LEGAL risk. **Spec: no agent-voiced outbound callbacks to Callers in v1.** Callbacks are made by a human Receptionist (Alert → human calls). **[Lawyer]** |
| H5 | **Handover dial-out to the Receptionist** is software-initiated, so it arguably falls within the A2P definition. It is not commercial communication (a call to the business's own staff) [E]. **Pre-declare A2P use to the operator anyway**, naming the SIM and the purpose "call transfer to own staff". It is cheap and removes doubt. | RECOMMENDED; **[Lawyer]** |
| H6 | Conference and hold use the carrier's own supplementary services on the subscriber's line. No rule against using them was found. USSD call-forwarding activation was suspended by DoT from 15 Apr 2024 (see ticket 03) [S]. | no restriction found |
| H7 | **No SMS from the device.** Sending notices or Booking confirmations by SMS from the SIM would be commercial communication needing DLT registration of headers and templates [P, reg. 3]. If SMS is wanted, send it through a DLT-registered SMS provider via an Integration. | LEGAL |
| H8 | Watch: DoT's Telecom Cyber Security Amendment Rules 2025 (G.S.R. 771(E), 22 Oct 2025) create "Telecommunication Identifier User Entities" (businesses that use phone numbers to identify customers) and a Mobile Number Validation platform. DoT reportedly said this is mandatory only for licensees [S]. Hardware: the modem's IMEI and import / MTCTE certification are a hardware-compliance question for ticket 10 [E]. | watch item; **[Lawyer]** |

### I. Health-specific (clinic Deployments)

| # | Item | Status |
|---|---|---|
| I1 | The **agent must not counsel, triage or advise** on symptoms or medicines. The Telemedicine Practice Guidelines 2020 (Board of Governors in supersession of MCI, 25 Mar 2020) state that AI/ML platforms "are not allowed to counsel the patients or prescribe any medicines" [S, official PDF unreachable]. Answers are limited to logistics from the Knowledge Pack: timings, doctors available, fees, location, preparation instructions the clinic wrote. | LEGAL risk (professional-conduct rules bind the doctor and clinic); RECOMMENDED for the agent |
| I2 | **Emergency** wording ("chest pain", "can't breathe", "unconscious"): the agent says to call **112** or go to the nearest emergency department, and starts a Handover. Processing for a medical emergency is a legitimate use (s.7(f)) [P]. | RECOMMENDED |
| I3 | **Data minimisation** as in B9. The DPDP Act has **no separate "sensitive" category**, but SPDI applies until 13 May 2027. Health data also raises breach harm and the clinic's professional confidentiality duties [E]. | LEGAL (SPDI now) + RECOMMENDED |
| I4 | **ABDM / ABHA:** applies only if a clinic Integration links to ABDM (for example its HMIS). Out of scope for v1. If added, the ABDM Health Data Management Policy and consent-artefact flow apply to that Integration. Not researched in depth. | **[Lawyer]** if ever integrated |

---

## When obligations bite (timeline)

| Date | What starts | Source |
|---|---|---|
| 11 Aug 2023 | DPDP Act enacted | Act gazette [P] |
| 13 Nov 2025 | DPDP Rules notified (G.S.R. 846(E)); Rules 1, 2, 17–21 (Board set-up) in force. Act commencement notice G.S.R. 843(E) | Rules r.1(2) [P]; Taxmann on G.S.R. 843(E) [S] |
| 20 Feb 2026 | IT Rules amendment on synthetically generated information (G.S.R. 120(E), dated 10 Feb 2026) in force | MeitY consolidated IT Rules [P]; dates [S] |
| 18 Sep 2026 | TCCCPR Third Amendment 2026 (A2P calls, AI/ML UCC detection) introduced; exact in-force dates of each clause not checked | TRAI PR 119/2026 [P] |
| 13 Nov 2026 | Rule 4 (Consent Managers); Act s.6(9), s.27(1)(d) | Rules r.1(3) [P]; [S] |
| **13 May 2027** | **Everything that matters here:** Act ss.3–17 (notice, consent, legitimate uses, Fiduciary duties, children, rights, transfers) and ss.28–44; Rules 3, 5–16, 22, 23 (notice, security, breach, retention incl. Rule 8(3), children, rights, transfer). s.44(2) omits IT Act s.43A, which **ends the SPDI Rules regime** | Rules r.1(4) [P]; Act [P]; [S] for section groups |
| proposed | MeitY consulted (Jan–Feb 2026) on cutting 18 → 12 months and Rule 8(3) to 3 months. **No amending notification found as of late 2026** [S] | ssrana / Mondaq / dcomply [S] |

Until 13 May 2027 the **SPDI Rules 2011** (under IT Act s.43A) apply to any "body corporate", which includes sole proprietorships and firms in commercial or professional activity. They matter mainly for **health data** (clinics): privacy policy on the website (Rule 4), written or electronic consent for sensitive data (Rule 5), transfer conditions (Rule 7), and a documented security programme (Rule 8) [P].

---

## 1. DPDP Act 2023 and DPDP Rules 2025

**Scope.** The Act covers digital personal data, including data collected in non-digital form and digitised later (s.3(a)) [P]. Voice converted to a transcript is digitised personal data [E]. It does not apply to data processed for personal or domestic purposes (s.3(c)(i)) [P]. A business is not domestic.

**Roles.** *Data Fiduciary* means whoever "alone or in conjunction with other persons determines the purpose and means of processing" [P]. That is the business: it chooses to deploy the agent, what is collected, and retention. The vendor's role turns on whether it processes data **on behalf of** the business; a Processor works only under contract (s.8(2)) [P]. If the vendor also uses Caller data for its own purposes (for example to improve its models), it becomes a Fiduciary for that use and needs its own basis [E]. **The spec should forbid vendor reuse of Caller data**, or make it opt-in with separate notice.

**Grounds.** Processing needs consent (s.6) or a legitimate use (s.7) [P]. The relevant legitimate uses:
- s.7(a): data voluntarily provided for a specified purpose, where the person has not said they object. This is the natural fit for a Caller giving name and number to book. Illustration (I) (pharmacy receipt SMS) and (II) (broker) are close analogies [P].
- s.7(f): medical emergency [P].
- s.7(i): employment, which covers Receptionists' data [P].

Notice under s.5 is tied to a **request for consent**. Legitimate-use processing has no notice duty in the Act's text [P/E]. Recording, long-lived transcripts and cloud transfer are safer on consent, because "specified purpose" for s.7(a) is what the Caller had in mind (a Booking), not quality review or third-party AI processing [E].

**Notice content (Rule 3)** [P]: must be presented and understandable on its own; an itemised list of the personal data; the specified purposes and the goods or services; a communication link to the website or app; how to withdraw consent, exercise rights and complain to the Board. Option to read it in English or any Eighth-Schedule language (s.5(3)) [P]. Nothing in the Act or Rules says notice must be written. Rule 3 calls for a "communication link", which presumes a website or app exists [E]. **An oral first layer plus a written second layer is the practical design; lawyer to confirm.**

**Consent (s.6)** [P]: free, specific, informed, unconditional, unambiguous, with clear affirmative action. Limited to necessary data; withdrawable as easily as given; Fiduciary must prove notice and consent (s.6(10)).

**Retention.** Erase on withdrawal or once the purpose is served (s.8(7)) [P]. The Rules then add a **floor**: Rule 8(3) requires retaining personal data, traffic data and processing logs for at least **one year** from processing, "for the purposes as specified in the Seventh Schedule". Those purposes are State access for sovereignty and security, legal functions, and SDF assessment [P]. This was the provision MeitY proposed to bring forward to 3 months [S].

**Security (Rule 6)** and **breach (Rule 7)**: see checklist E [P].

**Children (s.9, Rule 10, Fourth Schedule)**: see checklist F [P]. Rule 10's verification methods (identity and age details already held, or a DigiLocker-type token) are designed for online accounts and do not fit a phone call [E]. Hence the "ask a parent to call" design.

**Significant Data Fiduciary (s.10, Rule 13)**: only by Government notification, on volume and sensitivity of data, risk, sovereignty and similar factors [P]. Not expected for single-site SMEs [E].

**Cross-border (s.16, Rule 15)**: see checklist G [P].

**Penalties**: Act Schedule [P], imposed by the Data Protection Board after inquiry.

## 2. Call recording

- **Statute:** no Indian statute found that requires a **participant** to announce or get consent to record a call. Interception and monitoring powers (Telecommunications Act 2023 s.20) are about government interception. Licensees' duties are about lawful interception, not subscribers recording their own calls [E].
- **Case law:**
  - *R.M. Malkani v State of Maharashtra* (SC 1973) admitted a tape-recorded phone conversation and set the relevance / identification / accuracy test [S].
  - *Vibhor Garg v Neha* (SC, 14 Jul 2025, 2025 INSC 829) held that a spouse's secretly recorded calls are admissible in matrimonial proceedings. It reversed a Punjab & Haryana HC ruling that covert recording breached Article 21 [S]. Commentators read it as limited to family disputes.
  - Constitutional privacy (*K.S. Puttaswamy*, 2017) binds the State. Horizontal application to private parties is unsettled [E].
- **Net:** announcing recording is **not required by recording or telecom law**. It **is effectively required by data-protection law** where the recording is kept on consent (DPDP from May 2027) or contains health data (SPDI Rule 5(3) knowledge requirement now). It is universal best practice in Indian call centres [E]. **Keep "recording optional and announced".**

## 3. AI disclosure

- **IT Rules 2021 as amended by G.S.R. 120(E) (10 Feb 2026, in force 20 Feb 2026)** [P for text]:
  - Rule 2(1)(wa) defines *synthetically generated information* as audio "artificially or algorithmically created … in a manner that such information appears to be real … and depicts or portrays any individual … indistinguishable from a natural person". A human-like TTS voice arguably fits [E].
  - Rule 3(3) requires an **intermediary** that offers a resource for creating such content to label it, for audio "through a prominently prefixed audio disclosure", and to embed provenance metadata where technically feasible.
  - The duty is on **intermediaries**. A business using its own on-premise agent to answer its own calls is not acting as an intermediary [E]. The vendor sells a device the business runs; whether that makes the vendor an intermediary is doubtful but untested [Lawyer].
- **MeitY advisory of 15 Mar 2024** (AI models on intermediary platforms; label fallible output, "consent popup") [S]: aimed at platforms, advisory in nature.
- **India AI Governance Guidelines (MeitY, 5 Nov 2025)** [S]: principle-based ("Do No Harm"), enforced through existing laws. No specific disclosure mandate found.
- **TRAI:** the Third Amendment regulates **outbound** calls using "artificial voice technologies" (A2P). It does not require disclosure on inbound calls [P].
- **Net:** no binding rule requires an SME's inbound agent to say it is an AI. **Recommend disclosure in the greeting anyway.** It matches the Rule 3(3) "prefixed audio disclosure" pattern, removes deception risk, and Callers in India are used to IVRs [E].

## 4. Telecom (DoT / TRAI)

See checklist H. Key primary texts:
- **TCCCPR 2018 as amended 12 Feb 2025** [P]:
  - reg. 2(bh) defines a Service Voice Call as one to "its Customer … to provide information pertaining to any product or service …".
  - reg. 2(bt) defines a Transactional call as one made within 30 minutes of a customer-initiated transaction.
  - reg. 2(bw) defines UCC; it excludes service and transactional calls, but the proviso says commercial communication by an **unregistered** sender is UCC.
  - reg. 3 says commercial communication must use registered headers or special series.
  - reg. 4 says senders must tell the operator in advance about auto-dialer or robo-calls.
- **TCCCPR Third Amendment 2026** (TRAI PR 119/2026, 18 Sep 2026) [P, press release; regulation text not read]:
  - A2P definition and pre-declaration duty.
  - Termination charge up to ₹0.05/min for A2P calls.
  - AI/ML-flag-based action (5+ CLIs of a sender flagged in 10 days, or 3 complaints plus a flag).
  - Inquiry-based commercial communication allowed for 7 days, only if the inquiry is **in writing or digital** and kept verifiable. A phone inquiry alone does not qualify [P].
- **DoT KYC**: business connections need end-user KYC (31 Aug 2023 instructions; restated 23 Jun 2025) [P for restatement].
- I found nothing restricting automated answering, holding, conferencing, or using a consumer or business voice SIM in a modem [E]. Operators' own terms of use (fair-use, "no commercial use" on some consumer plans) were not reviewed. **[Lawyer / ops]**: read the chosen operator's terms.

## 5. Health data (clinic Deployments)

See checklist I and B9. Summary:
- Before 13 May 2027, the SPDI Rules treat health data as sensitive. Electronic written consent is needed before collecting it; a privacy policy must be on the website; transfers need equivalent protection plus contract necessity or consent.
- After May 2027 the DPDP Act has no special category, but clinics get the child-data exemption for health services.
- The Telemedicine Practice Guidelines bar AI counselling or prescribing [S].
- Design response: logistics only, no symptom collection, no cloud fallback by default, emergencies to 112 plus Handover.

---

## Open questions for a lawyer

1. **Rule 8(3):** does the one-year minimum cover full transcripts and recordings, or only processing logs? Can a Caller's erasure request override it? This decides the retention defaults.
2. **Oral notice:** does an oral greeting plus a URL meet Rule 3 for phone Callers? What should a business with no website publish, and where?
3. **Lawful basis:** is s.7(a) legitimate use enough for Booking data and short-lived transcripts, with consent only for recording and cloud fallback?
4. **SPDI before May 2027:** does a recorded spoken "yes" count as consent by "any mode of electronic communication" for clinics?
5. **TCCCPR:** do Handover dial-outs need A2P pre-declaration? Is any agent-voiced callback to a Caller from a 10-digit business number lawful without sender registration?
6. **IT Rules 3(3):** could the vendor be treated as an intermediary for the synthetic voice? Is the greeting disclosure enough?
7. **Children** at non-clinic Deployments: is "ask a parent to call, minimal data" sufficient?
8. Operator terms for using a consumer or business SIM in an answering device. TIUE status. Device IMEI / MTCTE certification for the modem.

## Sources

Primary (read):
- DPDP Rules 2025, Gazette G.S.R. 846(E), 13 Nov 2025 (MeitY): https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf
- Digital Personal Data Protection Act 2023, Gazette 11 Aug 2023 (MeitY copy): https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf
- PIB backgrounder "DPDP Rules, 2025 Notified", 17 Nov 2025: https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf
- IT (Intermediary Guidelines and Digital Media Ethics Code) Rules 2021, consolidated as on 10 Feb 2026 (incl. G.S.R. 120(E)): https://www.meity.gov.in/static/uploads/2026/02/550681ab908f8afb135b0ad42816a1c9.pdf
- IT (Reasonable Security Practices … SPDI) Rules 2011, G.S.R. 313(E) (PRS copy): https://prsindia.org/files/bills_acts/bills_parliament/2011/IT_Rules_2011.pdf
- TRAI TCCCPR (Second Amendment) Regulations 2025, 12 Feb 2025: https://trai.gov.in/sites/default/files/2025-02/Regulation_12022025.pdf
- TRAI Press Release 119/2026, TCCCPR (Third Amendment) Regulations 2026, 18 Sep 2026: https://www.trai.gov.in/sites/default/files/2026-09/PR_No119of2026.pdf
- TRAI Press Release 11/2025 (Second Amendment): https://cms.trai.gov.in/sites/default/files/2025-02/PR_No.11of2025.pdf
- DoT letter 800-09/2023-AS.II-Part(1), 23 Jun 2025 (business connections end-user KYC, SIM swap): https://www.dot.gov.in/static/uploads/2025/07/d54a4388cb352b040e298386fa3a3f21.pdf
- MeitY Press Note on SPDI Rules clarification, 24 Aug 2011: https://xn--m1bdba5a7gresc7dsa.xn--11b7cb3a6a.xn--h2brj9c/writereaddata/files/PressNote_25811.pdf (content via [S] summaries below)

Secondary (not verified against primary text):
- DPDP Act commencement notification G.S.R. 843(E), section groups: https://www.taxmann.com/post/blog/govt-notifies-commencement-dates-for-dpdp-act/
- MeitY proposal to shorten DPDP timelines (Jan–Feb 2026): https://ssrana.in/articles/meity-plans-to-cut-short-dpdp-compliance-timeline-and-notify-cross-border-restrictions-for-sdfs/ ; https://www.storyboard18.com/amp/digital/meity-seeks-industry-views-on-fast-tracking-dpdp-act-rollout-proposes-12-month-compliance-timeline-88332.htm
- Status of timelines (no amendment as of Oct 2026): https://dpdpa.dcomply.in/rules/ ; https://www.mirvolegal.com/insights/dpdp-rules-2025-compliance-timeline/
- No s.16 negative list notified: https://www.taxmann.com/post/blog/data-localisation-cross-border-transfer-dpdp ; https://ksandk.com/data-protection-and-data-privacy/cross-border-data-transfers-dpdp-act-india/
- IT Amendment Rules 2026 scope (intermediaries, audio prefix): https://chambers.com/articles/who-must-label-ai-content-in-india-it-rules-2026 ; https://www.scconline.com/blog/post/2026/02/12/it-rules-2026-ai-and-intermediary-compliance/
- MeitY AI advisory 15 Mar 2024: https://www.jsalaw.com/newsletters-and-updates/revised-meity-advisory-on-deployment-of-ai-models/
- India AI Governance Guidelines, 5 Nov 2025: https://pib.gov.in/PressReleasePage.aspx?PRID=2186639 ; https://www.khaitanco.com/sites/default/files/2025-11/ERGO%20-%20India%20AI%20Governance%20Guidelines%20-%2011%20November%202025.pdf
- *Vibhor Garg v Neha*, 2025 INSC 829: https://www.livelaw.in/top-stories/secretly-recorded-telephonic-conversation-of-spouse-admissible-in-matrimonial-cases-supreme-court-297390 ; judgment PDF: https://www.verdictum.in/pdf_upload/vibhor-garg-v-nehawatermark-1728868.pdf ; https://www.scobserver.in/supreme-court-observer-law-reports-scolr/evidentiary-value-of-secretly-recorded-phone-calls-between-spouses-in-marital-disputes-vibhor-garg-v-neha/
- SPDI 2011 clarification (outsourcers; electronic consent): https://www.hunton.com/privacy-and-cybersecurity-law-blog/outsourcers-exempt-from-indias-privacy-regulations ; https://www.nishithdesai.com/research-and-articles/hotline/technology-law-analysis/clarification-to-the-indian-data-protection-laws-5023
- DoT business-connection KYC (2023/2024): https://www.azbpartners.com/bank/additional-kyc-instructions-regarding-business-connections ; https://khaitanco.com/thought-leaderships/DOTs-subscriber-verification-process-gets-an-upgrade
- Telecom Cyber Security Amendment Rules 2025 (TIUE, MNV): https://www.scconline.com/blog/post/2025/10/25/telecommunications-telecom-cyber-security-amendment-rules-2025-legal-news/ ; https://www.tribuneindia.com/news/business/new-telecom-cybersecurity-rules-in-force-dot-clarifies-enforcement-status
- Telemedicine Practice Guidelines 2020 (AI may not counsel or prescribe; official PDF at https://www.mohfw.gov.in/pdf/Telemedicine.pdf was unreachable): https://echai.ventures/startingup/sector-health/what-do-india-s-telemedicine-practice-guidelines-allow-a-health-startup-to-do ; https://www.ibanet.org/article/15234243-B534-45F6-B303-4919CFE9A2DC
