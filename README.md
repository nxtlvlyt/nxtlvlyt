# Pushing Local AI Forward — For Intel Arc & The Entire Open-Weight Community

[![B-Line Stars](https://img.shields.io/github/stars/nxtlvlyt/b-line?style=for-the-badge&logo=github&color=0284c7&label=B-Line%20Stars)](https://github.com/nxtlvlyt/b-line)
[![Latest Release](https://img.shields.io/github/v/release/nxtlvlyt/b-line?style=for-the-badge&color=4f46e5&label=Latest)](https://github.com/nxtlvlyt/b-line/releases/latest)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-nxtlvltech-f59e0b?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/nxtlvltech)
[![X Follow](https://img.shields.io/badge/X-@nxtlvltech-111827?style=for-the-badge&logo=x&logoColor=white)](https://x.com/nxtlvltech)

Models are getting smaller, smarter, and more capable every month — and it's up to the community to push open software forward so everyone can run them locally at real-world speeds.

When I started building a **12× Intel Arc Pro B70** lab, almost everyone said *"don't buy Intel, it lacks the software."* NVIDIA didn't start with today's software ecosystem either. Intel Arc silicon is genuinely strong hardware — bridging the gap between great hardware and great software is inevitable. At the same time, my work isn't only for Intel: the **DBlaze speculative drafters** and **clean-room cross-model DeepSeek Engram grafts** we build are released openly so **NVIDIA, AMD, Intel, and Apple Silicon** users can all benefit.

---

### What I Build

- **[B-Line (`nxtlvlyt/b-line`)](https://github.com/nxtlvlyt/b-line)** — High-throughput Intel Arc Pro B70 / B65 / B60 / B50, Arc B580 (12 GB), & Panther Lake `Arc B390` inference engine (**[`v1.5.5`](https://github.com/nxtlvlyt/b-line/releases/tag/v1.5.5)**, `bline-server`, oneAPI `2026.2+`) with custom SYCL/ESIMD/XMX kernels, **`1M` `KVQSA-V3` XMX sparse attention**, clean-room cross-model **DeepSeek Engram grafts**, native **GPU & zero-VRAM CPU Vision**, `TP1`/`TP2`/`TP4` peer mailboxes, multi-slot serving (`1–16` concurrent streams), persistent Host-RAM/NVMe KV spill, and full OpenAI (`/v1/chat/completions`, `/v1/responses`) + Anthropic (`/v1/messages`) APIs.
- **[DBlaze Speculative Drafters (Cross-Platform)](https://huggingface.co/collections/nxtlvltech/dblaze-speculative-drafters-cross-platform-6b284d950f70562767078ac7)** — Zero-contamination, lossless DFlash-2 drafters trained **purely inside Intel Arc Pro B70 VRAM** (`5,600+` HF downloads), released in standard Hugging Face `safetensors` and native `llama.cpp` GGUF so any GPU or engine supporting DFlash benefits.
- **[Cross-Model DeepSeek Engram Grafts](https://huggingface.co/collections/nxtlvltech/deepseek-engram-grafts-cross-platform-6b2b101729dd552d52c47cc9)** — Tiny `~56–80 MB` clean-room Apache-2.0 bridges that graft DeepSeek's frozen `94.6 GiB` Layer-1 Engram memory table onto other open-weight models (`Cascade 3`, `Muse-Glimmer`, `B-Line Mini`, `NemoChonk`) with **`0.000%` false triggers** on shuffled controls.

---

### Verified Benchmarks on Intel Arc (`B-Line v1.5.5`)

<p align="center">
  <a href="https://github.com/nxtlvlyt/b-line/releases/tag/v1.5.5"><img src="https://raw.githubusercontent.com/nxtlvlyt/b-line/main/docs/images/nemo-b70-hero.png" alt="B-Line v1.5.5 on Intel Arc Pro B70 &amp; B60" width="100%"></a>
</p>

All B-Line `v1.4.0+` headlines follow our public **[Release & Benchmark Conditions](https://github.com/nxtlvlyt/b-line/blob/main/docs/RELEASE-CONDITIONS.md)**: real model-card sampling (`temp=1.0`, thinking ON), held-out multi-prompt suites, full vocab, copy lookup OFF, and **`FAULT_DELTA = 0`** across GPU/PCIe/IPMI checks.

| Model (Unified HF Hub) | Setup | Headline Throughput | Key Highlights |
|---|---|---|---|
| **[Tencent Hy4.1-flash](https://huggingface.co/nxtlvltech/Tencent-Hy4.1-Flash-B-Line)** *(v1.5.5: 2.2× Decode, 2.3× XMX Sparse Prefill, 96-Tensor Indexer, 1× B70/B65 64 GB RAM Hybrid)* | `1× / 2× / 3× / 4× B70`, `2× / 4× B60`, `1× B65` | **77.3 / 81.9 tok/s** *(`4× B70 INT4`)* · **75.1 tok/s** *(`3× B70 IQ3_S`)* · **48.6–70.1 tok/s** *(`2× B70/B60`)* | **`53.8` plain (`+77%`), `1,070 → 1,034 → 1,000 → 938 → 847 tok/s` (`4K–128K`, `1.90×` vs dense, `4/4` `no_think` NIAH `4K–64K`)**, `1M` ctx + GPU `DFly2.1` in `26.18 GiB/card`, **`1× B70/B65` `22.7 tok/s` in `28.8 GiB` VRAM + `14.5 GiB` RAM** (`64 GB` RAM OK!), `0`-VRAM `0.71 ms` async Engram |
| **[NVIDIA-Nemotron-Labs-Dory2.0-4B](https://huggingface.co/nxtlvltech/NVIDIA-Nemotron-Labs-Dory2.0-4B-B-Line)** *(v1.5.3: Looped Hybrid + `loop_draft` + Vision + Engram)* | `1× B70`, `B60`, `B50`, `B580`, `Panther Lake` | **78.5 / 80.3 tok/s** *(`K=4 loop_draft`)* · **150.7 / 300.8 tok/s** *(`K=1` / `C=16`)* | **`90.1%` B70 read floor (`544 GB/s`)**, `Q8_0` (`4.07 GiB`, `KL 0.00078`) & `W4_G32-Q8` (`2.69 GiB`), `256K` `int4` KV in `6.07 GiB`, opt-in **`40.15 MB` Vision Graft V3** (`48.33%` tech OCR — `82%` code, `76%` terminal, `0.45–0.78 s` GPU / `0` VRAM CPU, `0%` text delta), opt-in L1 Engram pilot (OFF by default) |
| **[Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nxtlvltech/Nemotron-Labs-Cascade-3-30B-A3B-B-Line)** *(v1.5.3: Mamba-2 + MoE + `DBlaze-V2` + Engram)* | `1× / 2× B70`, `B60`, `B50`, `B580` | **157.0 / 160.1 tok/s** *(`1× B70`, `T=1.0` / Greedy, `195.2` p90)* | **`130.3` plain (`97.7%` B70 read floor)**, `3,037 / 4,677 tok/s` 4K prefill, **`704 tok/s` `2× B70 C=16`**, 5 `imatrix` tiers down to `12 GB B580`, **`+12.5 pp` strict / `+5.0 pp` entity / `+8.3 pp` 3D-CAD** DeepSeek Engram (`+79 MiB`, `0.000%` shuffled), `39.5 MB` Vision preview |
| **[B-Line Mini (`Inkling-2-Mini 26B-A3B`)](https://huggingface.co/nxtlvltech/B-Line-Mini-Inkling-2-Mini)** *(v1.5.3: Looped Transformer + `KVQSA` + `SelfSpecLoRA` + `Vision-Q8`)* | `1× B70`, `B60`, `B50`, `B580 (12 GB)` | **77.5–81.0 / 89.6 tok/s** *(`1× B70`)* · **63.85 tok/s** *(`11.18 GiB` B580)* | **`2.68×` 128K `KVQSA`** (`45 MB`), **`31 MB` `SelfSpecLoRA`** (`8.4×` less VRAM), **LIVE `316 MiB` `Vision-Q8`** (`10.8 ms` GPU / `0` VRAM CPU), `Coda L18` Engram (`-1.84%` PPL, `0` QA regressions) |
| **[Muse-Glimmer-1.5-30B](https://huggingface.co/nxtlvltech/Muse-Glimmer-1.5-30B-B-Line)** *(QAT g256 + `KVQSA-V3` + `DBlaze-P8` + Engram)* | `1× / 2× / 4× B70`, `2× B60` | **165 / 244 / 318 tok/s** *(`T=1.0`)* · **101.7 / 418.7 tok/s** *(`1M` / `8×120K` `KVQSA`)* | **`1× B70 1M` ctx in `21.85 GiB`** (`+86%`), **`2× B70 8×120K` Host-KV `418.7 tok/s` (`+46%`)**, `2× B60` community-verified `16×131K` slots at `584 tok/s` agg, GPU & zero-VRAM CPU Vision |
| **[NemoChonk-Nano-95B-A7B](https://huggingface.co/nxtlvltech/NemoChonk-Nano-95B-A7B-B-Line)** *(GDP + `DBlaze-V2` + Engram + Vision)* | `4× B70 / 2× B70 / 2× B60` | **238.0 / 176.4 / 119.6 tok/s** *(`T=1.0`, Copy OFF)* | `C=8` `491` wall / `682` sum (`4× B70`), XMX prefill `7,128 → 5,075 tok/s`, **`1M` NIAH `4/4 PASS` at `2,013 tok/s`**, `10/10` lossless |
| **[Qwen4-35B-A3B](https://huggingface.co/collections/nxtlvltech/qwen4-and-qwen38-for-intel-arc-pro-b70-b-line-6b284d95f4db6fa5d5a64c7c)** *(INT4 + `DBlaze-FT`)* | `1× / 2× B70`, `2× B60` | **322–334 / 439–443 tok/s** *(1 user)* | **`1,122 tok/s`** across `16` concurrent users (`2× B70`), `8,259 tok/s` 8K prefill (`2× B60`), `1M` context tested |
| **[DeepSeek-V4.1-Flash](https://huggingface.co/collections/nxtlvltech/deepseek-v41-flash-for-intel-arc-pro-b70-b-line-6b284d95fa481a47713b6e48)** *(IQ / FP4)* | `4× / 6× Arc Pro B70` | `1M` context + NVMe slot reload | `~7.3 s` engine / `11.1 s` wall `1M` NVMe slot reload, custom B-Line IQ kernels *(SOTA V2 overhaul in progress)* |

---

### Open Standards & Attribution

- **Transparent Benchmarks:** Every pack ships with `SHA256SUMS` and reproduction scripts; greedy, CLI, and copy-lookup numbers are always labeled separately from model-card sampling.
- **Upstream Credit:** B-Line is an extensively modified fork of [Niluthon's Xenithium](https://github.com/Niluthon/Xenithium) (Apache-2.0); all upstream models (NVIDIA, Thinking Machines, Meta, Mistral, Qwen, DeepSeek, Tencent) and community contributors are credited in each repository.

---

### Connect

Always happy to collaborate with hardware teams, open-weight labs, and local AI builders working to make local inference faster across every platform.

- **Hugging Face:** [huggingface.co/nxtlvltech](https://huggingface.co/nxtlvltech)
- **Live Showcase:** [huggingface.co/spaces/nxtlvltech/b-line-intel-arc-showcase](https://huggingface.co/spaces/nxtlvltech/b-line-intel-arc-showcase)
- **X / Twitter:** [@nxtlvltech](https://x.com/nxtlvltech)
- **Flagship Repo:** [github.com/nxtlvlyt/b-line](https://github.com/nxtlvlyt/b-line)
