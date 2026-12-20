# Pushing Local AI Forward — For Intel Arc & The Entire Open-Weight Community

[![B-Line Stars](https://img.shields.io/github/stars/nxtlvlyt/b-line?style=for-the-badge&logo=github&color=0284c7&label=B-Line%20Stars)](https://github.com/nxtlvlyt/b-line)
[![Latest Release](https://img.shields.io/github/v/release/nxtlvlyt/b-line?style=for-the-badge&color=4f46e5&label=Latest)](https://github.com/nxtlvlyt/b-line/releases/latest)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-nxtlvltech-f59e0b?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/nxtlvltech)
[![X Follow](https://img.shields.io/badge/X-@nxtlvltech-111827?style=for-the-badge&logo=x&logoColor=white)](https://x.com/nxtlvltech)

Models are getting smaller, smarter, and more capable every month — and it's up to the community to push open software forward so everyone can run them locally at real-world speeds.

When I started building a **12× Intel Arc Pro B70** lab, almost everyone said *"don't buy Intel, it lacks the software."* NVIDIA didn't start with today's software ecosystem either. Intel Arc silicon is genuinely strong hardware — bridging the gap between great hardware and great software is inevitable. At the same time, my work isn't only for Intel: the **DBlaze speculative drafters** we train (shipped in standard `safetensors` and native `llama.cpp` GGUF) are built to speed up local AI for **everyone** — NVIDIA, AMD, Intel, and Apple Silicon users alike.

---

### What I Build

- **[B-Line (`nxtlvlyt/b-line`)](https://github.com/nxtlvlyt/b-line)** — High-throughput Intel Arc Pro B70 / B65 / B60 inference engine with custom SYCL/ESIMD/XMX kernels, `TP1`/`TP2`/`TP4` fused INT8 peer mailboxes, rotated 4-bit KV (`8× 1M` context), multi-slot serving (`1–8` concurrent users), 57× prefix caching, Host-RAM/NVMe KV swap, Vision (GPU & zero-VRAM CPU offload), and lossless copy lookup.
- **[DBlaze Speculative Drafters (Cross-Platform)](https://huggingface.co/collections/nxtlvltech/dblaze-speculative-drafters-cross-platform-6b284d950f70562767078ac7)** — Zero-contamination, lossless DFlash-2 drafters trained **purely inside Intel Arc Pro B70 VRAM** (including a **2.77B full-weight unfrozen** Muse-Glimmer drafter on 8× B70), released in standard Hugging Face `safetensors` and native `llama.cpp` GGUF (`bf16`/`q8_0`) so any GPU or engine that supports DFlash can benefit.
- **Mixed-Precision Quantization (`bline-quant`)** — Calibrated 5-domain imatrix packs (`B22`, `A18`, `IQ4-XS`, `W4-g32`), byte-exact QAT overlays, and compact `Q8-g128` Vision packs with verified `SHA256SUMS`.

---

### Verified Benchmarks on Intel Arc Pro B70

All B-Line `v1.4.0+` headlines follow our public **[Release & Benchmark Conditions](https://github.com/nxtlvlyt/b-line/blob/main/docs/RELEASE-CONDITIONS.md)**: real model-card sampling (`temp=1.0` for Muse, thinking ON), median across held-out multi-prompt suites, full vocab, copy lookup OFF, and **`FAULT_DELTA = 0`** across GPU/PCIe/IPMI checks.

| Model | Setup | Headline Throughput | Key Highlights |
|---|---|---|---|
| **[Muse-Glimmer-1.5-30B](https://huggingface.co/collections/nxtlvltech/muse-glimmer-15-30b-for-intel-arc-pro-b70-b-line-6b280d38faec90e5a11d77ab)** *(QAT g256 + DBlaze)* | 1× / 2× / 4× Arc Pro B70 | **165 / 244 / 318 tok/s** *(model-card `temp=1.0`)* | **303 / 399 tok/s** HTTP greedy (`2×`/`4×`), `8× 1M` ctx (`--kv int4`), GPU & zero-VRAM CPU Vision, 57× prefix cache, 111 ms RAM KV restore |
| **[Qwen4-35B-A3B](https://huggingface.co/collections/nxtlvltech/qwen4-and-qwen38-for-intel-arc-pro-b70-b-line-6b284d95f4db6fa5d5a64c7c)** *(INT4 + DFlash-2 / DBlaze-FT)* | 1× / 2× Arc Pro B70 | **322–334 / 439–443 tok/s** *(1 user)* | **1,122 tok/s** across 16 concurrent users (`2× B70`), `1M` context tested, `1,500+` Qwen4 HF downloads (`1,700+` total across repos) |
| **Qwen3.8-Flash-Next** *(Sparse QSA + DFlash-2)* | 4× Arc Pro B70 | Production 64-slot serving *(no published tok/s table yet)* | Multi-card peer fabric + NVMe Tier-2 KV spill |
| **[DeepSeek-V4.1-Flash](https://huggingface.co/collections/nxtlvltech/deepseek-v41-flash-for-intel-arc-pro-b70-b-line-6b284d95fa481a47713b6e48)** *(IQ / FP4)* | 6× Arc Pro B70 | `1M` context + NVMe slot reload | `~7.3 s` engine / `11.1 s` wall `1M` NVMe slot reload, custom B-Line IQ kernels |
| **Mistral NemoChonk-95B-A7B** *(In Progress)* | 1× / 2× / 4× Arc Pro B70 | Preview live (`66 tok/s` baseline) | Full SOTA `TP2/TP4`, `ReLU²` scan, MTP & multi-slot upgrade underway |

---

### Open Standards & Attribution

- **Transparent Benchmarks:** Every pack ships with `SHA256SUMS` and reproduction scripts; greedy, CLI, and copy-lookup numbers are always labeled separately from model-card sampling.
- **Upstream Credit:** B-Line is an extensively modified fork of [Niluthon's Xenithium](https://github.com/Niluthon/Xenithium) (Apache-2.0); all upstream models (Meta, Qwen, DeepSeek, Mistral) and community contributors (`#57`, `#71`, etc.) are credited in each repository.

---

### Connect

Always happy to collaborate with hardware teams, open-weight labs, and local AI builders working to make local inference faster across every platform.

- **Hugging Face:** [huggingface.co/nxtlvltech](https://huggingface.co/nxtlvltech)
- **X / Twitter:** [@nxtlvltech](https://x.com/nxtlvltech)
- **Flagship Repo:** [github.com/nxtlvlyt/b-line](https://github.com/nxtlvlyt/b-line)
