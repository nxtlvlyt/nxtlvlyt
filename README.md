# Pushing Local AI Forward — For Intel Arc & The Entire Open-Weight Community

[![B-Line Stars](https://img.shields.io/github/stars/nxtlvlyt/b-line?style=for-the-badge&logo=github&color=0284c7&label=B-Line%20Stars)](https://github.com/nxtlvlyt/b-line)
[![Latest Release](https://img.shields.io/github/v/release/nxtlvlyt/b-line?style=for-the-badge&color=4f46e5&label=Latest)](https://github.com/nxtlvlyt/b-line/releases/latest)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-nxtlvltech-f59e0b?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/nxtlvltech)
[![X Follow](https://img.shields.io/badge/X-@nxtlvltech-111827?style=for-the-badge&logo=x&logoColor=white)](https://x.com/nxtlvltech)

Models are getting smaller, smarter, and more capable every month — and it's up to the community to push open software forward so everyone can run them locally at real-world speeds.

When I started building a **12× Intel Arc Pro B70** lab, almost everyone said *"don't buy Intel, it lacks the software."* NVIDIA didn't start with today's software ecosystem either. Intel Arc silicon is genuinely strong hardware — bridging the gap between great hardware and great software is inevitable. At the same time, my work isn't only for Intel: the **DBlaze speculative drafters** we train (shipped in standard `safetensors` and native `llama.cpp` GGUF) are built to speed up local AI for **everyone** — NVIDIA, AMD, Intel, and Apple Silicon users alike.

---

### What I Build

- **[B-Line (`nxtlvlyt/b-line`)](https://github.com/nxtlvlyt/b-line)** — High-throughput Intel Arc Pro B70 / B65 / B60 & Panther Lake `Arc B390` inference engine (**[`v1.4.4`](https://github.com/nxtlvlyt/b-line/releases/tag/v1.4.4)**, `bline-server`, oneAPI `2026.2+`) with custom SYCL/ESIMD/XMX kernels (5-for-5 XMX prefill over `xe-serve` `7,128 → 5,075 tok/s` = `2.65×` at `256K`, `238.0 tok/s` `4× B70` / `176.4 tok/s` `2× B70` NemoChonk at `T=1.0`, `1M` NIAH `4/4 PASS` at `2,013 tok/s`), `TP1`/`TP2`/`TP4` fused INT8 peer mailboxes, rotated 4-bit KV (`1M` / `8× 1M` context), multi-slot serving (`1–8` concurrent users, `491` wall / `682` sum-dec `C=8` on `4× B70`), 57× prefix caching, persistent Host-RAM/NVMe KV swap, Vision (GPU & zero-VRAM CPU offload, incl. HEIC/AVIF/WebP), lossless copy lookup, and full OpenAI (`/v1/chat/completions`, `/v1/responses`) + Anthropic (`/v1/messages`) APIs.
- **[DBlaze Speculative Drafters (Cross-Platform)](https://huggingface.co/collections/nxtlvltech/dblaze-speculative-drafters-cross-platform-6b284d950f70562767078ac7)** — Zero-contamination, lossless DFlash-2 drafters trained **purely inside Intel Arc Pro B70 VRAM** (including a **2.77B full-weight unfrozen** Muse-Glimmer drafter on 8× B70 and a `48K`-trajectory **NemoChonk `DBlaze-2 V2`** drafter on 12× B70), released in standard Hugging Face `safetensors` and native `llama.cpp` GGUF (`bf16`/`q8_0`/`q4_k_m`) so any GPU or engine that supports DFlash can benefit.
- **Mixed-Precision Quantization (`bline-quant`)** — Calibrated 5-domain imatrix packs (`B22`, `A18`, `IQ4-XS`, `W4-g32`), byte-exact QAT overlays, and compact `Q8-g128` Vision packs with verified `SHA256SUMS`.

---

### Verified Benchmarks on Intel Arc Pro B70

<p align="center">
  <a href="https://github.com/nxtlvlyt/b-line/releases/tag/v1.4.4"><img src="https://raw.githubusercontent.com/nxtlvlyt/b-line/main/docs/images/nemo-b70-hero.png" alt="NemoChonk-Nano-95B-A7B v1.4.4 on Intel Arc Pro B70 &amp; B60" width="100%"></a>
</p>

All B-Line `v1.4.0+` headlines follow our public **[Release & Benchmark Conditions](https://github.com/nxtlvlyt/b-line/blob/main/docs/RELEASE-CONDITIONS.md)**: real model-card sampling (`temp=1.0`, thinking ON), held-out multi-prompt suites, full vocab, copy lookup OFF, and **`FAULT_DELTA = 0`** across GPU/PCIe/IPMI checks.

| Model | Setup | Headline Throughput | Key Highlights |
|---|---|---|---|
| **[NemoChonk-Nano-95B-A7B](https://huggingface.co/collections/nxtlvltech/nemochonk-nano-95b-a7b-for-intel-arc-pro-b70-b-line-6b2886f36e1c007798e54508)** *(v1.4.4: Zero-Flag `bline-server` + `DBlaze-2 V2`)* | 4× B70 / 2× B70 / 2× B60\* | **238.0 / 176.4 / 119.6 tok/s** *(`T=1.0, p=0.95`, Copy OFF)* | Beats `xe-serve` `172.2` peak OOTB on `2× B70`; greedy `264.2 / 186.2–187.0 (195.2 med) / 126.3` (separate); `C=8` `491` wall / `682` sum (`4× B70`, `708` greedy) & `388` wall / `526` sum (`2× B70`, `402` greedy); 5-for-5 XMX prefill `7,128 → 5,075` (`2.65×` `xe-serve`); **`1M` NIAH `4/4 PASS` at `2,013 tok/s`**; `2× B60` `4K` `4,450` / `128K` `3,596`; `1× B70` `4K` `1,344` (`5.44×`) & `61.9` Plain; `10/10` lossless |
| **[Muse-Glimmer-1.5-30B](https://huggingface.co/collections/nxtlvltech/muse-glimmer-15-30b-for-intel-arc-pro-b70-b-line-6b280d38faec90e5a11d77ab)** *(QAT g256 + DBlaze)* | 1× / 2× / 4× Arc Pro B70 | **165 / 244 / 318 tok/s** *(model-card `temp=1.0`)* | **303 / 399 tok/s** HTTP greedy (`2×`/`4×`), `8× 1M` ctx (`--kv int4`), GPU & zero-VRAM CPU Vision, 57× prefix cache, 111 ms RAM KV restore |
| **[Qwen4-35B-A3B](https://huggingface.co/collections/nxtlvltech/qwen4-and-qwen38-for-intel-arc-pro-b70-b-line-6b284d95f4db6fa5d5a64c7c)** *(INT4 + DFlash-2 / DBlaze-FT)* | 1× / 2× Arc Pro B70 | **322–334 / 439–443 tok/s** *(1 user)* | **1,122 tok/s** across 16 concurrent users (`2× B70`), `1M` context tested, `1,500+` Qwen4 HF downloads (`1,700+` total across repos) |
| **Qwen3.8-Flash-Next** *(Sparse QSA + DFlash-2)* | 4× Arc Pro B70 | Production 64-slot serving *(no published tok/s table yet)* | Multi-card peer fabric + NVMe Tier-2 KV spill |
| **[DeepSeek-V4.1-Flash](https://huggingface.co/collections/nxtlvltech/deepseek-v41-flash-for-intel-arc-pro-b70-b-line-6b284d95fa481a47713b6e48)** *(IQ / FP4)* | 6× Arc Pro B70 | `1M` context + NVMe slot reload | `~7.3 s` engine / `11.1 s` wall `1M` NVMe slot reload, custom B-Line IQ kernels |

*\*`2× B60` Mixed Pack (`41.38 GiB`, `KL 0.0568`) verified on `2× B70` with `batch=1024` (`21.95 GiB/card` 4K prefill, `22.03 GiB/card` 128K prefill; auto `fit_batch` enforces the `0.5 GiB` reserve `<= 22.8 GiB/card` on 24 GB B60).*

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
