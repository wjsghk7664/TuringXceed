# TuringXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **統合ハブ `CUDAXceed v1.2.1` リリース：** 本アーキテクチャ特化フォークは 6 世代ネイティブ統合エンジン **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**（`sm_70..sm_121a` + `sm_61`）からビルドされています。**[統合ハブを Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [インタラクティブセットアップハブ](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [スポンサー](https://github.com/sponsors/wjsghk7664)


<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <strong>日本語</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Turing%20(sm_75)-76B900.svg" alt="Turing sm_75" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

アップストリーム **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)** から決定論的にエクスポートされたアーキテクチャ特化派生リポジトリです（`CX_ARCH_PACKS=turing;portable`、`CX_MODEL_SCOPE=all`）。

> [!NOTE]
> **`v1.1.0` + `XQ v2.2` 正式リリース**：ネイティブ **`FITQ 2.0`**（`Container v2`、15コード・トレリス、Plain8、Block-128 A8、8-way AVX2 CPU オフロード）および **`XQ v2.2`**（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`）、**40-GPU Silicon Atlas Waves 1–4**、**Hopper `sm_90a`** 12フォークエコシステム、コミュニティ PR（`#16`、`#17`、`#18`、`#19`、`VoltaXceed#76`）が `CUDAXceed` および全 12 アーキテクチャフォークに統合されました。

---

## アーキテクチャ主要特長

- **ネイティブ Turing `sm_75` パック & `TuringQ TQ4`（`IMMA.8832`）**：Quadro RTX 6000 でビットスライス `W4A4`（`190.3 T` GEMM / `156.5 T` E2E、`cos >= 0.999978`、`0 B` スピル）および厳格な `<=64 KiB` 静的 SMEM 上限。
- **フル MoE/ハイブリッド + 汎用 Dense/VLM 対応**：`NemoChonk-Nano-95B`、`NemoChonk-Flash-422B`、`Qwen4-35B-A3B`、`Qwen3.8-Flash-Next-125.7B`、`Hy4.1-flash`、`Gemma 4`、`Muse-Glimmer-1.5-30B` に対しネイティブ `sm_75` `IMMA.8816/8832` & `HMMA.1688` を適用。
- **クロス NUMA PCIe マルチ GPU & ロスレス投機デコーディング**：2× RTX 6000 48GB フル VRAM（`NemoChonk-Nano-95B` プリフィル `2,032.8 tok/s`、MTP `138.12 / 161.68 tok/s`）、ゼロスワップオフロード、OpenAI / Anthropic / Responses / Ollama サービング。

---

## リポジトリ仕様

| 項目 | 仕様 |
| :--- | :--- |
| **リリースバージョン** | **`v1.1.0`**（`CUDAXceed` main `FITQ 2.0`・`XQ v2.2`・PR #18/#19 同期） |
| **対象アーキテクチャ** | **Turing（`sm_75`）** — Quadro RTX 6000/8000 (24GB/48GB), RTX 2080 Ti / 2080 / 2060, Tesla T4 |
| **モデル範囲** | **フル MoE/ハイブリッド + 汎用 Dense/VLM**（`Hy4.1-flash`、`Qwen4`、`Mistral 5`、`Gemma 4`、`DeepSeek-V4.1`、`Muse-Glimmer`、`Llama 3.3`、`Qwen 3`） |
| **CMake 軸設定** | `CX_ARCH_PACKS=turing;portable` · `CX_MODEL_SCOPE=all` |
| **出力バイナリ** | `vx`, `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier` |
| **CUDA ツールキット** | CUDA 12.8 / 12.9 / 13.x |
| **同一アーキテクチャ姉妹フォーク** | **TuringXceed-Dense** |
| **量子化コーデック（`v1.1.0`）** | TuringQ `TQ4` (`IMMA.8832` bit-sliced `W4A8`/`W4A4`), VTQ 1.0, FITQ 1.0 / FITQ-128, 30+ GGUF + **`FITQ 2.0`**・**`XQ v2.2`** |

---

## クイックスタート

### 1. ビルドとテスト

```bash
# CUDA build (sm_75 profile pre-activated via fork/profile.cmake, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# Host-only unit tests (30/30 CTests, no GPU required)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 実行とサービング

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

## 検証済み実機ベンチマーク（`v1.0.0`）

以下の全数値は凍結された `CUDAXceed v1.0.0` キャンペーンにおいてフル TDP の実機 **Turing（`sm_75`）** ハードウェアで直接計測した原数値であり、TensorFold `sparkDash`（EN）+ `sparkDash-KO`（KO）、TTFT 分離 `vx-prefill`、ウォームアップ除外 Best-of-3（`--reps 4`）、厳密ロスレス検証（`--no-relax`）に基づきます。

### Turing (`sm_75`) — 1x Quadro RTX 6000 24GB (260W, 549 GB/s GDDR6)

| モデル | 量子化・メモリ配置 | 純粋プリフィル（`tok/s`） | ロスレス RAW デコード（`T=0.0`、`tok/s`） | ロスレス投機デコード（`T=0.0`、`tok/s` & `E[τ]`） | マルチユーザーサービング（`tok/s`） | C1 → 最終 / 収束実証 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Gemma-4-12B-IT`** | VTQ (100% Full-VRAM) | 4K: `1,623.4` / 16K: `1,250.7` / 32K: `940.6` | mean `56.64` / max `57.77` (10p) | DFlash2 (Lossless): mean `218.13` / max `358.35`, E[τ] 2.27–11.55 | — | — |
| **`Muse-Glimmer-1.5-30B`** | VTQ 3.6 bpw (100% Full-VRAM) | 4K: `799.5` / 16K: `750.7` / 32K: `689.6` | mean `27.44` / max `28.42` (10p) | DFlash2 (Lossless): mean `138.76` / max `238.79`, E[τ] 2.54–15.88 | — | — |
| **`Gemma-4-31B-IT`** | VTQ (1x 24GB) | 4K: `589.5` / 16K: `460.0` / 32K: `362.9` | mean `23.41` / max `24.36` (10p) | DFlash2 (Lossless): mean `110.40` / max `187.21`, E[τ] 2.49–14.11 | — | — |
| **`Qwen4-35B-A3B-KO`** | VTQ 4.2 bpw (1x 24GB) | — | mean `73.12` / max `97.71` | DFlash2-B16 (Lossless): mean `102.19` / max `128.63`, E[τ] max 8.47 | — | — |
| **`NemoChonk-Nano-95B`** | VTQ 3.4 bpw (~49.9% VRAM + 20T CPU offload) | 4K: `589.3` / 16K: `583.2` / 32K: `571.3` | mean `54.48` / max `62.83` | — | — | — |

### Turing (`sm_75`) — 2x Quadro RTX 6000 48GB (PCIe 3.0 x16 cross-NUMA, Dual Xeon 4114, 187 GiB RAM)

| モデル | 量子化・メモリ配置 | 純粋プリフィル（`tok/s`） | ロスレス RAW デコード（`T=0.0`、`tok/s`） | ロスレス投機デコード（`T=0.0`、`tok/s` & `E[τ]`） | マルチユーザーサービング（`tok/s`） | C1 → 最終 / 収束実証 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`NemoChonk-Nano-95B`** | VTQ 3.4 bpw (100% Full-VRAM across 2x 24GB) | 4K: `2,032.8` / 16K: `2,007.7` / 32K: `1,970.7` *(C4 probe 4K: `2,512.8`)* | mean `127.39` / max `137.63` | Native MTP (Lossless): mean `138.12` / max `161.68`, E[τ] max 3.17 | — | 4K PF `1,440.5→2,032.8` (1.41×) |
| **`NemoChonk-Flash-422B-Pruned`** | VTQ-mixed 140.69 GiB (Zero-Swap Offload) | 4K: `372.3` / 16K: `468.3` / 32K: `481.2` | mean `8.15` / max `10.52` | — | — | 4K PF `125.6→372.3` (2.96×) |
| **`Qwen4-35B-A3B-KO`** | VTQ 4.2 bpw (2x TP/EP Full-VRAM) | — | mean `96.40` / max `131.66` | DFlash2-B16 (Lossless): mean `152.17` / max `194.90`, E[τ] max 8.47 | — | — |
| **`Qwen3.8-Flash-Next-125.7B`** | GGUF (PP-2 Zero-Swap) | 4K: `673.3` / 16K: `930.3` / 32K: `1,023.4` | mean `56.89` / max `83.82` | Native MTP (Lossless): mean `109.93` / max `178.13`, E[τ] max 7.06 | — | — |

### ネイティブ `TuringQ TQ4`（`IMMA.8832`）マイクロカーネルベンチマーク（Quadro RTX 6000）

検証一致精度：`cos >= 0.999978`、`max_spill_bytes = 0`。

| Shape (`M × N × K`) | `TQ4 W4A8` E2E (`T`) | `TQ4 W4A8` GEMM (`T`) | `TQ4 W4A4` E2E (`T`) | `TQ4 W4A4` GEMM (`T`) |
| :--- | ---: | ---: | ---: | ---: |
| `1024 × 4096 × 14336` | `114.5` | `132.5` | **`156.5`** | **`190.3`** |
| `1024 × 8192 × 8192` | `124.8` | `135.4` | **`166.0`** | **`183.6`** |
| `1 × 14336 × 4096` | `2.1` | `2.2` | **`2.1`** | **`2.2`** |

---

## 検証・リリースゲート総括

| 検証ゲート | 検証結果 |
| :--- | :--- |
| **アップストリーム Linux 6 アーキテクチャ CUDA 12.9（`-DVX_WERROR=ON`）** | **247/247 ターゲット**、0 エラー、0 警告、**30/30 CTest**、`119,938` カーネル（64 KiB 超静的 SMEM `0` 件） |
| **Windows MSVC 19.44 `/W4 /WX` + CUDA 12.9** | **236/236 ターゲット**、0 エラー、0 警告、**30/30 CTest** |
| **3-Lane 実運用 E2E QA（`0 failed`）** | **178/178 合格**：Lane A Mock（`39/39`）、Lane B 実機 V100（`48/48` + `44/44`）、Lane C 実機 Win11 RTX 3060 WDDM（`47/47`） |
| **Codex PR レビューゲート v2.1（`gpt-6.3-astra`）** | 有界 3 ラウンド + 最終 P1 5 件クローズ & 自己監査 → **`P0=0 / P1=0`** |
| **ライセンス・帰属衛生** | **MIT ライセンス**（[LICENSE](LICENSE)）+ [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) + 禁止ライセンス検査 **0 ヒット** |

---

<!-- XCEED_HF_MODELS_START -->
## 事前量子化 Hugging Face モデル（`karwin7664`）

**TuringXceed** は Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664) の対応チェックポイント **144** 件（公開済み **144** 件 + アップロード中 **0** 件、本アーキテクチャ主要ターゲット **57** 件、`src/arch/execution_tier.h` 準拠）をサポートしています。アップロード中のリポジトリは公開完了までバッククォート表記とし 404 リンクを防いでいます。

| モデルファミリー | チェックポイント数 | 実行ティア | 主要 / 推奨・対応チェックポイント（`karwin7664`） |
| :--- | :--- | :--- | :--- |
| [**NemoChonk-Flash-422B**](docs/MODELS.ja.md#1-nemochonk-flash-422b) | **6** (`6` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-VTQ-mixed-160g)<br>**Uncensored**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Uncensored-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Uncensored-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-Uncensored-VTQ-mixed-160g) |
| [**Hy4.1-flash (220B)**](docs/MODELS.ja.md#2-hy41-flash-220b) | **8** (`8` 公開済み) | ⭐ ネイティブ特化 | **共有 / Engram**: [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-Shared) · [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Shared)<br>**標準**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-5.1bpw)<br>**Uncensored**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-5.1bpw) |
| [**DeepSeek-V4.1-Flash-1214**](docs/MODELS.ja.md#3-deepseek-v41-flash-1214) | **8** (`8` 公開済み) | ✅ ポータブル互換 | **共有 / Engram**: [Engram-FITQ 4.0bpw](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-Engram-FITQ-4.0bpw) · [VX-Shared](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Shared)<br>**標準**: [FITQ 2.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.0bpw-tp4) · [FITQ 2.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.5bpw-tp4) · [FITQ 3.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.0bpw-tp4) · [FITQ 3.25bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.25bpw-tp4) · [FITQ 3.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.5bpw-tp4)<br>**Uncensored**: [VX-VTQ-T3](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Uncensored-VTQ-T3) |
| [**NemoChonk-Nano-95B**](docs/MODELS.ja.md#4-nemochonk-nano-95b) | **18** (`18` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-2.0bpw)** · ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-3.25bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-4.0bpw)** · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-2.2bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-4.2bpw) · *(ほか 5 件（完全カタログ参照）)*<br>**Uncensored**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-2.0bpw)** · ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-4.0bpw)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Nano-95B-Uncensored-MXFP4) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-Uncensored-VTQ-2.2bpw) · *(ほか 3 件（完全カタログ参照）)* |
| [**Qwen3.8-Flash-Next (125.7B / VX-P6)**](docs/MODELS.ja.md#5-qwen38-flash-next-1257b--vx-p6) | **29** (`29` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ 3.25bpw-tp2](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-FITQ-3.25bpw-tp2)** · ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-NL3-XXS)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-3.25bpw)** · ⭐ **[FITQ 80G-256k](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-80G-256k-bf16kv)** · ⭐ **[FITQ 2.2bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-2.2bpw)** · ⭐ **[FITQ 3.7bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-3.7bpw)** · ⭐ **[FITQ 5.1bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-5.1bpw)** · *(ほか 18 件（完全カタログ参照）)*<br>**ドラフター**: ⭐ **[DFlash2-gen3](https://huggingface.co/karwin7664/vx-p6-ko-dflash2-gen3)** · ⭐ **[DMTP-B8](https://huggingface.co/karwin7664/vx-p6-ko-dmtp)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/vx-p6-ko-dmtp-b16)** |
| [**Qwen4-35B-A3B**](docs/MODELS.ja.md#6-qwen4-35b-a3b) | **30** (`30` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw)** · ⭐ **[FITQ-128 2.2bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-2.2bpw)** · ⭐ **[FITQ-128 3.7bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-3.7bpw)** · ⭐ **[FITQ-128 5.1bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-5.1bpw)** · *(ほか 12 件（完全カタログ参照）)*<br>**Uncensored**: ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-4.5bpw)** · ⭐ **[FITQ2 2.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw)** · ⭐ **[FITQ2 3.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-3.75bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-4.5bpw)** · *(ほか 4 件（完全カタログ参照）)*<br>**ドラフター**: ⭐ **[DFlash2-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-B16)** · ⭐ **[DMTP-v3](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v3)** · ⭐ **[DMTP-v4](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v4)** |
| [**Gemma-4-26B-A4B (MoE)**](docs/MODELS.ja.md#7-gemma-4-26b-a4b-moe) | **5** (`5` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-FITQ-3.25bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-FITQ-4.5bpw)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-3.25bpw)** · ⭐ **[Heretic FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26b-a4b-it-heretic-FITQ-4.5bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-4.5bpw)** |
| [**汎用 Dense & VLM**](docs/MODELS.ja.md#8-universal-dense--vlm) | **40** (`40` 公開済み) | ⭐ ネイティブ特化 | **標準**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k) · [Gemma-4-31B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-FITQ) · [MeroMero-31B (v2 FITQ 4.5bpw-tp2)](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) · [Gemma-4-12B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-FITQ) · [Llama-3.3-70B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-FITQ) · [Qwen3-32B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Qwen3-32B-FITQ)<br>**Uncensored**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k) · [Gemma-4-31B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-Uncensored-FITQ) · [Gemma-4-12B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-Uncensored-FITQ) · [Llama-3.3-70B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-Uncensored-FITQ) · [Qwen3-32B (AX-FITQ)](https://huggingface.co/karwin7664/AX-Qwen3-32B-Uncensored-FITQ) |

- **全 160 チェックポイント 4 言語カタログ（ローカル）**：**[docs/MODELS.ja.md](docs/MODELS.ja.md)** · **[English](docs/MODELS.md)** · **[한국어](docs/MODELS.ko.md)** · **[简体中文](docs/MODELS.zh-CN.md)**
- **アップストリームカタログ・量子化ツール**：[**CUDAXceed `docs/MODELS.ja.md`**](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ja.md) · [**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**fitq-engram-assembler**](https://github.com/wjsghk7664/fitq-engram-assembler) · `vx pull --list`
<!-- XCEED_HF_MODELS_END -->

---

## ライセンス

**MIT License** — [LICENSE](LICENSE) および [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。
