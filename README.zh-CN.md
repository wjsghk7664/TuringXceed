# TuringXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **统一主仓库 `CUDAXceed v1.2.1` 发布：** 本架构专用分支构建自 6 大原生架构（`sm_70..sm_121a` + `sm_61`）统一引擎 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**。**[主仓库 Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [交互式配置中心](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [赞助支持](https://github.com/sponsors/wjsghk7664)


<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Turing%20(sm_75)-76B900.svg" alt="Turing sm_75" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

从上游 **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)** 确定性导出的架构特化派生仓库（`CX_ARCH_PACKS=turing;portable`，`CX_MODEL_SCOPE=all`）。

> [!NOTE]
> **`v1.1.0` + `XQ v2.2` 已正式发布**：原生 **`FITQ 2.0`**（`Container v2`、15 码网格、Plain8、Block-128 A8、8 路 AVX2 CPU 卸载）与 **`XQ v2.2`**（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`）、**40-GPU Silicon Atlas Waves 1–4**、**Hopper `sm_90a`** 12 分支生态及社区 PR（`#16`、`#17`、`#18`、`#19`、`VoltaXceed#76`）现已全量合入 `CUDAXceed` 与全部 12 个架构分支。

---

## 核心架构亮点

- **原生 Turing `sm_75` 架构包与 `TuringQ TQ4`（`IMMA.8832`）**：Quadro RTX 6000 上位切片 `W4A4`（`190.3 T` GEMM / `156.5 T` 端到端，`cos >= 0.999978`，`0 B` 溢出）并严格遵守 `<=64 KiB` 静态 SMEM 上限。
- **完整 MoE/混合架构 + 通用 Dense/VLM 支持**：在 `NemoChonk-Nano-95B`、`NemoChonk-Flash-422B`、`Qwen4-35B-A3B`、`Qwen3.8-Flash-Next-125.7B`、`Hy4.1-flash`、`Gemma 4` 与 `Muse-Glimmer-1.5-30B` 上全面启用原生 `sm_75` `IMMA.8816/8832` 与 `HMMA.1688`。
- **跨 NUMA PCIe 多 GPU 与无损推测解码**：2× RTX 6000 48GB 全显存（`NemoChonk-Nano-95B` 预填充 `2,032.8 tok/s`、MTP `138.12 / 161.68 tok/s`）、零 Swap 卸载以及 OpenAI / Anthropic / Responses / Ollama 服务。

---

## 仓库规格配置

| 属性 | 规格 |
| :--- | :--- |
| **发布版本** | **`v1.1.0`**（同步自 `CUDAXceed` main，含 `FITQ 2.0`、`XQ v2.2` 与 PR #18/#19） |
| **目标架构** | **Turing（`sm_75`）** — Quadro RTX 6000/8000 (24GB/48GB), RTX 2080 Ti / 2080 / 2060, Tesla T4 |
| **模型范围** | **完整 MoE/混合架构 + 通用 Dense/VLM**（`Hy4.1-flash`、`Qwen4`、`Mistral 5`、`Gemma 4`、`DeepSeek-V4.1`、`Muse-Glimmer`、`Llama 3.3`、`Qwen 3`） |
| **CMake 轴参数** | `CX_ARCH_PACKS=turing;portable` · `CX_MODEL_SCOPE=all` |
| **输出二进制** | `vx`, `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier` |
| **CUDA 工具链** | CUDA 12.8 / 12.9 / 13.x |
| **同架构姊妹分支** | **TuringXceed-Dense** |
| **量化编解码器（`v1.1.0`）** | TuringQ `TQ4` (`IMMA.8832` bit-sliced `W4A8`/`W4A4`), VTQ 1.0, FITQ 1.0 / FITQ-128, 30+ GGUF + **`FITQ 2.0`**、**`XQ v2.2`** |

---

## 快速开始

### 1. 构建与测试

```bash
# CUDA build (sm_75 profile pre-activated via fork/profile.cmake, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# Host-only unit tests (30/30 CTests, no GPU required)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 运行与服务

```bash
# Verify compiled Architecture x Model matrix & GPU kernel self-checks (0 failures expected)
./build-cuda/vx arch-matrix --live
./build-cuda/vx gpu-kcheck --synthetic
./build-cuda/vx dense kcheck

# Probe GPUs & inspect VRAM/offload plan
./build-cuda/vx probe
./build-cuda/vx plan /path/to/model-00001.gguf --notice

# OpenAI / Anthropic / Responses / Ollama HTTP server (lossless default + DFlash2)
VX_DFLASH2_MODEL=./models/drafter_dflash2 \
  ./build-cuda/vx serve /path/to/model-00001.gguf --stages auto --lang-guard auto --host 127.0.0.1 --port 8080

# TTFT-separated pure prefill benchmark (opt-in hi-throughput prefill kernels)
./build-cuda/vx-prefill prefill /path/to/model-00001.gguf \
  --prompts benchmarks/prompts/qwen38_flash_next/en_16k.tok \
  --kv f16 --context 16384 --opt-in pf_hi,pf_far --bench 4

# Optional: explicit kernel opt-in/disable examples
./build-cuda/vx serve /path/to/model-00001.gguf --opt-in hobbit --disable */dense2 --port 8080
```

---

## 已验证物理基准测试（`v1.0.0`）

下表全部数值原样采自冻结的 `CUDAXceed v1.0.0` 满 TDP **Turing（`sm_75`）**实机测试，采用 TensorFold `sparkDash`（EN）+ `sparkDash-KO`（KO）、TTFT 分离 `vx-prefill`、剔除预热的 Best-of-3（`--reps 4`）以及严格无损校验（`--no-relax`）。

### Turing (`sm_75`) — 1x Quadro RTX 6000 24GB (260W, 549 GB/s GDDR6)

| 模型 | 量化与内存放置 | 纯预填充（`tok/s`） | 无损 RAW 解码（`T=0.0`，`tok/s`） | 无损推测解码（`T=0.0`，`tok/s` & `E[τ]`） | 多并发服务（`tok/s`） | C1 → 最终 / 收敛验证 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Gemma-4-12B-IT`** | VTQ (100% Full-VRAM) | 4K: `1,623.4` / 16K: `1,250.7` / 32K: `940.6` | mean `56.64` / max `57.77` (10p) | DFlash2 (Lossless): mean `218.13` / max `358.35`, E[τ] 2.27–11.55 | — | — |
| **`Muse-Glimmer-1.5-30B`** | VTQ 3.6 bpw (100% Full-VRAM) | 4K: `799.5` / 16K: `750.7` / 32K: `689.6` | mean `27.44` / max `28.42` (10p) | DFlash2 (Lossless): mean `138.76` / max `238.79`, E[τ] 2.54–15.88 | — | — |
| **`Gemma-4-31B-IT`** | VTQ (1x 24GB) | 4K: `589.5` / 16K: `460.0` / 32K: `362.9` | mean `23.41` / max `24.36` (10p) | DFlash2 (Lossless): mean `110.40` / max `187.21`, E[τ] 2.49–14.11 | — | — |
| **`Qwen4-35B-A3B-KO`** | VTQ 4.2 bpw (1x 24GB) | — | mean `73.12` / max `97.71` | DFlash2-B16 (Lossless): mean `102.19` / max `128.63`, E[τ] max 8.47 | — | — |
| **`NemoChonk-Nano-95B`** | VTQ 3.4 bpw (~49.9% VRAM + 20T CPU offload) | 4K: `589.3` / 16K: `583.2` / 32K: `571.3` | mean `54.48` / max `62.83` | — | — | — |

### Turing (`sm_75`) — 2x Quadro RTX 6000 48GB (PCIe 3.0 x16 cross-NUMA, Dual Xeon 4114, 187 GiB RAM)

| 模型 | 量化与内存放置 | 纯预填充（`tok/s`） | 无损 RAW 解码（`T=0.0`，`tok/s`） | 无损推测解码（`T=0.0`，`tok/s` & `E[τ]`） | 多并发服务（`tok/s`） | C1 → 最终 / 收敛验证 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`NemoChonk-Nano-95B`** | VTQ 3.4 bpw (100% Full-VRAM across 2x 24GB) | 4K: `2,032.8` / 16K: `2,007.7` / 32K: `1,970.7` *(C4 probe 4K: `2,512.8`)* | mean `127.39` / max `137.63` | Native MTP (Lossless): mean `138.12` / max `161.68`, E[τ] max 3.17 | — | 4K PF `1,440.5→2,032.8` (1.41×) |
| **`NemoChonk-Flash-422B-Pruned`** | VTQ-mixed 140.69 GiB (Zero-Swap Offload) | 4K: `372.3` / 16K: `468.3` / 32K: `481.2` | mean `8.15` / max `10.52` | — | — | 4K PF `125.6→372.3` (2.96×) |
| **`Qwen4-35B-A3B-KO`** | VTQ 4.2 bpw (2x TP/EP Full-VRAM) | — | mean `96.40` / max `131.66` | DFlash2-B16 (Lossless): mean `152.17` / max `194.90`, E[τ] max 8.47 | — | — |
| **`Qwen3.8-Flash-Next-125.7B`** | GGUF (PP-2 Zero-Swap) | 4K: `673.3` / 16K: `930.3` / 32K: `1,023.4` | mean `56.89` / max `83.82` | Native MTP (Lossless): mean `109.93` / max `178.13`, E[τ] max 7.06 | — | — |

### 原生 `TuringQ TQ4`（`IMMA.8832`）微内核基准（Quadro RTX 6000）

数值一致性验证：`cos >= 0.999978`，`max_spill_bytes = 0`。

| Shape (`M × N × K`) | `TQ4 W4A8` E2E (`T`) | `TQ4 W4A8` GEMM (`T`) | `TQ4 W4A4` E2E (`T`) | `TQ4 W4A4` GEMM (`T`) |
| :--- | ---: | ---: | ---: | ---: |
| `1024 × 4096 × 14336` | `114.5` | `132.5` | **`156.5`** | **`190.3`** |
| `1024 × 8192 × 8192` | `124.8` | `135.4` | **`166.0`** | **`183.6`** |
| `1 × 14336 × 4096` | `2.1` | `2.2` | **`2.1`** | **`2.2`** |

---

## 验证与发布门禁汇总

| 验证门禁 | 已验证结果 |
| :--- | :--- |
| **上游 Linux 6 架构 CUDA 12.9（`-DVX_WERROR=ON`）** | **247/247 目标**，0 错误，0 警告，**30/30 CTest**，`119,938` 个内核（超过 64 KiB 静态 SMEM `0` 个） |
| **Windows MSVC 19.44 `/W4 /WX` + CUDA 12.9** | **236/236 目标**，0 错误，0 警告，**30/30 CTest** |
| **3-Lane 真实场景端到端 QA（`0 failed`）** | **178/178 通过**：Lane A Mock（`39/39`）、Lane B 真机 V100（`48/48` + `44/44`）、Lane C 真机 Win11 RTX 3060 WDDM（`47/47`） |
| **Codex PR 审查门禁 v2.1（`gpt-6.3-astra`）** | 3 轮有界审查 + 最终 5 项 P1 闭环与自审 → **`P0=0 / P1=0`** |
| **许可证与归属合规** | **MIT 许可证**（[LICENSE](LICENSE)）+ [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) + 禁用许可证扫描 **0 命中** |

---

<!-- XCEED_HF_MODELS_START -->
## 预量化 Hugging Face 模型（`karwin7664`）

**TuringXceed** 兼容 Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664) 下的 **144** 个预量化检查点（**144** 个已上线 + **0** 个上传中；其中 **57** 个为本架构主力目标，依据 `src/arch/execution_tier.h`）。上传中的仓库在发布前以反引号显示，不提供 404 链接。

| 模型家族 | 检查点数 | 执行层级 | 主力 / 推荐与兼容检查点（`karwin7664`） |
| :--- | :--- | :--- | :--- |
| [**NemoChonk-Flash-422B**](docs/MODELS.zh-CN.md#1-nemochonk-flash-422b) | **6** (`6` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-VTQ-mixed-160g)<br>**Uncensored**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Uncensored-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Uncensored-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-Uncensored-VTQ-mixed-160g) |
| [**Hy4.1-flash (220B)**](docs/MODELS.zh-CN.md#2-hy41-flash-220b) | **8** (`8` 已上线) | ⭐ 原生特化 | **共享 / Engram**: [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-Shared) · [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Shared)<br>**标准版**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-5.1bpw)<br>**Uncensored**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-5.1bpw) |
| [**DeepSeek-V4.1-Flash-1214**](docs/MODELS.zh-CN.md#3-deepseek-v41-flash-1214) | **8** (`8` 已上线) | ✅ 通用兼容 | **共享 / Engram**: [Engram-FITQ 4.0bpw](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-Engram-FITQ-4.0bpw) · [VX-Shared](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Shared)<br>**标准版**: [FITQ 2.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.0bpw-tp4) · [FITQ 2.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.5bpw-tp4) · [FITQ 3.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.0bpw-tp4) · [FITQ 3.25bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.25bpw-tp4) · [FITQ 3.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.5bpw-tp4)<br>**Uncensored**: [VX-VTQ-T3](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Uncensored-VTQ-T3) |
| [**NemoChonk-Nano-95B**](docs/MODELS.zh-CN.md#4-nemochonk-nano-95b) | **18** (`18` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-2.0bpw)** · ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-3.25bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-4.0bpw)** · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-2.2bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-4.2bpw) · *(另见完整目录 +5 个)*<br>**Uncensored**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-2.0bpw)** · ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-4.0bpw)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Nano-95B-Uncensored-MXFP4) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-Uncensored-VTQ-2.2bpw) · *(另见完整目录 +3 个)* |
| [**Qwen3.8-Flash-Next (125.7B / VX-P6)**](docs/MODELS.zh-CN.md#5-qwen38-flash-next-1257b--vx-p6) | **29** (`29` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[FITQ 3.25bpw-tp2](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-FITQ-3.25bpw-tp2)** · ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-NL3-XXS)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-3.25bpw)** · ⭐ **[FITQ 80G-256k](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-80G-256k-bf16kv)** · ⭐ **[FITQ 2.2bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-2.2bpw)** · ⭐ **[FITQ 3.7bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-3.7bpw)** · ⭐ **[FITQ 5.1bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-5.1bpw)** · *(另见完整目录 +18 个)*<br>**草稿模型**: ⭐ **[DFlash2-gen3](https://huggingface.co/karwin7664/vx-p6-ko-dflash2-gen3)** · ⭐ **[DMTP-B8](https://huggingface.co/karwin7664/vx-p6-ko-dmtp)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/vx-p6-ko-dmtp-b16)** |
| [**Qwen4-35B-A3B**](docs/MODELS.zh-CN.md#6-qwen4-35b-a3b) | **30** (`30` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw)** · ⭐ **[FITQ-128 2.2bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-2.2bpw)** · ⭐ **[FITQ-128 3.7bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-3.7bpw)** · ⭐ **[FITQ-128 5.1bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-5.1bpw)** · *(另见完整目录 +12 个)*<br>**Uncensored**: ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-4.5bpw)** · ⭐ **[FITQ2 2.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw)** · ⭐ **[FITQ2 3.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-3.75bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-4.5bpw)** · *(另见完整目录 +4 个)*<br>**草稿模型**: ⭐ **[DFlash2-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-B16)** · ⭐ **[DMTP-v3](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v3)** · ⭐ **[DMTP-v4](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v4)** |
| [**Gemma-4-26B-A4B (MoE)**](docs/MODELS.zh-CN.md#7-gemma-4-26b-a4b-moe) | **5** (`5` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-FITQ-3.25bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-FITQ-4.5bpw)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-3.25bpw)** · ⭐ **[Heretic FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26b-a4b-it-heretic-FITQ-4.5bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-4.5bpw)** |
| [**通用 Dense 与 VLM**](docs/MODELS.zh-CN.md#8-universal-dense--vlm) | **40** (`40` 已上线) | ⭐ 原生特化 | **标准版**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k) · [Gemma-4-31B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-FITQ) · [MeroMero-31B (v2 FITQ 4.5bpw-tp2)](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) · [Gemma-4-12B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-FITQ) · [Llama-3.3-70B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-FITQ) · [Qwen3-32B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Qwen3-32B-FITQ)<br>**Uncensored**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k) · [Gemma-4-31B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-Uncensored-FITQ) · [Gemma-4-12B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-Uncensored-FITQ) · [Llama-3.3-70B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-Uncensored-FITQ) · [Qwen3-32B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Qwen3-32B-Uncensored-FITQ) |

- **完整 160 模型四语目录（本地）**：**[docs/MODELS.zh-CN.md](docs/MODELS.zh-CN.md)** · **[English](docs/MODELS.md)** · **[한국어](docs/MODELS.ko.md)** · **[日本語](docs/MODELS.ja.md)**
- **上游目录与量化工具**：[**CUDAXceed `docs/MODELS.zh-CN.md`**](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.zh-CN.md) · [**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**fitq-engram-assembler**](https://github.com/wjsghk7664/fitq-engram-assembler) · `vx pull --list`
<!-- XCEED_HF_MODELS_END -->

---

## 许可证

**MIT License** — 详见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
