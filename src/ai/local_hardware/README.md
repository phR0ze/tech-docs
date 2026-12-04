# Local Hardware <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

A buying guide for a compact box to run LLMs privately at home. It explains why `128GB` of unified
memory is the right target, recommends an AMD Strix Halo mini PC running NixOS as the budget pick,
and compares it with the faster Mac Studio M5 Max.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Why unified memory](#why-unified-memory)
  - [Sizing rules of thumb](#sizing-rules-of-thumb)
  - [Caveats](#caveats)
- [Why 128GB](#why-128gb)
  - [Popular models and their sizes](#popular-models-and-their-sizes)
  - [What 64GB can and cannot run](#what-64gb-can-and-cannot-run)
  - [How long 128GB will last](#how-long-128gb-will-last)
- [Recommendation](#recommendation)
- [Strix Halo](#strix-halo)
  - [Systems to buy](#systems-to-buy)
  - [NixOS setup](#nixos-setup)
    - [Hardware profile and kernel](#hardware-profile-and-kernel)
    - [BIOS](#bios)
    - [GPU memory](#gpu-memory)
    - [llama.cpp](#llamacpp)
    - [Ollama](#ollama)
    - [Vulkan vs ROCm](#vulkan-vs-rocm)
    - [Verification status](#verification-status)
- [Mac Studio M5 Max](#mac-studio-m5-max)
- [Benchmarks](#benchmarks)
- [Not Worth It](#not-worth-it)

## Overview

### Why unified memory
LLM inference is limited by two numbers:

* ***Memory capacity*** — decides which models fit at all. The weights, plus the KV cache for the
  context window, must sit in memory the GPU can reach
* ***Memory bandwidth*** — decides how fast tokens come out. Each generated token reads every
  *active* weight once, so decode speed is roughly `bandwidth / bytes of active weights`

A consumer GPU tops out at `32GB` of VRAM (RTX 5090). The machines on this page use ***unified
memory***: one large LPDDR5X pool shared by the CPU and GPU. That trades bandwidth for capacity,
letting a small, quiet, low-power box hold `128GB` of model weights.

***Mixture-of-Experts (MoE)*** models suit these machines best. `gpt-oss-120b` needs ~`65GB` to
hold, but only ~5B parameters are active per token, so it decodes quickly even on modest bandwidth.

### Sizing rules of thumb
* At 4-bit quantization a model needs about `0.55`–`0.6 GB` per billion parameters; 8-bit needs
  about twice that. Leave `8`–`10GB` on top for the KV cache and the OS
* Not all unified memory goes to the GPU by default. macOS reserves part of it, and Linux limits
  the iGPU's GTT pool unless raised (see [GPU memory](#gpu-memory))
* ***Prefill*** (reading the prompt) is compute-bound; ***decode*** (writing the answer) is
  bandwidth-bound. Coding agents with long prompts stress prefill, chat stresses decode

### Caveats
* **DRAM prices** — LPDDR5X prices climbed sharply through 2026. A 128GB Strix Halo box was about
  `$2,000` at launch and is about `$3,500` now. Every price here is a December 2026 snapshot
* Benchmarks vary with runtime, quantization, context depth and build date. Ranges are given where
  sources disagree, and none were measured by this page
* The model-growth outlook below is an estimate from a few data points, not a forecast

## Why 128GB

### Popular models and their sizes
The most popular local models right now are Qwen-based, many of them ***abliterated*** (refusals
removed; see [Abliterated](../providers/abliterated/README.md)). Hugging Face 30-day downloads and
real GGUF file sizes, December 2026:

| Model                    | Example repo                                              | Downloads   | 4-bit             | 8-bit      | Needs       |
| ------------------------ | --------------------------------------------------------- | ----------- | ----------------- | ---------- | ----------- |
| Qwen3.8-27B (dense)      | `huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF`           | 4.65M       | `16 GiB`          | `27 GiB`   | `64GB`      |
| Qwen3.8-Flash-Next (MoE) | `huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF` | 4.1M + 1.3M | `~87 GiB`         | `~175 GiB` | **`128GB`** |
| Qwen3.6-35B-A3B (MoE)    | `huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF`   | 2.19M       | `20 GiB`          | `35 GiB`   | `64GB`      |
| gpt-oss-120b (MoE)       | `mradermacher/gpt-oss-120b-abliterated-i1-GGUF`           | 111K        | `~60 GiB` (MXFP4) | —          | **`128GB`** |
| GLM-5.3-Flash (320B MoE) | `huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF`         | 144K        | `>128 GiB`        | —          | `256GB`     |
| DeepSeek V4 Flash (MoE)  | `huihui-ai/Huihui-DeepSeek-V4-Flash-abliterated-ds4-GGUF` | 860K        | `153 GiB`         | —          | `256GB`     |

* `huihui-ai` publishes plain abliterations of the official models and is the most trusted source.
  "Heretic" builds (an automated abliteration method) are about as popular; heavily merged builds
  with long marketing names are harder to judge
* Likes are a better popularity signal than downloads; some repos show inflated download counts
  with almost no likes

### What 64GB can and cannot run
macOS lets the GPU use about `52GB` of a `64GB` machine by default (raise it with
`sudo sysctl iogpu.wired_limit_mb=57344`). In practice, model files must stay under ~`45GB`.

* **Fits well** — Qwen3.8-27B and Qwen3.6-35B-A3B at 8-bit, Gemma 4 31B and 26B-A4B,
  GLM-4.7-Flash, gpt-oss-20b. The ~30B class has stayed about the same size for two years because
  it targets 24–32GB gaming GPUs, so `64GB` will keep running it for years
* **Does not fit** — the whole 80–120B tier: `gpt-oss-120b`, Qwen3.8-Flash-Next (even 3-bit is
  `78 GiB`), Llama 4 Scout, Mistral Small 4, Qwen3.5-122B

`128GB` costs roughly `$800`–`$1,300` more than `64GB`, unified memory cannot be upgraded later,
and it unlocks the second most popular model family. `64GB` only makes sense on a tight budget
for 27–35B models alone.

### How long 128GB will last
The mid-size "Flash" tier has roughly doubled each year: Qwen3-Next 80B was ~`45GB` at 4-bit in
late 2025, Qwen3.8-Flash-Next is ~`87GB` today, and DeepSeek V4 Flash (`153 GiB`) already needs
`256GB`. If that continues, the typical Flash model passes `128GB` at 4-bit around **late 2027 to
2028**.

Forces that may slow it down:
* Most downloads come from small machines, so labs keep shipping a strong ~30B model that keeps
  improving (today's 27B rivals last year's 120B)
* Expensive memory pushes labs to keep a "fits in 128GB" variant (gpt-oss-120b, Air, Flash)
* Better quantization (MXFP4, NVFP4, newer GGUF schemes) shrinks models 10–20% each round

Plan on `128GB` staying the useful ceiling through ~2028. Buying `256GB` now costs 3x as much for
headroom that newer, cheaper hardware will cover by the time it is needed.

## Recommendation
Buy a ***128GB Strix Halo mini PC*** and run NixOS on it. Choose the Mac Studio M5 Max instead
only if speed matters more than cost and Linux.

|                        | Strix Halo (Ryzen AI Max+ 395)               | Mac Studio M5 Max                              |
| ---------------------- | -------------------------------------------- | ---------------------------------------------- |
| Price (128GB)          | `$3,300`–`$3,650`                            | `~$5,100` (512GB SSD)                          |
| Bandwidth              | `256 GB/s`                                   | `614 GB/s`                                     |
| `gpt-oss-120b` decode  | `~45`–`53 tok/s`                             | `~76`–`88 tok/s`                               |
| `gpt-oss-120b` prefill | `~685 tok/s` (0K), `~360` (32K)              | much faster (not measured on the same harness) |
| Decode tok/s per `$1K` | `~14`–`15`                                   | `~16`                                          |
| OS                     | Linux (NixOS), Windows                       | macOS only                                     |
| Storage                | Standard M.2, upgradeable                    | Apple SSD, expensive upgrades                  |
| Runtimes               | llama.cpp (Vulkan / ROCm), Ollama, LM Studio | MLX, LM Studio, Ollama                         |

Per dollar the two are nearly tied: the Mac is ~1.6x faster for ~1.5x the price. Strix Halo wins
on upfront cost, Linux and upgradeable storage. The Mac wins on speed, especially prefill for long
agentic prompts, and on noise and finish.

## Strix Halo
AMD ***Ryzen AI Max+ 395*** pairs 16 Zen 5 cores with a 40-CU RDNA 3.5 iGPU (`gfx1151`) on a
256-bit LPDDR5X-8000 bus. It is x86, runs mainline Linux and is the cheapest route to `128GB` of
GPU-addressable memory. Every vendor's box uses the same chip, so pick on price, stock, warranty,
cooling and ports.

### Systems to buy
December 2026 prices for `128GB` configurations:

| System                                                     | Price                     | Notes                                                    |
| ---------------------------------------------------------- | ------------------------- | -------------------------------------------------------- |
| [ACEMAGIC M1A PRO+](https://acemagic.com/products/m1a-395) | `$3,299` (2TB)            | Lowest price found, with an Amazon coupon                |
| [Framework Desktop](https://frame.work/desktop)            | `$3,449` (no SSD or OS)   | Best Linux support and build quality; often out of stock |
| GMKtec EVO-X2                                              | `$3,499`–`$3,649` (1–2TB) | Widely available, popular in the community               |
| Bosgame M5                                                 | `~$3,599` (2TB)           |                                                          |
| AMD Ryzen AI Halo                                          | `~$4,000`                 | AMD's developer box; no speed advantage                  |

Several listings carried Black Friday / Cyber Monday coupons that may have ended; check live
prices.

### NixOS setup
Every option and package below was checked against nixpkgs `nixos-unstable` (December 2026): the
example configuration evaluates, all packages are in the binary cache, and the ROCm builds include
the Strix Halo GPU target (`gfx1151`). See [Verification status](#verification-status) for what
has and has not been proven on real hardware.

#### Hardware profile and kernel
[nixos-hardware](https://github.com/NixOS/nixos-hardware) ships a Framework Desktop profile that
also suits other Strix Halo boxes. It recommends kernel `6.15` or newer; nixpkgs
`linuxPackages_latest` is `7.3`.

```nix
# flake inputs: nixos-hardware.url = "github:NixOS/nixos-hardware";
imports = [ nixos-hardware.nixosModules.framework-desktop-amd-ai-max-300-series ];

boot.kernelPackages = pkgs.linuxPackages_latest;
hardware.enableRedistributableFirmware = true;
hardware.graphics.enable = true;
services.fwupd.enable = true;   # BIOS / EC updates via `fwupdmgr update`
```

Firmware: AMD recalled `linux-firmware` `20251125` for ROCm crashes on Strix Halo. Current nixpkgs
ships `20261124`, so this only matters on an old pinned nixpkgs.

#### BIOS
* Set the dedicated GPU memory (UMA frame buffer) to its **minimum** (`512MB`–`2GB`). The GPU uses
  system RAM through the GTT pool instead, which is far larger and set by the kernel parameter
  below. A large BIOS carve-out permanently takes that RAM away from the OS
* GMKtec EVO-X2: BIOS `1.12` has a 2GB minimum and `1.11` allows 1GB; avoid BIOS `1.05`

#### GPU memory
By default the kernel gives the iGPU only about half of RAM as GTT. Raise it with
`ttm.pages_limit` (in 4 KiB pages). `amdgpu.gttsize`, used by older guides, is deprecated upstream;
the driver now sizes GTT from `ttm.pages_limit`.

```nix
boot.kernelParams = [
  "ttm.pages_limit=30146560"      # ~115 GiB for the GPU, ~13 GiB left for the OS
  "ttm.page_pool_size=30146560"   # optional: pre-sized page pool, used by some guides
  # "amd_iommu=off"               # optional: ~5% faster llama.cpp, but crashes vLLM/HIP
];
```

`30146560` is the one value verified end to end in the guides (`~115 GiB` of GTT, read back from
sysfs). Guides go as high as `32505856` (`~124 GiB`); stay at or below that so the OS keeps room.

Verify after a reboot:

```bash
cat /sys/module/ttm/parameters/pages_limit
cat /sys/class/drm/card*/device/mem_info_gtt_total    # bytes, expect ~123000000000
sudo dmesg | rg -i 'GTT memory ready'
```

Tools such as `llama-cli --list-devices` sometimes misreport the total; load a large model to
confirm.

#### llama.cpp
llama.cpp is the most reliable runtime on Strix Halo. `services.llama-cpp` runs `llama-server`
(OpenAI-compatible API) and turns every key in `settings` into a command-line flag:

```nix
services.llama-cpp = {
  enable = true;
  package = pkgs.llama-cpp-vulkan;   # or pkgs.llama-cpp-rocm
  settings = {
    host = "127.0.0.1";
    port = 8080;
    hf-repo = "huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF";  # downloaded on first start
    hf-file = "Huihui-Qwen3.8-27B-abliterated-Q8_0.gguf";
    # model = "/var/lib/models/model.gguf";                     # or a local file instead
    n-gpu-layers = 999;
    flash-attn = "on";
    ctx-size = 32768;
    no-mmap = true;
  };
};
```

This produces
`llama-server --ctx-size 32768 --flash-attn on --hf-file ... --hf-repo ... --host 127.0.0.1 --n-gpu-layers 999 --no-mmap --port 8080`.

* The older `host`, `port`, `model` and `extraFlags` options were moved into or replaced by
  `settings`; `extraFlags` now fails evaluation
* The service runs as a hardened dynamic user. `hf-repo` / `hf-file` download into its cache
  directory. A
  local `model` must be world-readable and outside `/home` (e.g. `/var/lib/models`)
* No extra groups are needed: udev makes `/dev/dri/renderD*` and `/dev/kfd` world-accessible

#### Ollama
Ollama is easier for pulling and switching models, but reported at or below llama.cpp speed:

```nix
services.ollama = {
  enable = true;
  package = pkgs.ollama-vulkan;   # or pkgs.ollama-rocm
};
```

The `acceleration` option has been removed; the backend is chosen by `package`. `rocmOverrideGfx`
is not needed because nixpkgs ROCm targets `gfx1151` natively.

#### Vulkan vs ROCm
* **Vulkan (RADV)** — the default. Most stable, no extra stack, and usually fastest for decode. On a
  NixOS Strix Halo box, `llama-cpp-vulkan` ran Qwen3.6-35B-A3B Q8_0 at `~53 tok/s` versus `~46` on
  ROCm
* **ROCm** — nixpkgs ships ROCm `7.2.4`. It can win on long-context prefill, but results vary by
  version. Try it only after Vulkan works
* Always enable flash attention

#### Verification status
**Checked**
* The example configuration (hardware profile, kernel params, `services.llama-cpp`,
  `services.ollama`) evaluates on current `nixos-unstable`
* `llama-cpp-vulkan`, `llama-cpp-rocm`, `ollama-vulkan` and `ollama-rocm` are in the binary cache,
  so nothing builds from source
* The Vulkan build has `GGML_VULKAN` on; the ROCm build targets `gfx1151`
* nixpkgs llama.cpp on Vulkan runs a 35B MoE at `~53 tok/s` on a NixOS Strix Halo box (community
  report)
* `ttm.pages_limit=30146560` yields `~115 GiB` of GTT and `gpt-oss-120b` at `~49 tok/s` (ROCm), on
  Ubuntu with the same kernel mechanism

**Not proven**
* No published NixOS report combines the raised GTT limit with a `~65GB`+ model. Each piece is
  verified separately; the combination is expected to work but is untested here
* Expect to tune `ttm.pages_limit` and to retry Vulkan vs ROCm on your own box
* One user saw random freezes on a Strix Halo box with the MediaTek MT7925 Wi-Fi card; wired
  Ethernet avoided it

## Mac Studio M5 Max
The fastest single-user `128GB` box and the comparison point for Strix Halo.

* `128GB` requires the 40-core GPU, which brings `614 GB/s` of bandwidth
* About `$5,099` with the base 512GB SSD, `$5,899` with 2TB
* `gpt-oss-120b` decodes at `~88 tok/s` with MLX and `~76 tok/s` with Ollama, dropping to `~65`
  at 32K context
* Run [LM Studio](https://lmstudio.ai), [Ollama](https://ollama.com) or
  [MLX](https://github.com/ml-explore/mlx); raise the GPU limit with `iogpu.wired_limit_mb`
* Thunderbolt 5 supports RDMA clustering with [exo](https://github.com/exo-explore/exo) if more
  memory is ever needed
* macOS only, no NixOS, and storage upgrades are expensive

## Benchmarks
`gpt-oss-120b` (MXFP4, ~65GB) at short context unless noted. Third-party figures.

| Machine                          | Decode     | Prefill                       | Notes                                  |
| -------------------------------- | ---------- | ----------------------------- | -------------------------------------- |
| Mac Studio M5 Max 40-core, 128GB | `~76`–`88` | —                             | MLX high end, Ollama low end           |
| DGX Spark (GB10)                 | `~60`      | `~1,870` (0K), `~1,380` (32K) | llama.cpp                              |
| Strix Halo (395)                 | `~45`–`53` | `~685` (0K), `~360` (32K)     | llama.cpp; Vulkan decode, ROCm prefill |

## Not Worth It
Other machines researched that are not worth buying for this use at December 2026 prices:

* **NVIDIA DGX Spark / GB10 boxes** (`$5,999`–`$6,950`) — slower decode than the Mac for more
  money; only worth it if you need CUDA (vLLM, fine-tuning, image/video generation)
* **NVIDIA RTX Spark N1X desktops** (`$7,999` for 128GB) — Windows on Arm, unpublished bandwidth,
  poor fit for a headless Linux server
* **AMD Gorgon Halo** (`$6,799` for 192GB) — a Strix Halo refresh with more memory but no real speed
  gain, at about twice the price
* **Mac Studio M5 Ultra** (`$5,499`+, `$22,299` for 512GB) — only needed for 256GB+ models
* **Mac mini M5 Pro / M6** — capped at `64GB` / `32GB`, below the target
* **Intel** — no unified-memory APU in this class; Panther Lake tops out at `32`–`64GB`

**References**
* [Apple — Mac Studio M5 Max 128GB](https://www.apple.com/shop/buy-mac/mac-studio/m5-max-chip-18-core-cpu-40-core-gpu-128gb-memory-2tb-storage)
* [Macworld — Mac Studio M5 Max review](https://www.macworld.com/article/3238319/mac-studio-m5-max-review.html)
* [PromptQuorum — M5 memory bandwidth for LLMs](https://www.promptquorum.com/local-llms/apple-silicon-m5-local-llm)
* [Hardware Corner — M5 Max LLM benchmarks](https://www.hardware-corner.net/m5-max-local-llm-benchmarks-20261233/)
* [ComputingForGeeks — Ryzen AI Max+ 395 mini PC prices](https://computingforgeeks.com/ryzen-ai-max-395-mini-pc-comparison/)
* [Petronella — DGX Spark vs Strix Halo benchmarks](https://petronellatech.com/blog/dgx-spark-vs-strix-halo-vs-gorgon-halo-local-llm-benchmarks/)
* [NVIDIA forums — DGX Spark vs Strix Halo](https://forums.developer.nvidia.com/t/dgx-spark-vs-amd-strix-halo/348751)
* [Phoronix — AMD Ryzen AI Halo review](https://www.phoronix.com/review/amd-ryzen-ai-halo)
* [nixos-hardware — Framework Desktop profile](https://github.com/NixOS/nixos-hardware/tree/master/framework/desktop/amd-ai-max-300-series)
* [NixOS wiki — llama.cpp](https://wiki.nixos.org/wiki/Llama-cpp)
* [seehiong — Running llama.cpp on AMD Strix Halo](https://seehiong.github.io/posts/2026/08/running-llama.cpp-on-amd-strix-halo/)
* [Rémy Mathieu — Local inference on Strix Halo](https://remy.io/blog/local-inference-strix-halo-128gb/)
* [kryoz — llama.cpp on a dedicated Strix Halo machine](https://github.com/kryoz/llama-strix-halo)
* [Linux amdgpu — GTT sized from ttm.pages_limit](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c)
* [kyuz0 — AMD Strix Halo toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes)
* [kyuz0 — Strix Halo firmware troubleshooting](https://github.com/kyuz0/amd-strix-halo-toolboxes/blob/main/docs/troubleshooting-firmware.md)
* [Framework community — llama.cpp / vLLM toolboxes for Strix Halo](https://community.frame.work/t/llama-cpp-vllm-toolboxes-for-llm-inference-on-strix-halo/74916)
* [NixOS Discourse — How to Llama on AMD Strix Halo](https://discourse.nixos.org/t/how-to-llama-on-amd-strix-halo/74363)
* [Tom's Hardware — Ryzen AI Max 400 Gorgon Halo](https://www.tomshardware.com/pc-components/cpus/amd-ryzen-ai-max-400-gorgon-halo-packs-up-to-192gb-of-unified-memory-refreshed-apu-uses-zen-5-and-rdna-3-5-and-can-clock-up-to-5-2-ghz)
* [OpenClawDC — DGX Spark price history](https://openclawdc.com/blog/dgx-spark-price-every-gb10-box/)
* [TweakTown — MSI RTX Spark pricing](https://www.tweaktown.com/news/114696/msis-rtx-spark-mini-pc-costs-7-999-with-128gb-of-memory-4-699-with-64gb/index.html)
* [Hugging Face — abliterated models by downloads](https://huggingface.co/models?search=abliterated&sort=downloads)
* [OpenClawDC — Best local LLMs for 64GB](https://openclawdc.com/blog/best-local-llms-64gb-ram/)
