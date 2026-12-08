---
title: "Hardware options: Jetson Orin Nano Super 8GB vs an RTX 8GB-class x86 box, and cheaper alternatives (India, Dec 2026)"
ticket: wayfinder/edge-voice-receptionist/tickets/04-hardware-options.md
date: 2026-12-09
status: findings
---

# Hardware options for the Edge Voice Receptionist

The question: which hardware runs the stack chosen in ticket 02 (nemotron-speech-streaming-en-0.6b STT → Qwen3.5-4B INT4 non-thinking → Kokoro-82M TTS, about 6–6.5 GB of GPU memory), plus a Memvid `.mv2` index, an embedding model and the web console, and how much does it cost in India? The budget is about $500 per device.

**How the numbers are labelled**
- **[M]** means measured by the cited source. Retail prices are listing snapshots on the date given.
- **[V]** means a vendor's or author's own claim.
- **[E]** means my estimate, with the reasoning shown.

**Exchange rate.** I use **₹93 = $1** throughout. USD/INR was 94.48 on 5 Nov 2026, and forecasts for December range from about 90 to 96.5 ([Cambridge Currencies](https://cambridgecurrencies.com/usd-to-inr-forecast-2025-rupee-outlook/), [poundf](https://poundf.co.uk/usd-inr)). Every USD figure therefore carries about ±4 %.

## Recommendation

1. **Primary reference platform: an x86 micro-ATX box with an NVIDIA RTX GPU, running Ubuntu 24.04 and CUDA. The reference card is the RTX 3060 12GB, bought used.**
   - It meets the latency target with the ticket-02 stack. It is about as fast as the RTX 4060 that ticket 02 assumed, at 0.45–0.75 s to first audio [E]. In llama.cpp it does 2,408 tok/s prefill and 77 tok/s decode on a 7B Q4_0 model [M]. Ticket 02 estimated the 4060 at about 2,300–2,600 tok/s prefill and 60 tok/s decode on the same model.
   - It has 12 GB, which leaves ~5 GB spare beyond the 8 GB model budget for the embedding model, retrieval and any later growth.
   - Write the spec as **"NVIDIA, Turing or newer, at least 8 GB, at least RTX 3060-class prefill"**, so that an RTX 3060, 4060 or 5060 can be swapped in. Keep the models inside 8 GB so that 8 GB cards stay valid.
2. **Budget alternative: the same box with a used RTX 3050 8GB or RTX 2060 SUPER 8GB, and a used CPU, board and RAM.**
   - It probably meets p50 < 1 s, at 0.55–0.85 s [E], but has less margin for p95 < 1.5 s.
   - Use it only after the prototype has measured its latency.
3. **Jetson Orin Nano Super 8GB is no longer the budget option. It is not recommended for this stack.**
   - **NVIDIA raised the dev kit from $249 to $399 in July 2026** [M, CNX]. The Indian retail price is ₹54,999 including GST [M, Variety Infotech]. Its bill of materials is now *higher* than the used-GPU x86 box.
   - It still misses the latency target with a 4B LLM: ~1.1–1.4 s [E, ticket 02].
   - The STT, LLM, TTS, embedding model, Python processes and web console would all share about 6.5–6.9 GB of usable memory [M, forum].
   - Keep the Jetson only as a fallback that needs a 2B LLM. Look again when the **Jetson Orin Nano 2** ships: 8 GB, 78 TOPS, "~2× Orin Nano Super", dev kit expected in H1 2027, price unknown [V, JetsonHacks].
4. **Is ~$500 achievable? Only with mostly used parts, and it must be treated as a stretch.**

   | Build | Total (₹, Dec 2026) | Total (USD) | Meets latency |
   |---|---|---|---|
   | All used (GPU and platform), plus new SSD, PSU, modem and UPS | ₹38–59k (realistic ≈ ₹48k) | **$411–639 (≈ $515)** | Yes (3060). Marginal (3050 or 2060S) |
   | Used RTX 3060 plus a new platform (**reference**) | ₹51–74k | **$550–795** | Yes |
   | All new with an RTX 5060, at today's spiked prices | ₹92–105k | $990–1,125 | Yes |
   | Jetson Orin Nano Super kit | ₹67–76k | $720–820 | No (4B). Maybe (2B) |

   - Indian GPU prices are **spiked in December 2026**. The new RTX 5060 is at ₹55,900 against a 3-month median of ₹29,760. The new RTX 3060 12GB is at ₹41,999 against ₹23,900 [M, GPUPrix, 8 Dec 2026].
   - DRAM and SSD prices are also inflated by the AI memory shortage [M/V, Smartprix and others].
   - **Proposal: raise the ceiling to about $650 (₹60k) per device.** That covers a reference build with a used GPU and a new platform carrying warranty, plus the modem and UPS. Keep **$500 as a target** for volume builds made from used parts. That is a rise of about **$150 (+30 %)**. If the spec requires all-new parts with warranty, the ceiling has to be about $750–800 at median GPU prices, or about $1,050 at today's prices.
5. **Rejected for this build:**
   - Mac mini M4 16GB: prefill on a 4B model is too slow, at 384 tok/s [M, community], and it has no CUDA path for NeMo STT.
   - Raspberry Pi 5 + Hailo-10H: limited to 1.5B models, at 320 ms prefill for 96 tokens [V].
   - Intel Arc B580: it has 12 GB, but the software is immature, there is no NeMo or CUDA path, and it is out of stock in India.
   - AMD 8 GB cards: no supported ROCm path for NeMo or ONNX on consumer RDNA3 that I could verify.
   - Ryzen AI and Lunar Lake NPUs: no evidence that they can run a 4B LLM, STT and TTS together inside the latency budget.
   - Jetson Orin NX 16GB: the module alone is now $999 [M, CNX].

## 1. Platform comparison

| | **x86 + RTX 3060 12GB (used)** | **x86 + RTX 4060 / 5060 8GB (new)** | **x86 + RTX 3050 8GB / 2060 SUPER 8GB (used)** | **Jetson Orin Nano Super 8GB** | **Mac mini M4 16GB** |
|---|---|---|---|---|---|
| Memory available to the models | 12 GB GDDR6 dedicated, 360 GB/s. Host RAM (16 GB) is separate, so the embedding model, Memvid and web UI live there | 8 GB GDDR6/GDDR7 dedicated (272 GB/s on the 4060). Ticket-02 stack ≈ 6–6.5 GB [E], leaving 1.5–2 GB | 8 GB, 224 GB/s (3050) / 448 GB/s (2060S) | 8 GB LPDDR5 **shared** with the OS and CPU, 102 GB/s [V]. ~7.3 GB visible; ~6.45–6.9 GB free headless after tuning [M, forum]. JetPack 7.2 idle ≈ 800 MiB vs 1.4 GiB on JP 6.2 [M, Seeed]. A 4B stack needs ≈ 7–7.5 GB plus the CPU-side apps: **does not fit** [E] | 16 GB unified (~10–12 GB usable by the GPU by default [E]) |
| LLM speed (prefill / decode) | 7B Q4_0: 2,408 / 77 tok/s [M, llama.cpp scoreboard]. For a 4B, about 4,000+ / 120+ tok/s [E, ×7/4] | 4060: ≈ 4,000–4,500 / 85–95 tok/s for a 4B [E, ticket 02]. 5060 Ti 16GB: 4,196 / 93 tok/s on 7B [M]; the 5060 is lower [E] | 2060S on 7B: 1,564 / 61 tok/s [M]. For a 4B, ≈ 2,700 / 100 tok/s [E]. 3050 8GB similar or lower [E, 20 SMs vs 28 on the 3060] | Qwen3-4B INT4 (Orin NX proxy): ~1,190 tok/s prefill, 30 tok/s decode [M, ticket 02] | Qwen3-4B 4-bit, oMLX: 384 tok/s prefill at 1k context [M, community] |
| Time to first audio with the ticket-02 stack | **0.45–0.75 s [E]** ✔ | **0.47–0.74 s [E, ticket 02]** ✔ | **0.55–0.85 s [E]**, p50 ✔, p95 tighter | 4B: **1.1–1.4 s [E]** ✘. 2B plus prefix caching: maybe < 1 s [E] | ≈ 1.2–1.6 s [E: 400–600-token prefill at 384 tok/s] ✘ |
| Software | First-class. Ubuntu 24.04, NVIDIA driver, CUDA 12/13, llama.cpp CUDA, ONNX Runtime CUDA/TensorRT EP, NeMo (PyTorch), TensorRT. CUDA 13 dropped Maxwell, Pascal and Volta; Turing and newer are fine [V, NVIDIA] | Same | Same. The 2060S is Turing, so it has no BF16; use FP16 or INT8 [E] | JetPack 7.2/7.2.1: Jetson Linux 39.2, Ubuntu 24.04, kernel 6.8, CUDA 13.x, TensorRT 10.16 [V]. No SD-card image for the Orin Nano dev kit; it flashes from a unified ISO [V]. TensorRT Edge-LLM supports up to Qwen3.5-2B on the Orin Nano [M, ticket 02]. **llama.cpp on the 8 GB unified memory has known NvMap and contiguous-allocation crashes on JP 7.2/7.2.1**. Workarounds: `--fit off --ctx-size N --cache-ram 0`, or `GGML_CUDA_ENABLE_UNIFIED_MEMORY=1` [M, forum]. No Riva/Nemotron STT numbers for the Orin Nano found (ticket 02) | MLX, llama.cpp Metal, parakeet-mlx. No CUDA, so no NeMo or TensorRT |
| Cellular modem connectivity | USB 3 ports, and PCIe x1 slots for a PCIe-to-M.2 Key B or mPCIe carrier [E] | Same | Same | 4 × USB 3.2 Type-A (10 Gbps), 1 × USB-C. M.2 Key-M 2280 (PCIe 3 x4), Key-M 2230 (x2), Key-E (Wi-Fi). **No M.2 Key B and no mPCIe**, so the modem has to connect over USB [M, NVIDIA dev-kit guide] | USB-C / Thunderbolt only |
| Power, 24/7 | GPU idles at ~12 W [M, Igor's Lab]. System idle ≈ 30–45 W at the wall [E]. Short bursts during a call of ~150–200 W [E]. 170 W TGP [V] | 4060 idles at ~10–14 W measured. Software reports ~52 W, but the card has no power sensor [M, Igor's Lab / NVIDIA forum]. System ≈ 25–40 W idle [E]. 115 W TGP | 3050: 130 W TGP. 2060S: 175 W [V] | 7–25 W module power modes [V]. Box ≈ 8–15 W average [E] | ≈ 5–10 W idle [E] |
| Electricity per year at ₹10/kWh | ≈ ₹2,600–3,900 [E] | ≈ ₹2,200–3,500 [E] | ≈ ₹2,600–3,900 [E] | ≈ ₹700–1,300 [E] | ≈ ₹500–900 [E] |
| Noise and thermals | Many cards stop their fans at idle (zero-RPM). The PSU fan is ~quiet. A mATX case needs a dust filter. Indian ambient temperatures of 35–45 °C need a ventilated spot [E] | Same | Same | Small fan on the heatsink, fanless at low load. Fine in an office. In a hot, dusty room, put it in a vented enclosure [E] | Near silent |
| Size | Micro-ATX tower (~20–30 L) | Same | Same | Palm-sized | Palm-sized |

**Notes behind the table**
- **x86 memory is the easy case.** STT, LLM and TTS use the GPU's memory. The Memvid index, the embedding model (a small sentence-embedding model on the CPU, a few hundred MB [E]), the Python agent core and the web console all use host RAM. 16 GB of host RAM is comfortable [E].
- **Jetson memory is the hard case.** Everything shares one 8 GB pool, and the forum's 6.45–6.9 GB free figure was reached only after disabling services including **ModemManager**, which this design may need for the modem.
- **Jetson Orin Nano 2** was announced on 25 Aug 2026: 8 GB, 78 TOPS, 8-core Arm, "~2× inference vs Orin Nano Super at 40 % less power", module and dev kit expected in H1 2027 [V, JetsonHacks]. If NVIDIA's 2× claim holds for prefill, a 4B LLM might reach ~0.7–0.9 s [E]. It still has the 8 GB shared-memory limit. Re-check when it ships.

### Candidates considered and why they're out

| Candidate | Verdict | Why |
|---|---|---|
| **Jetson Orin NX 16GB** | Out | Module price went from $599 to **$999** (1k units), and it still needs a carrier board [M, CNX]. Would fit the memory, but at about 2× the budget |
| **Mac mini M4 16GB** | Out | ₹55,699 [M, Reliance Digital, Aug 2026]. Prefill of 384 tok/s on a 4B model misses the target [M, community]. No CUDA for Nemotron STT. Low power, but macOS for a 24/7 appliance with a USB modem is awkward [E] |
| **Raspberry Pi 5 + AI HAT+ 2 (Hailo-10H, 8 GB)** | Out | Runs LLMs of about 1.5B (Qwen2.5-1.5B). Prefill of 96 tokens takes 320 ms vs 2,039 ms on the Pi CPU [V, Raspberry Pi]. Decode is reported anywhere from ~6.5 tok/s [M, CNX] to "slower than the Pi CPU" [M, Jeff Geerling]. No 4B tool-calling LLM, and no GPU for STT or TTS |
| **Intel Arc B580 12GB** | Out for now | ₹37,895, **out of stock** [M, GPUPrix, 8 Dec 2026]. In llama.cpp, Vulkan beats SYCL on this card, and decode numbers in reports vary by 3× [secondary]. No NeMo path; STT would need an ONNX/OpenVINO port. That is a large software tax for a single-developer appliance |
| **AMD RX 7600 / 9060 8GB** | Out | llama.cpp Vulkan works, but NeMo and ONNX-ROCm on consumer RDNA cards is not a supported, well-trodden path [E]. No price advantage found |
| **Ryzen AI / Lunar Lake NPU mini-PCs** | Out | NPUs are built for low-power SLMs. I found no evidence of 4B prefill at > 1,000 tok/s alongside STT and TTS. DDR5 prices make these mini-PCs > $600 [E] |
| **OEM SFF office PC (OptiPlex/ThinkCentre) + GPU** | Out as-is | The OEM PSUs (~200–260 W) have no PCIe power connector and use proprietary motherboard connectors. Only 75 W slot-powered, low-profile cards fit, and none of those has 8 GB at 3060-class speed [E]. A used **tower** platform (standard ATX PSU) is the right "used" route |
| **RTX 4060 low-profile** | Out on price | Same chip as the 4060, but more expensive, and the 4060 is out of stock in India. All tracked listings are OOS; the cheapest is ₹27,399 [M, GPUPrix, 8 Dec 2026] |
| **Used RTX 3070 / 3070 Ti 8GB** | Possible | ₹25,000 for a 3070 Ti [M, TechEnclave, Nov 2026]. Faster than the 3060, but 220–290 W TGP and only 8 GB. Not better value than a 3060 12GB for 24/7 use [E] |

## 2. Bill of materials (India, December 2026)

Prices are listing snapshots and include GST unless noted. USD is at ₹93. Used prices come from Indian enthusiast marketplaces, which have thin samples and scam risk. Buy with in-person testing.

### 2a. Reference build: x86 + used RTX 3060 12GB, new platform

| Item | Choice | ₹ | USD | Basis |
|---|---|---|---|---|
| GPU | RTX 3060 12GB, **used** | 15,000–25,000 | 161–269 | [M] TechEnclave sales: ₹15,000 (Jun 2026), ₹25,000 (Nov 2026). Forum asking prices ₹23–30k. New: ₹41,999 (3-mo median ₹23,900) [M, GPUPrix] |
| CPU | Intel Core i3-12100F (4C/8T) | 8,500–10,650 | 91–115 | [M] MDComputers offer ₹10,650; guide ₹8,500 |
| Motherboard | H610M DDR4 mATX | 6,500–7,200 | 70–77 | [M] Flipkart Gigabyte H610M H V2 ₹7,187 |
| RAM | 16 GB DDR4-3200 (1 × 16) | 3,000–5,000 | 32–54 | [M] Flipkart ₹3,090 (Kingston Fury) up to Amazon ₹4,604. **Some retailers list ₹11–12k** because of the memory shortage |
| Storage | 512 GB NVMe | 4,760–7,440 | 51–80 | [M] Microcenter India ₹4,760 (ADATA Legend 840). Price tracker ₹7,439 (5 Dec 2026) |
| PSU | 450 W 80+ Bronze (Cooler Master MWE 450 V2) | 3,150–3,900 | 34–42 | [M] Variety Infotech ₹3,149, Microcenter India ₹3,890 |
| Case | mATX with a dust filter | 2,000–3,000 | 22–32 | [E] |
| **Compute subtotal** | | **42,910–62,190** | **461–669** | |
| Modem | 4G LTE Cat-4 module with VoLTE voice + USB carrier + 2 LTE antennas (e.g. Waveshare SIM7600G-H dongle, or Quectel EC25-E + mPCIe-USB adapter) | 5,000–8,000 | 54–86 | [M] SIM7600G-H dongle ₹4,880–5,220 (Hubtronics, Zbotic). EC25-E module ₹3,180 (Evelta). mPCIe-to-USB adapter with SIM slot and 2 antennas ~$12–21 import [M, Newegg]. **Voice and audio-path suitability is ticket 03's call** |
| UPS | 600 VA line-interactive (APC BX600C-IN) | 3,300–3,600 | 35–39 | [M] Amazon ₹3,300, Flipkart ₹3,419–3,599 |
| SIM | Business postpaid voice SIM (Jio, Airtel or Vi) | ~300–600 / month (opex) | ~3–6 / month | [E]. Jio is VoLTE-only, so the modem must do VoLTE (ticket 03 and 08) |
| **Total capex** | | **51,210–73,790** | **551–793** | |

### 2b. Budget build: mostly used parts

| Item | Choice | ₹ | USD | Basis |
|---|---|---|---|---|
| GPU | RTX 3060 12GB used at the low end, *or* a used RTX 3050 8GB / 2060 SUPER 8GB | 12,000–20,000 | 129–215 | [M] 3060 at ₹15,000 (TechEnclave, Jun 2026). 3050 and 2060S used prices are [E], below the 3060 |
| CPU + board + RAM | Used combo: Intel 8th–10th gen i3/i5 + B360/B460/H410 + 16 GB DDR4, standard ATX | 9,000–14,000 | 97–151 | [E] from used-market norms. No verified source. Refurbished OptiPlex 7040/7050 SFF whole PCs list at ₹13,500–14,000 [M, IndiaMART] but cannot take the GPU |
| Storage | 512 GB NVMe, new | 4,760–7,440 | 51–80 | [M] as above |
| PSU | 450 W 80+ Bronze, new (never buy a used PSU for 24/7 use) | 3,150–3,900 | 34–42 | [M] as above |
| Case | Used or cheap mATX | 1,000–2,500 | 11–27 | [E] |
| Modem + antennas | as 2a | 5,000–8,000 | 54–86 | [M]/[E] |
| UPS | as 2a | 3,300–3,600 | 35–39 | [M] |
| **Total capex** | | **38,210–59,440** | **411–639** | Realistic middle ≈ ₹48k ≈ **$515** [E] |

### 2c. All-new RTX 5060 8GB build (for comparison)

| Item | ₹ | USD | Basis |
|---|---|---|---|
| RTX 5060 8GB, new | 55,900 (3-mo median 29,760) | 601 (320) | [M] GPUPrix, 8 Dec 2026, INNO3D Twin X2 |
| Rest of the platform, as 2a (CPU, board, RAM, SSD, PSU, case) | 27,910–37,190 | 300–400 | [M]/[E] |
| Modem + UPS | 8,300–11,600 | 89–125 | [M]/[E] |
| **Total** | **92,110–104,690** (≈ 66–79k at median GPU price) | **990–1,126** (≈ 709–845) | |

The RTX 5050 8GB is ₹49,000 [M]. The RTX 3050 8GB is ₹32,429 new [M, GPUPrix, 8 Dec 2026]. A new 3050 costs more than a used 3060 12GB, which is faster and has more memory.

### 2d. Jetson Orin Nano Super 8GB build

| Item | ₹ | USD | Basis |
|---|---|---|---|
| Dev kit (module + carrier + heatsink/fan + PSU) | 54,999 | 591 | [M] Variety Infotech, incl. GST. NVIDIA list price $399 since Jul 2026 [M, CNX]. IndiaMART listings at ₹30–33k are probably old stock or exclude GST; unverified |
| NVMe SSD 256–512 GB (the dev kit has no on-board storage) | 4,760–7,440 | 51–80 | [M] |
| Modem (USB only; no Key B) + antennas | 5,000–8,000 | 54–86 | [M]/[E] |
| DC UPS (12/19 V mini-UPS) | 2,000–3,000 | 22–32 | [E] |
| Vented enclosure (optional) | 0–3,000 | 0–32 | [E] |
| **Total** | **66,759–76,439** | **718–822** | |

The Jetson box costs **more** than the reference x86 build and does not meet the latency target with the 4B stack.

## 3. What has to be true for $500

- **Buy the GPU used.** The new-card market in India is spiked: current listings run 40–90 % above 3-month medians [M, GPUPrix]. A used RTX 3060 12GB at ₹15–20k is the single biggest saving.
- **Buy the CPU, board and RAM used** as a tower platform with a standard ATX PSU. Avoid OEM SFF boxes.
- **Buy the PSU, SSD and UPS new**, because they are the reliability items for a 24/7 box.
- **Accept the risks.** Used-GPU supply isn't repeatable at volume, there's little or no warranty, and there's scam risk on OLX-type marketplaces [M, TechEnclave thread]. For one pilot Deployment this is fine. For a product line, plan on ~$650 or wait for GPU prices to return to their medians.

## 4. Open questions

1. **Prototype measurement.** All latency figures for the 3060, 3050 and 2060S are scaled from llama.cpp 7B benchmarks [E]. Run the full stack on a used 3060 12GB and on an 8 GB card (3050 or 4060) to confirm p50 and p95, including Nemotron STT and Kokoro sharing the GPU.
2. **Ticket 03 (modem):** which module gives a usable call-audio path, USB Audio Class or PCM/I2S, with VoLTE on Jio, Airtel and Vi? That choice may change the modem line, e.g. an M.2 Key B module needing a PCIe-to-M.2 carrier on x86.
3. **Price volatility.** Indian GPU and DRAM prices moved 40–100 % within months in 2026. Re-quote before procurement (ticket 11).
4. **Jetson Orin Nano 2** (H1 2027): verify its price, memory bandwidth, and whether a 4B LLM reaches < 1 s on it. If it is ≤ $400, it could become the low-power reference.
5. **Used-platform cost** for the budget build (₹9–14k) is an estimate with no verified source. Gather 3–5 real listings.
6. **Power cuts:** is a 600 VA UPS enough (≈ 10–20 min at idle draw [E]), or does a Deployment need longer backup or auto-shutdown over USB?

## Sources

**Jetson**
- NVIDIA, Jetson Orin Nano Super Developer Kit product page (GPU, memory, bandwidth, 7–25 W): https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/
- NVIDIA, Orin Nano dev kit user guide, hardware layout (USB, M.2 keys): https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/hardware_layout.html
- NVIDIA developer forum, JetPack 7.2 announcement (Jetson Linux 39.2, CUDA, TensorRT versions): https://forums.developer.nvidia.com/t/jetpack-7-2-jetson-software-goes-agentic-with-jetson-linux-39-2/372056
- NVIDIA, JetPack 7.2 / 7.2.1 downloads and notes: https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2 and https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.1
- NVIDIA blog, JetPack 7.2 memory efficiency (Ubuntu 24.04, kernel 6.8, CUDA 13.0; AGX Orin LLM tok/s): https://developer.nvidia.com/blog/deploy-agentic-ready-ai-at-the-edge-with-memory-efficiency-in-nvidia-jetpack-7-2
- Seeed wiki, JetPack 7.2 memory optimization (~800 MiB vs 1.4 GiB idle): https://wiki.seeedstudio.com/jetpack_7_2_memory_optimization_deep_dive/
- NVIDIA forum, "Free up memory for Jetson Orin Nano Super JetPack 7.2" (7.3 GB visible, 6.45–6.9 GB free): https://forums.developer.nvidia.com/t/free-up-memory-for-jetson-orin-nano-super-jetpack-7-2/372526
- NVIDIA forum, NvMap allocator crash, llama.cpp on Orin Nano, JP 7.2/7.2.1: https://forums.developer.nvidia.com/t/nvmap-allocator-crash-on-jetson-orin-nano-running-llama-cpp-vlm-gemma-3-4b-root-cause-found-jetpack-7-2-7-2-1/380334
- CNX Software, Jetson price increases of up to 101 % (22 Jul 2026): https://cnx-software.com/2026/07/22/nvidia-increases-the-price-of-jetson-modules-and-devkits-by-up-to-101
- JetsonHacks, August 2026 newsletter (Jetson Orin Nano 2 announcement): https://jetsonhacks.com/2026/08/26/jetsonhacks-august-2026-newsletter/
- Variety Infotech, Orin Nano Super dev kit ₹54,999: https://varietyinfotech.com/product/nvidia-jetson-orin-nano-super-developer-kit/
- IndiaMART listings (₹30–33k, unverified): https://m.indiamart.com/proddetail/nvidia-jetson-orin-nano-super-ipc-2200-on-computers-2855704346562.html

**GPUs and performance**
- llama.cpp CUDA scoreboard (RTX 3060, 2060 SUPER, 4060 Ti, 5060 Ti, AGX Orin): https://github.com/ggml-org/llama.cpp/discussions/15013
- GPUPrix India, 8 Dec 2026: RTX 4060 https://gpuprix.com/india/gpus/geforce-rtx-4060 · RTX 5060 https://gpuprix.com/india/gpus/geforce-rtx-5060 · RTX 5050 https://gpuprix.com/india/gpus/geforce-rtx-5050 · RTX 3060 12GB https://gpuprix.com/india/gpus/geforce-rtx-3060-12gb · RTX 3050 8GB https://gpuprix.com/india/gpus/geforce-rtx-3050-8gb · Arc B580 https://gpuprix.com/india/gpus/arc-b580
- TechEnclave used GPU price guide: https://techenclave.com/market/price-guide/computer-components/gpus-graphics-cards and thread https://techenclave.com/t/how-much-to-pay-for-rtx-3060/446722
- Igor's Lab, RTX 4060 power (measured idle vs NVAPI): https://www.igorslab.de/en/nvidia-geforce-rtx-4060-8-gb-in-an-objective-review/8 ; RTX 3060 12GB power: https://igorslab.de/en/nvidia-geforce-rtx-3060-12-gb-in-test-with-a-board-partner-card-what-can-the-msi-rtx-3060-gaming-x-trio-be-an-ampere-entry-drug/12
- NVIDIA CUDA features archive (Maxwell/Pascal/Volta removed in CUDA 13.0): https://docs.nvidia.com/cuda/cuda-features-archive/index.html
- Intel Arc B580 LLM software status: https://llmhardware.io/guides/intel-arc-b580-llm-guide ; llama.cpp SYCL discussion: https://github.com/ggml-org/llama.cpp/discussions/23313

**Alternatives**
- Raspberry Pi AI HAT+ 2 announcement (Hailo-10H, prefill table): https://www.raspberrypi.com/news/introducing-the-raspberry-pi-ai-hat-plus-2-generative-ai-on-raspberry-pi/
- CNX Software, AI HAT+ 2 review: https://www.cnx-software.com/2026/01/20/raspberry-pi-ai-hat-2-review-a-40-tops-ai-accelerator-tested-with-computer-vision-llm-and-vlm-workloads/
- Jeff Geerling, AI HAT+ 2: https://jeffgeerling.com/blog/2026/raspberry-pi-ai-hat-2
- oMLX community benchmark, base M4 16GB, Qwen3-4B-Instruct-2507 4-bit: https://omlx.ai/benchmarks/uh9uucgo
- Reliance Digital, Mac mini price list: https://www.reliancedigital.in/collection/mac-mini

**Other BOM items**
- MDComputers, i3-12100F: https://mdcomputers.in/product/intel-core-i3-12100f-bx8071512100f-desktop-processor/processor/entry-level-processor
- Flipkart, Gigabyte H610M H V2: https://www.flipkart.com/gigabyte-h610m-h-v2-ddr4-intel-h610-express-chipset-lga-1700socket-micro-atx-intel-motherboard-desktop/p/itm551f77202d7e5
- Flipkart, Kingston Fury Beast 16GB DDR4: https://www.flipkart.com/kingston-fury-beast-ddr4-16-gb-pc-3200mhz-cl16-desktop-ram-kf432c16bb-16/p/itm20224ee005b61 ; PrimeABGB, ValueRAM 16GB: https://www.primeabgb.com/online-price-reviews-india/kingston-valueram-16gb-3200mhz-ddr4-desktop-memory-kvr32n22s8-16/
- Smartprix / Gigabyte India on the memory shortage: https://www.smartprix.com/bytes/gigabyte-india-ram-prices-ddr5-memory-shortage-2028/
- Microcenter India NVMe: https://microcenterindia.com/collections/nvme-ssd ; PriceBefore, Consistent 512GB: https://www.pricebefore.com/consistent-512-gb-nvme-pcie-m-p1074736.html
- Cooler Master MWE 450 V2: https://varietyinfotech.com/product/cooler-master-mwe-450-bronze-v2/ and https://microcenterindia.com/products/cooler-master-mwe-450-v2-smps
- APC BX600C-IN: https://www.flipkart.com/apc-bx600c-in-ups/p/itmedcyjb2hzghzg and https://pricee.com/apc-bx600c-in-ups-price-in-india-82609
- IndiaMART refurbished OptiPlex: https://m.indiamart.com/rishabcomputers/refurbished-dell-desktop-computer.html
- Waveshare SIM7600G-H dongle, India: https://hubtronics.in/sim7600g-h-4g-dongle and https://zbotic.in/product/waveshare-sim7600g-h-4g-dongle-gnss-positioning-global-band-support/
- Evelta, Quectel EC25-E module: https://evelta.com/quectel-ec25-e-lte-category-4-module ; Quectel EC25 series (India variant, VoLTE optional): https://www.quectel.com/product/ec25.htm
- Newegg, EXVIST mPCIe-to-USB adapter with SIM and antennas: https://www.newegg.com/p/2WG-06AH-00003
- Exchange rate: https://cambridgecurrencies.com/usd-to-inr-forecast-2025-rupee-outlook/ and https://poundf.co.uk/usd-inr
- Prior research, ticket 02 (stack, memory and latency budgets): branch `research/cascade-models`, `research/cascade-models.md`
