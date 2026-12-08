---
title: "What fits and what does it cost: Jetson Orin Nano Super 8GB vs an RTX 4060 8GB mini-PC?"
labels: [wayfinder:research]
parent: ../map.md
status: closed
assignee:
blocked_by: []
---

# What fits and what does it cost: Jetson Orin Nano Super 8GB vs an RTX 4060 8GB mini-PC?

## Question

For each platform: memory budget actually usable by models, software support (JetPack/CUDA versions for llama.cpp, TensorRT, ONNX), modem connectivity (USB/M.2), power and thermals for always-on use, and full bill of materials in India (device, storage, modem, antenna, PSU). Target ceiling about $500.

## Resolution

**Primary: x86 micro-ATX box with a used RTX 3060 12GB (~₹51–74k, ~$550–795); budget: same box with used 3060 / 3050 8GB / 2060 SUPER and used CPU/board/RAM (~₹38–59k, ~$410–640, typical ~$515).** The 3060 matches 4060-class speed (2,408 tok/s prefill, 77 tok/s decode on 7B, measured), est. 0.45–0.75 s to first audio. Spec the GPU as "NVIDIA Turing or newer, ≥8 GB, ≥ RTX 3060-class prefill". Jetson Orin Nano Super lost its price edge (now $399 / ₹54,999; full build ~$720–820), still misses latency with a 4B LLM, has ~6.5–6.9 GB usable, llama.cpp allocation bugs on JetPack 7.2, and USB-only modem. Rejected: Mac mini M4 (no CUDA for NeMo STT), Pi 5 + Hailo-10H, Arc B580, AMD 8GB, NPU mini-PCs, Orin NX 16GB, OEM SFF PCs. Proposed ceiling: ~$650 (₹60k), $500 only as a used-parts target. Indian GPU/RAM prices are spiked; requote before buying. All latency figures are estimates.

Findings: branch [`research/hardware-options`](https://github.com/ShrivasNadiger/learning_claude/blob/research/hardware-options/research/hardware-options.md) → `research/hardware-options.md`
