---
title: "Modem voice: which cellular modem carries call audio to Linux on Indian VoLTE, and can it transfer or conference?"
ticket: wayfinder/edge-voice-receptionist/tickets/03-modem-voice.md
date: 2026-12-09
status: findings
---

# Modem voice on Indian VoLTE networks

The question: which cellular module can answer a call to an Indian SIM over VoLTE, pass the Caller's audio to Linux software and play synthesised audio back, and move the live call to a Receptionist (transfer or three-way conference)? And which carrier features does a Handover depend on?

**How claims are labelled.**
- **[M]**: measured or observed first-hand by the cited source (including user reports of what happened on their hardware).
- **[V]**: vendor or carrier claim (datasheet, AT manual, app note, carrier FAQ, staff forum reply).
- **[E]**: my estimate or inference, with the reasoning shown.

A caution on the evidence: almost all real-world evidence about module voice is in the **Quectel community forum**, and it is mostly user reports. Official documents are vendor claims that the forums often contradict for specific firmware builds. Nothing found is an end-to-end, published test of a module answering a Jio, Airtel or Vi VoLTE call in India with host audio. That is what ticket 12 must establish.

## Recommendation

1. **Buy two modules for the prototype; both are cheap (about ₹5,000–8,000 each [V, retailer listings]).**
   - **Primary: Quectel EC25-E** (Mini PCIe `EC25EFA-MINIPCIE` on a USB carrier with a SIM slot, or an EC25-E USB dongle). Reasons:
     - Its LTE bands cover all of India's LTE bands (B1/B3/B5/B8/B40/B41), plus GSM B3/B8 for 2G fallback on Airtel and Vi [V].
     - Its firmware ships a `Reliance_India_VoLTE` MBN profile [M, forum users listing MBNs].
     - Quectel's AT manual documents **VoLTE conference**: `AT+CHLD=3` merges calls into an IMS conference (`+CLCC ... "sip:mmtel"`), and `AT+QCHLDIPMPTY` drops one party. It also documents `AT+CHLD=4` (ECT) and `AT+QTONEDET` DTMF detection [V].
     - It has the largest Linux and Asterisk community (`chan_quectel`, PinePhone EG25-G lineage).
     - **Audio path:** USB, with no codec hardware. Try both of Quectel's options: **UAC** (`AT+QPCMV=1,2`, shows up as an ALSA sound card) and **voice-over-USB serial** (`AT+QPCMV=1,0`, raw PCM on a tty). Both are **8 kHz, 16-bit mono** [V/M].
     - The **EG25-G** is an equivalent alternative: a global band superset with the same AT set.
   - **Fallback: SIMCom SIM7600G-H** (Waveshare 4G dongle, USB only, ₹4,500–6,500 in India [V]).
     - **Audio path:** raw PCM on a USB serial "audio" port after `AT+CPCMREG=1`.
     - SIMCom's app note says `AT+CPCMFRM=1` switches that port to **16 kHz** on SIM7500/SIM7600 [V]. This is the only documented 16 kHz host audio path found on a USB-only module. It matters because ticket 02 found 8 kHz to be the main STT accuracy risk.
     - Weaker side: no India-specific VoLTE evidence, and reports of `CPCMREG=1` returning OK with no audio flowing [M, one user].
     - India-band variant: **SIM7600EI** (B1/B3/B5/B8/B40/B41) is sold locally, but VoLTE-on-Jio claims for it come only from resellers.
2. **Handover mechanism most likely to work in India: "conference and stay on, muted".**
   1. The agent says it is connecting the Caller, puts the Caller on hold (`AT+CHLD=2`) and dials the Receptionist (`ATD<num>;`).
   2. When the Receptionist answers, the agent gives a one-line whisper ("Caller X about Y"), then merges the two calls (`AT+CHLD=3`).
   3. The agent sends silence and **stays in the call until one of the other two hangs up**.
   - Why it has to stay: Jio's own FAQ says "to terminate the conference completely, the person initiating the conference has to disconnect the call" [V]. The device is the initiator, so if it hangs up, the conference may end.
   - Jio's multi-party conference allows 5+1 parties and is "pre-activated for all Jio customers" [V]. Vi sells conference calling as a value-added service [V]. No primary source was found for Airtel India.
   - **ECT (`AT+CHLD=4`), which would free the line, is in the AT manual [V], but no evidence was found that any Indian operator provides it**, on VoLTE or otherwise. Treat it as a "try it" in ticket 12, not a plan.
   - **Callback** (take a message, raise a high-priority Alert, the Receptionist calls back) stays the guaranteed fallback.
   - **Call forwarding** is not a live-call Handover. Conditional forwarding (no-reply or unreachable to the Receptionist) is useful as a **device-down safety net**. However, DoT suspended USSD-based forwarding activation (`*401#`) from 15 Apr 2024 "till further notice" [V]. Set it up from a handset's settings menu or through the operator, and test whether `AT+CCFC` works over IMS.
3. **Use an ordinary voice SIM (prepaid, or postpaid/business voice), not an M2M/IoT SIM.** M2M SIMs in India need M2MSP registration and often whitelisted destination numbers even to call or SMS [V, secondary write-up of DoT M2M rules]. **Jio is the riskiest carrier**:
   - It is LTE/VoLTE-only, so there is no 2G fallback.
   - Several forum users report Jio SIMs that work in phones but not in modules [M].
   - One user reports Jio VoLTE only started working after correspondence with Jio [M].
   - **Airtel is the safest first SIM to test**: it has a VoLTE network plus a retained 2G layer for CS voice if IMS fails [V/E].
4. **Latency:** the host audio path itself should add only about 20–60 ms each way (USB frames of 1–40 ms plus ALSA/tty buffering) [E]. The bigger cost is the cellular voice path: published analysis puts VoLTE mouth-to-ear delay at 150–400 ms one way [M, commercial-network trace analysis]. **The Caller will perceive the device's < 1 s budget plus two network one-way legs (roughly +0.3–0.6 s) [E].** Feed this into ticket 09/13 budgets.
5. **Software path:** for the prototype, write a **thin Python AT/audio adapter** behind the telephony-adapter interface: pyserial for AT and URCs, and ALSA or a raw tty for PCM. Tell ModemManager to ignore the modem's ports with a udev rule [E].
   - ModemManager has a usable Voice API (Accept, Deflect, JoinMultiparty, Transfer, SendDtmf, AudioPort/AudioFormat) [V]. But it does not carry audio, and its Quectel UAC and VoLTE-conference handling is unproven.
   - `asterisk-chan-quectel` is the most mature open-source bridge (EC2x/EG9x/SIM7600, UAC or tty audio) [V]. It is a good **reference implementation**, and a candidate later if SIP is added.
   - No open-source project was found that bridges a cellular module into an AI voice pipeline with reported latency.

## 1. Indian networks (late 2026)

| Operator | Voice tech on LTE | 2G/3G status | LTE bands that matter | Notes |
|---|---|---|---|---|
| **Jio** | VoLTE only; VoNR rolled out on 5G SA (irrelevant to LTE modules) [V, RCR Wireless] | No 2G/3G at all; LTE-only device without IMS cannot make or receive calls [V/M] | **B3** (1800), **B5** (850), **B40** (2300 TDD) [V, frequencycheck / Jio spectrum reporting] | 850 MHz B5 is Jio's coverage layer; modules without B5 (e.g. EC25-EUX) lose it [E] |
| **Airtel** | VoLTE | 3G shut circle by circle in 2019–20; **2G kept** for feature phones [V, Airtel press releases] | **B1** (2100), **B3**, **B8** (900), **B40** [V, secondary band guides] | 2G GSM B3/B8 gives a CS voice fallback if IMS fails [E] |
| **Vi** | VoLTE | 3G refarmed to 4G; **2G continues** in some regions [V, telecom press] | **B1, B3, B8, B40, B41** [V, frequencycheck] | Financial distress (warned of shutdown risk post-FY26 without AGR relief) [V, press]: not a carrier to build the first Deployment on [E] |

**Is VoLTE on a module with an Indian SIM practical? Probably yes on the right firmware, but it is the top risk.**
- **IMS needs three things:** a VoLTE-capable firmware, the right carrier MBN profile (`AT+QMBNCFG`), and `AT+QCFG="ims",1` [V, Pine64 docs, Quectel forum].
  - One EC25-E user fixed Jio calls and SMS by selecting a different MBN and enabling IMS [M].
  - Another EC25-E user failed to register because the Jio MBN was forced while on a Vodafone cell. MBN auto-select fixed it [M].
- **Some cheap Cat-1 modules have no IMS stack at all.** Quectel staff confirmed the EG800AK (CN firmware) has no VoLTE. On Airtel India, callers to it hear "busy" [V/M, Oct 2026]. For India Cat-1, staff pointed to a VoLTE build of the **EG915U** [V].
- **Jio-specific failures reported:**
  - EG25-G with "NO CARRIER" (2020) [M].
  - EC200U-CN Jio SIMs that work in phones but not in the module, fixed for one user by a complaint to Jio [M].
  - EC25-E "ghost" outgoing calls on Jio with IMS active [M].
- **Device whitelisting:** no Jio or Airtel document on IMEI/TAC whitelisting for VoLTE on modules was found. One user reports Jio VoLTE on an unusual handset began working only after corresponding with Jio [M]. Treat whitelisting as possible but unconfirmed [E].

## 2. Candidate modules

| Module | India LTE bands (needs B1/3/5/8/40/41) | VoLTE | Host audio path | Sample rate to host | Linux | Form factor / India price |
|---|---|---|---|---|---|---|
| **Quectel EC25-E** | B1/3/5/7/8/20/38/40/41 + GSM B3/8 [V] ✔ all | Yes, MBN-dependent; `Reliance_India_VoLTE` MBN present in some builds [M] | UAC (`AT+QCFG="usbcfg"` + `AT+QPCMV=1,2`); voice-over-USB tty (`QPCMV=1,0`); PCM/I2S pins (needs codec) [V/M] | **8 kHz** 16-bit mono over USB [M, multiple users quoting the app note]. 16 kHz only on PCM pins with an ALC5616 codec [V, AT manual] | `option` + `qmi_wwan` drivers in mainline; ALSA `snd-usb-audio` for UAC | Mini PCIe; Digikey India ≈ ₹6,700 qty 1 for EC25EFA-MINIPCIE [V]. Also sold by Evelta and Hubtronics. Needs a USB-mPCIe carrier with SIM slot [E] |
| **Quectel EC25-EUX / EC25-EU** | B1/3/7/8/20/28/38/40/41, **no B5** [V] | Yes | Same as EC25-E | 8 kHz; users asking for 16 kHz UAC got no answer (Oct 2026) [M] | Same | Avoid for India because B5 is missing [E] |
| **Quectel EG25-G** | Global incl. B1/3/5/8/40/41 [V] | Yes; ROW_Generic_3GPP generic profile + `ims,1` [V, Pine64] | UAC / tty / PCM (PinePhone uses PCM to a codec) | UAC 8 kHz only. Staff (Apr 2025): "limited by the firmware and we cannot change it" [V] | Same; large PinePhone community, `eg25-manager` | Mini PCIe / LGA; similar price to EC25 [E] |
| **Quectel EC200A-CN** (Cat 4) | Region "China, India" [V] | "Digital Voice and VoLTE" [V] | Analog + PCM; UAC not confirmed | Not found | Option driver | LCC; cheap Cat-4, needs a carrier board [E] |
| **Quectel EG915U-CN** (Cat 1 bis) | B1/3/5/8/34/38/39/40/41 + GSM B3/8 [V] | **Optional** (ordering code), recommended by staff for India VoLTE [V] | Analog, PCM; UAC not mentioned [V] | Not found | Option driver | LCC only; dev boards needed [E] |
| **Quectel EC200U-CN** (Cat 1) | B1/3/5/8/34/38/39/40/41 [M, forum] | Unclear; several Jio failures reported [M] | Analog/PCM | Not found | Option driver | Very cheap; **not recommended** for voice [E] |
| **SIMCom SIM7600G-H** | Global incl. B1/3/5/8/40/41 [V, global variant] | Yes; `AT+VOLTESETTING=1` [V, Waveshare] | **USB serial audio port** after `AT+CPCMREG=1` (e.g. `/dev/ttyUSB4` on Waveshare) [V] | 8 kHz default; **16 kHz with `AT+CPCMFRM=1`** (SIM7500/7600 only, not persistent) [V, SIMCom app note V1.03] | Option driver; Waveshare Python example | **USB dongle** ₹4,560–6,500 (Evelta, Hubtronics, Robocraze) [V] |
| **SIMCom SIM7600EI** | B1/3/5/8/40/41 + GSM B3/8 [V, reseller] | Resellers claim Jio VoLTE [V, unverified] | Same as SIM7600 (USB audio) [V, reseller] | Same as SIM7600 [E] | Same | Boards ₹4,800–6,500; bare module ≈ ₹2,000 on IndiaMART [V] |
| **SIMCom A7672S** (Cat 1) | B1/3/5/8 + B34/38/39/40/41 [V] | Not confirmed for Indian carriers | Analog audio [V] | Not found | — | Cheap; **not recommended** without VoLTE proof [E] |
| Fibocom (L610, MA510, etc.) | Not investigated in depth | — | — | — | — | Gap: no India voice evidence found |

**Audio quality reports (EC25 family, UAC):**
- "Like an older, low-bandwidth analog phone" (Dec 2025) [M].
- "Robot"-like on the far end (Aug 2026) [M].
- Tinny, quiet outgoing UAC audio, while serial voice (`QPCMV=1,0`) was better. Fixed for that user by firmware `EC25EUXGAR08A19M1G` (Nov 2026) [M].
- One EG25 user switched to the SIM7600 because UAC "sounded terrible", not only because of the sample rate [M].
- A **Linux-specific UAC playback bug** on EC20 (playback degrades, then goes silent within 15 s to 2 min; works on Windows; suspected adaptive-endpoint pacing with `snd-usb-audio`) was open as of Nov 2026 [M].

**Lesson:** pin and record the exact firmware revision (`AT+QGMR`). Expect to request firmware from Quectel support by email, which is how every one of these threads was resolved.

## 3. Call control via AT commands

| Function | Quectel EC2x/EG2x (AT manual V2.0) | SIMCom SIM7600 | Indian carrier support |
|---|---|---|---|
| Answer | `ATA` [V] | `ATA`, then `AT+CPCMREG=1` to start audio [V] | n/a |
| Caller ID | `AT+CLIP=1` [V] | `AT+CLIP=1` (3GPP 27.007) [E] | CLIP is standard; Indian CNAP is a separate, newer service [V, TRAI] |
| Call status | `AT+CLCC`, `AT^DSCI` URC [V] | `AT+CLCC`, `VOICE CALL: BEGIN/END` URCs [V] | n/a |
| DTMF send | `AT+VTS`, `AT+QWDTMF` [V] | `AT+VTS` [E] | n/a |
| DTMF detect | `AT+QTONEDET=1` URC [V]. **On VoLTE, one user saw no URC for remote keypresses** (Jul 2026, unresolved) [M] | Not documented here | VoLTE carries DTMF as RTP telephone-events. Whether the module turns them into a URC or into in-band PCM is unconfirmed [E]. Also run a Goertzel detector on the PCM |
| Hold | `AT+CHLD=2` [V] | `AT+CHLD=2` [E] | Standard |
| Conference | `AT+CHLD=3`. On VoLTE the merged call shows as `"sip:mmtel"` (an IMS conference). `AT+QCHLDIPMPTY=<num>` drops one party [V] | `AT+CHLD=3` [E] | **Jio: 5+1 parties, pre-activated** [V]. Vi: conference VAS [V]. Airtel India: no primary source found |
| Explicit Call Transfer | `AT+CHLD=4` "connects the two calls and disconnects the subscriber" [V] | 27.007 generic [E] | **No evidence any Indian operator offers ECT** [E, absence of evidence] |
| Deflect (before answer) | `AT+CTFR` (ModemManager `Deflect()`) [E] | — | Not useful once the agent has spoken [E] |
| Call forwarding | `AT+CCFC` [V]. On VoLTE this needs Ut/XCAP support in the module [E] | `AT+CCFC` [E] | Jio: always / busy / unanswered / unreachable to any 10-digit Indian number [V]. USSD activation suspended by DoT since Apr 2024 [V] |

## 4. Software paths

| Path | What it gives | Audio | Status / fit |
|---|---|---|---|
| **Own Python adapter** (pyserial + ALSA/tty) | Full control of AT, URCs and PCM framing; easiest to put behind the telephony-adapter interface | UAC via ALSA (`hw:Android` style device) or raw tty PCM | **Recommended for ticket 12** [E] |
| **ModemManager ≥ 1.12** | D-Bus Voice API: CreateCall, Accept, Deflect, HoldAndAccept, **Transfer**, **JoinMultiparty/LeaveMultiparty**, SendDtmf; `AudioPort`/`AudioFormat` properties [V] | Does not carry audio; it only names the port/format [V] | Usable for control later. Must not share the AT port with a custom adapter. SIM7600 in-call audio setup has had a MM issue (#797) [V, title only; page blocked] |
| **oFono** | Voicecall, multiparty | No audio | Mainly phone-OS use (Ubuntu Touch carries QMI call patches out of tree) [M, 2021 kernel list] |
| **asterisk-chan-quectel** (IchthysMaranatha fork + forks) | Asterisk channel for EC2x/EG9x/SIM7600; UAC or tty audio; VoLTE topic tag; `uac=on/off/ext` option [V] | 8 kHz slin [E] | Most mature bridge; a good reference for URC handling. Heavy dependency for a Python core [E] |
| **chan_dongle** | Huawei 3G dongles | — | Not suitable: 3G/CS only; reported "voice support NO" on EC25 [M] |
| AI-pipeline bridges (Pipecat/LiveKit to a modem) | — | — | **None found** with published latency [M, search] |

## 5. Audio quality and added latency

| Item | Figure | Label |
|---|---|---|
| Quectel UAC/USB PCM format | 8 kHz, 16-bit, mono, little-endian | [M] users quoting app note; [V] staff "limited by firmware" |
| Quectel UAC capture endpoint | 8000 Hz, 1 ms packet interval (async); playback endpoint adaptive | [M] EC20 Linux bug report |
| SIMCom USB audio | 8 kHz 16-bit; 16 kHz with `AT+CPCMFRM=1` | [V] app note V1.03 |
| SIM7600 Waveshare example framing | 320-sample (40 ms) speaker chunks at 8 kHz | [V] Waveshare example code |
| Host audio path added latency | ≈ 20–60 ms each way (1–40 ms USB frames + ALSA/tty buffers) | [E] |
| VoLTE mouth-to-ear (network + both UEs) | 150–400 ms one way; R-factor > 90 above 250 ms | [M] trace analysis of a commercial VoLTE network (core.ac.uk paper) |
| UE speech-processing objective | < 85 ms target, 125 ms max | [V] 3GPP-derived figures quoted in a patent |
| Network codec | Jio markets HD voice (AMR-WB, 16 kHz) on VoLTE, but Quectel's USB audio delivers 8 kHz, so wideband is thrown away at the host | [V]/[E] |
| Subjective quality over EC25 UAC | "analog phone booth", "robot", "tinny"; firmware-dependent | [M] forum users |

## Top risks the prototype (ticket 12) must test

1. **IMS registration and incoming VoLTE calls on each carrier SIM** (Airtel first, then Jio, then Vi) with the chosen firmware and MBN. Check `AT+QCFG="ims"` returns `1,1`, and that an incoming call raises `RING`/`+CLIP` rather than the Caller hearing "busy". Record the firmware (`AT+QGMR`) and MBN.
2. **Two-way host audio on Linux** for both paths, UAC and serial (and `CPCMREG` on SIM7600). Includes the reported Linux UAC playback degradation, so soak-test for 10+ minutes.
3. **Sample rate and STT accuracy:** 8 kHz (EC25) against 16 kHz (`AT+CPCMFRM=1` on SIM7600). Run the ticket 02 STT on real recordings from each.
4. **Conference Handover end to end:** hold, dial, merge (`CHLD=3`). Does the IMS conference survive while the agent stays muted? What happens when the agent leaves (`AT+CHUP` / `AT+QCHLDIPMPTY` on itself)? Does `CHLD=4` (ECT) work on any carrier? Test what the Caller hears during hold and ringing.
5. **DTMF detection on VoLTE:** `QTONEDET` URC, in-band Goertzel on PCM, or neither.
6. **Measured latency:** a loopback with a second phone, measuring Caller-speech-end to device-PCM-in, and device-PCM-out to Caller-ear. This gives the network and modem share of the < 1 s budget.
7. **Jio device acceptance:** whether a module IMEI gets VoLTE service on a normal Jio SIM without operator intervention.
8. **Call forwarding as a safety net:** whether `AT+CCFC` works over IMS, or forwarding must be set from a handset or the operator.
9. **Host compatibility:** `option`/`qmi_wwan`/`snd-usb-audio` on the Jetson L4T kernel against the x86 mini-PC.

## Open questions

- Does any Indian operator support ECT (call transfer that releases the device) on VoLTE? Ask Airtel/Jio enterprise sales directly.
- Is Airtel India conference calling on VoLTE available on business postpaid, and at what cost?
- Does the IMS conference continue if the initiating party (the device) drops? Jio's FAQ implies no.
- Can Quectel supply 16 kHz UAC firmware for the EC25/EG25? It has been asked repeatedly on the forum with no answer.
- Is there a Jio-certified IoT module list? None was found.

## Sources

**Vendor documents**
- Quectel, *EC2x&EG9x&EG2x-G&EM05 Series AT Commands Manual V2.0* (2021-02-24): AT+CHLD (incl. 4 = ECT), AT+QCHLDIPMPTY VoLTE conference, AT+QDAI 16 kHz note, AT+QTONEDET, AT+CCFC, AT+VTS. https://bluerobotics.com/wp-content/uploads/2025/05/Quectel_AT_Commands_Manual_V2.0.pdf
- SIMCom, *SIM7100_SIM7500_SIM7600 Series USB AUDIO Application Note V1.03* (2017-07-11): AT+CPCMREG, 8 kHz, AT+CPCMFRM=1 for 16 kHz. https://files.waveshare.com/upload/8/8e/SIM7100_SIM7500_SIM7600_Series_USB_AUDIO_Application_Note_V1.03.pdf
- Quectel EG915U series page (variants, bands, VoLTE optional, audio). https://www.quectel.com/product/lte-eg915u-series
- Quectel EC200A Series Specification V1.4 (CN variant = China, India; VoLTE). https://developer.quectel.com/en/wp-content/uploads/sites/2/2024/11/Quectel_EC200A_Series_LTE_Standard_Specification_V1.4.pdf
- Quectel EC25 series / EC25-E band listings. https://www.quectel.com/product/lte-ec25-e/ ; https://www.everythingrf.com/products/cellular-modules/quectel/811-439-ec25-e ; https://uk.rs-online.com/web/p/rf-modules/2069155
- Quectel EG25-G Mini PCIe Specification V1.7. https://quectel.com/content/uploads/2024/03/Quectel_EG25-G_Mini_PCIe_LTE_Standard_Specification_V1.7-1-1.pdf
- A7672S spec (bands). https://stgaws.robu.in/wp-content/uploads/2023/03/A7672S_Spec_210324.pdf
- Waveshare SIM7600G-H dongle wiki (VoLTE setting). https://www.waveshare.com/wiki/SIM7600G-H_4G_DONGLE
- Waveshare SIM7600X voice call example. https://www.waveshare.com/wiki/SIM7600X_Raspberry_Pi_Raspbian_Voice_Call

**Linux and open-source software**
- ModemManager Voice API. https://www.freedesktop.org/software/ModemManager/api/latest/gdbus-org.freedesktop.ModemManager1.Modem.Voice.html
- ModemManager Call API. https://www.freedesktop.org/software/ModemManager/api/latest/gdbus-org.freedesktop.ModemManager1.Call.html
- ModemManager issue #797 (SIM7600G-H in-call audio). https://gitlab.freedesktop.org/mobile-broadband/ModemManager/-/issues/797
- asterisk-chan-quectel. https://github.com/IchthysMaranatha/asterisk-chan-quectel ; https://codeberg.org/mpmc/asterisk-chan-quectel
- Pine64 PinePhone modem docs (MBN, ims). https://pine64.org/documentation/PinePhone/Modem/
- EC25 vs ofono on PinePhone (kernel list). https://lore.kernel.org/all/20210407225642.GA23328@duo.ucw.cz/T/
- MEGAphone EC25 voice write-up (Jan 2026). https://c65gs.blogspot.com/2026/01/megaphone-cellular-modem-voice-circuit.html

**Quectel forum (user reports and staff replies)**
- EC25-EUX UAC + VoLTE quality and firmware. https://forums.quectel.com/t/ec25-ec25-eux-and-uac-volte/53793
- EC25 16 kHz sampling. https://forums.quectel.com/t/ec25-sampling-rate-16khz/39082
- EG25 16 kHz UAC "limited by firmware". https://forums.quectel.com/t/eg25-16khz-sample-rate-uac-audio-mode/46415
- EC20 Linux UAC playback degrades. https://forums.quectel.com/t/ec20cefag-r08a03m4g-uac-playback-degrades-then-dies-on-linux-works-fine-on-windows-firmware-request/62866
- EC25 VoLTE incoming DTMF not detected. https://forums.quectel.com/t/ec25-volte-incoming-dtmf-qtonedet-urc-not-observed-when-remote-party-presses-keypad/58896
- EG800AK no VoLTE on Airtel India; staff recommend EG915U. https://forums.quectel.com/t/eg800ak-cn-firmware-no-volte-ims-support-incoming-calls-show-busy-on-airtel-india/61603
- EG25-G problem with Jio SIM. https://forums.quectel.com/t/eg25-g-problem-with-jio-sim/5277
- EC25-E SIM registration (Reliance India VoLTE MBN). https://forums.quectel.com/t/ec25-e-sim-registration-failed-gsm-volte/54567
- EC25-E MBN list incl. Reliance_India_VoLTE. https://forums.quectel.com/t/ec25-e-mini-additional-mbn-files/13473
- EC25-E Jio calls fixed via MBN + ims. https://forums.quectel.com/t/have-some-queries-for-ec25-e/2329
- EG25-G VoLTE requires operator provisioning. https://forums.quectel.com/t/eg25-g-falls-back-to-3g-when-try-to-make-a-call/55991
- EC200U-CN Jio SIM issues. https://forums.quectel.com/t/indian-jio-operator-sim-works-in-mobile-phone-but-not-in-ec200u-cn/49258 ; https://forums.quectel.com/t/ec200u-cn-not-getting-jio-network/48917
- Voice-over-USB vs UAC staff guidance. https://forums.quectel.com/t/ec25-voice-over-usb/4262
- SIM7600G-H CPCMREG no audio (DigiKey forum). https://forum.digikey.com/t/sim7600g-h-cpcmreg-1-returns-ok-but-usb-pcm-audio-never-transfers/72839

**Carriers and regulators**
- Jio multi-party conference (5+1, pre-activated). https://www.jio.com/help/faq/mobile/services/hd-voice/what-is-multi-party-voice-call-conferencing-service
- Jio: ending a conference (initiator must disconnect). https://www.jio.com/help/faq/mobile/services/hd-voice/how-do-i-end-a-voice-conference
- Jio call forwarding types. https://www.jio.com/help/faq/mobile/services/hd-voice/what-is-call-forwarding-service
- Vi conference call VAS. https://www.myvi.in/value-added-services/conference-call
- DoT order discontinuing USSD call forwarding from 15 Apr 2024. https://dot.gov.in/sites/default/files/28032024%20ussd.pdf
- DoT M2M guidelines. https://dot.gov.in/sites/default/files/M2M%20Guidelines.PDF?download=1
- Airtel 3G shutdown press releases (Kolkata, Punjab, Maharashtra). https://www.airtel.in/press-release/06-2019/airtel-shuts-down-3g-network-in-kolkata ; https://www.airtel.in/press-release/10-2019/airtel-shuts-down-3g-network-in-punjab-upgrades-customers-to-high-speed-4g-network ; https://www.airtel.in/press-release/12-2019/airtel-discontinues-3g-services-in-maharashtra-excluding-mumbai-and-goa
- Jio VoNR rollout. https://www.rcrwireless.com/20250909/5g/jio-vonr-india

**Secondary sources (context only)**
- Vi 3G shutdown and 2G continuation. https://telecomtalk.info/vodafone-idea-to-shut-down-3g-completely-in-fy25/915663
- India band usage. https://www.frequencycheck.com/carriers/jio-india ; https://www.frequencycheck.com/countries/india ; https://telecomtalk.info/frequency-bands-used-india-telecommunication/132738/
- M2M SIMs in India (whitelisting). https://circuitdigest.com/articles/how-can-you-get-and-use-an-m2m-iot-sim-card-in-india
- Jio VoLTE on a non-standard handset after contacting Jio. https://community.e.foundation/t/volte-support-for-jio-indian-telecom-subscribers/71033
- VoLTE mouth-to-ear delay analysis. https://core.ac.uk/download/249335323.pdf
- India prices: https://www.digikey.in/en/products/detail/quectel/EC25EFA-MINIPCIE/21272448 ; https://evelta.com/sim7600g-h-4g-dongle ; https://hubtronics.in/sim7600g-h-4g-dongle ; https://zbotic.in/product/sim7600ei-4g-lte-high-speed-modem-gps-gnss-iot-board-raspberry-pi-compatible/ ; https://www.rhydolabz.com/sim7600ei-4g-3g-2g-gsm-gprs-gps-uart-modem-with-audio
