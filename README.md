## Đạt Kurai (`DatKurai`)

**Freelance Software Developer & AI Systems Engineer** · Java, ColdFusion/Lucee, JS/Node.js, Python, C++ · AMD ROCm/HIP & Linux

[GitHub (`@tuandat3019`)](https://github.com/tuandat3019) · [Hugging Face (`DatKurai`)](https://huggingface.co/DatKurai) · [Facebook (`datkurai`)](https://facebook.com/datkurai) · [Email](mailto:tuandat3019@gmail.com) · Vietnam

I'm **Đạt Kurai** (also known as **`DatKurai`**) — a freelance software developer and AI systems engineer. I build full-stack web apps, backend services, and automation tooling across **Java**, **ColdFusion / Lucee**, **JavaScript / Node.js**, **Python**, and **C++**, while also working deep in the stack on AMD ROCm/HIP LLM inference optimization (`gfx906`, `gfx1030`, `gfx1032`), speculative multi-GPU pipelines, MoE quantization, and Linux kernel driver recovery. Every optimization is benchmarked on real silicon — dead ends documented alongside the wins.

---

### Open-Source Contributions — [`Niko1221/Strata`](https://github.com/Niko1221/Strata)

Active contributor to **Strata**, an open-source C++/CUDA/HIP inference engine for running large MoE models on consumer hardware.

| PR | Status | Summary |
|---|---|---|
| [#8124](https://github.com/Niko1221/Strata/pull/8124) | Open (R&D) | **Overlapped Speculative Pipeline (`--pipeline-windows 2`)**: 2-parity GPU hand-off, dedicated async Stage-1 worker thread, warm-graph PLE gather overlap, and automatic non-P2P Stage-0 MTP — lifting 2-GPU non-P2P decode from `66.23 t/s` (sequential) / `87.6–87.9 t/s` (host-synced) to **`94.35–95.40 t/s`** (`95.10 t/s` clean peak). |
| [#1184](https://github.com/Niko1221/Strata/pull/1184) | Shipped `v0.1.45` (`main`, co-authored) | **AMD HIP multi-GPU & resident RAM**: added `STRATA_PRIMARY_DEVICE` ordinal selection, helper-GPU caching alongside resident RAM mode, and `gfx1032` build target support. |
| [#1573](https://github.com/Niko1221/Strata/pull/1573) | Shipped `v0.1.42` | **Memory-safe session snapshots (`--session-save-reclaim`)**: reclaims retained K/V, parked conversations, and unpinned checkpoints before retrying SAVE admission under tight host RAM. |
| [#1224](https://github.com/Niko1221/Strata/pull/1224) / [#1730](https://github.com/Niko1221/Strata/pull/1730) | Community patches | Windows AMD GPU telemetry via **ADLX** (load, VRAM, temp, power; community-validated on RX 7900 XTX/XT) and experimental **Windows `gfx906` / HIP 5.7** build enablement. |

Also contributed 5 merged PRs to the [**PresideCMS** (Lucee / ColdFusion)](https://github.com/pixl8/Preside-CMS) open-source ecosystem ([Preside-CMS #706](https://github.com/pixl8/Preside-CMS/pull/706), [#707](https://github.com/pixl8/Preside-CMS/pull/707), [#708](https://github.com/pixl8/Preside-CMS/pull/708), [preside-ext-elasticsearch #10](https://github.com/pixl8/preside-ext-elasticsearch/pull/10), [Preside-Documentation #19](https://github.com/pixl8/Preside-Documentation/pull/19)).

---

### Featured Projects

| Repository | Stack | Highlights |
|---|---|---|
| [**Strata-SpecPipe**](https://github.com/tuandat3019/Strata-SpecPipe) | `C++` · `HIP` | Overlapped Speculative Pipeline (`--spec-pipe`) R&D fork of Strata for asymmetric & non-P2P multi-GPU rigs. Includes a heterogeneous **wave64 (`gfx906`) + wave32 (`gfx1030`) COv5 fatbin** build on HIP 5.7, `STRATA_Q4_OPT`, and HIP bit-plane LM head (**`95.10 t/s`** peak on MI50/Pro VII + RX 6800). |
| [**rdna2-llamacpp-optimizations**](https://github.com/tuandat3019/rdna2-llamacpp-optimizations) | `C++` · `ROCm` | Measured `llama.cpp` & Strata optimizations for AMD RDNA2 on Windows + ROCm: native `q4_0` KV FlashAttention, MTP + `ngram-mod` tuning (**`117.07 t/s` @ 8K** single RX 6800; **`+57%` @ 128K** dual-GPU), and `STRATA_HIP_PROMPT_F16=1` (**`2×` prompt speed**, `294 → 647 tok/s`). |
| [**comfyui-mi50-windows**](https://github.com/tuandat3019/comfyui-mi50-windows) | `Python` · `HIP 5.7` · `ZLUDA` | Experimental ComfyUI runtime and reproducible profiles enabling **Z-Image GGUF** (`1024×1024` in `92.6 s`) and **TRELLIS.2 textured 3D** (`1024` pipeline, `96.8K` triangles) on AMD Instinct MI50 (`gfx906`) under Windows. |
| [**lenovo-thinkpad-gemini-lake-driver-recovery**](https://github.com/tuandat3019/lenovo-thinkpad-gemini-lake-driver-recovery) | `Python` · `C` · `DKMS` | Linux kernel `7.0` driver & firmware recovery for a pre-production Intel Gemini Lake ThinkPad: restores removed **Intel Wireless-AC 9560 A-step** (`iwlwifi` firmware repackager + DKMS), patched `btintel` Bluetooth, and out-of-tree **Intel GNA (`8086:3190`)** accelerator driver. |

---

### Model Releases — [Hugging Face (`DatKurai`)](https://huggingface.co/DatKurai)

**110K+ total downloads** across Strata-ready quantized & expert-pruned Qwen3.8-Flash-Next MoE GGUF releases published under **`DatKurai`**:

- [**Qwen3.8-Flash-Next-GSQ-RCO-Coder-Uncen-IQ1_M-GGUF**](https://huggingface.co/DatKurai/Qwen3.8-Flash-Next-GSQ-RCO-Coder-Uncen-IQ1_M-GGUF) — `IQ1_M` coding-focused MoE GGUF (`73K+` downloads)
- [**Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-Uncen-IQ1-332Exp-GGUF**](https://huggingface.co/DatKurai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-Uncen-IQ1-332Exp-GGUF) — expert-pruned `512 → 332` experts/layer MoE GGUF (`36K+` downloads)

---

### Technical Stack & Lab

- **Software & Web:** `Java`, `ColdFusion / CFML (Lucee · PresideCMS)`, `JavaScript`, `Node.js`, `Python`, `C++`, `REST APIs`, `Elasticsearch`
- **AI / GPU & Systems:** `HIP / ROCm`, `CUDA`, `ZLUDA`, `Linux Kernel / DKMS`, `CMake`, `PowerShell`
- **Focus:** Full-stack & backend development, multi-GPU speculative decoding, FlashAttention & KV quantization, MoE expert pruning/caching, Windows/Linux AI pipelines
- **Hardware Testbed:** AMD Radeon RX 6800 (`gfx1030`) · AMD Radeon Pro VII / Instinct MI50 (`gfx906`) · Windows 11 + Ubuntu Linux

---

### Availability & Contact

Available for **freelance development & technical consulting** on:
- **Full-stack & backend development** — web platforms, enterprise CMS/APIs, automation & CLI tooling in **Java**, **ColdFusion / Lucee**, **JavaScript / Node.js**, **Python**, and **C++**
- **LLM inference optimization** — AMD ROCm/HIP (`gfx906`/`gfx1030`/`gfx1032`), multi-GPU speculative pipelines, KV/FlashAttention tuning, and low-bit MoE quantization/pruning
- **Local AI deployment** — reproducible Windows/Linux inference & ComfyUI/3D pipelines on consumer/workstation GPUs
- **Linux hardware bring-up** — kernel/DKMS driver patching and firmware recovery

Reach out via **[tuandat3019@gmail.com](mailto:tuandat3019@gmail.com)** or **[Facebook (`datkurai`)](https://facebook.com/datkurai)**.
