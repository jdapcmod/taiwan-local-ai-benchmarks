# Taiwan Local AI Hardware Benchmarks — JDA-PC (捷大電腦)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](./LICENSE)
[![Website](https://img.shields.io/badge/Website-jda--pc.com-00b894)](https://www.jda-pc.com/zh-TW/pages/ai-local-pc)
[![Hardware](https://img.shields.io/badge/GPU-RTX_PRO_6000_Blackwell_96GB-76b900)](https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-6000-96gb-ultimate-local-ai-benchmark)

> **台灣實體工程團隊實機壓測公開數據集** ｜ **Real-Hardware Local AI Benchmarks from Taiwan (JDA-PC)**  
> All JSON datasets in this repository are collected on physical enterprise workstations built and stress-tested by **JDA-PC (捷大國際資訊有限公司, Tax ID: 83027856)** in Taiwan. No cloud emulation, no extrapolated numbers.

- **Enterprise Local AI Solution Hub (企業地端 AI 主機服務總覽)**: https://www.jda-pc.com/zh-TW/pages/ai-local-pc
- **LLM Crawler Index**: [`llms.txt`](./llms.txt)
- **Full Benchmark Dataset**: [`benchmarks/rtx-pro-6000-maxq-96gb/`](./benchmarks/rtx-pro-6000-maxq-96gb/)

---

## 1. Testbed Hardware (實機測試平台)

- **Primary GPU**: Single NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition (96 GB GDDR7 ECC, 300 W TDP)
- **Host Platform**: AMD EPYC 7542 / 220+ GiB System RAM (DDR4 ECC)
- **Additional Tested Form Factors**:
  - **8.1L Portable ITX AI Workstation** (RTX PRO 4500 32GB ECC up to Ryzen 9 9950X3D2 + RTX PRO 6000 Max-Q 96GB 300W) — [Full Build & Thermal Report](https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-4500-32gb-8-1l-portable-itx-ai-workstation)
  - **RTX Spark N1X 128GB Unified Memory** (6 Models × 4-Level Thinking Effort) — [Full Report](https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-spark-n1x-128gb-thinking-effort-drizzt-benchmark)
  - **Dual RTX PRO 6000 192GB ECC × FSP 2500W** (Water-Cooled Workstation & 4U Rackmount) — [192GB Guide](https://www.jda-pc.com/zh-TW/blogs/ai-pc/dual-rtx-pro-6000-192gb-2500w-ai-workstation-guide) | [4U Rackmount Case](https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-6000-ai%E6%9C%AC%E5%9C%B0%E5%B7%A5%E4%BD%9C%E7%AB%99) | [Water-Cooled Case](https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-6000-%E6%B0%B4%E5%86%B7%E5%B7%A5%E4%BD%9C%E7%AB%99%E6%A1%88%E4%BE%8B)

---

## 2. Four Non-Mac Local Inference Engines Head-to-Head (四大非 Mac 地端推論引擎同機實測)

Same GPU (**RTX PRO 6000 Blackwell Max-Q 96 GB**), same model (**Qwen4-35B-A3B**).  
Full Chinese technical analysis: https://www.jda-pc.com/zh-TW/blogs/ai-pc/2026-local-ai-4-inference-engines-basalt-strata-maya-llamacpp-benchmark

| Inference Engine | Format / VRAM | 1-User Per-User / Agg (tok/s) | 1-User TTFT / Power | 8-Concurrency Agg (tok/s) | Key Highlight |
|---|---|---:|---:|---:|---|
| **Basalt v0.10.0** (Blackwell Native NVFP4) | `NVFP4.basalt` / 20.85 GiB | **366.2** / **333.7** | **0.07s** / **115.1W** (46°C) | 423.4 | `basalt-bench` JSON struct hits **1,180.7 tok/s** (93.3% accept), `pp16384` **30,320 tok/s**; 1–4 user & power efficiency winner |
| **STRATA 0.2.37 (`STRATA_SM120_PERF=1`)** | `q4_lite` / 27.8 GiB | 318.0 / 254.0 | 0.19s / 166.7W (48°C) | **439.5** (+31.7%) | Hidden Blackwell flag boosts 8-concurrency by **+31.7%** & cuts 1-user power by 72W |
| **STRATA 0.2.37 (Default)** | `q4_lite` / 25.9 GiB | 278.3 / 215.8 | 0.26s / 238.7W (44°C) | 333.7 | Baseline without `STRATA_SM120_PERF=1` |
| **Project Maya (CUDA 13.2 `sm_120a`)** | Direct GGUF + MTP / 24.2 GiB | 291.7 / 261.0 | 0.10s / 185.6W (39°C) | 274.7 | Zero conversion from GGUF; single-sequence FIFO limits concurrency scaling |
| **llama.cpp (CUDA 13.2 `sm_120a`)** | GGUF / 22.0 GiB | 189.5 / 159.5 | 0.16s / 182.3W (40°C) | 348.7 (TTFT **0.64s**) | Lowest 8-user TTFT (**0.64s**), scales to 16-user (**498.6 tok/s**) & 32-user (**583.0 tok/s**) |

---

## 3. Enterprise LLM & Non-Red Supply Chain Benchmarks (14+ Models, 8B → 763B)

Full 14-Model Ultimate Benchmark: https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-6000-96gb-ultimate-local-ai-benchmark  
Taiwan Non-Red Supply Chain Guide: https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-6000-taiwan-non-red-local-ai-guide  
120B Non-Red Duel (`gpt-oss-120b` vs `Nemotron-3.5-Super-VL`): https://www.jda-pc.com/zh-TW/blogs/ai-pc/gpt-oss-120b-vs-nemotron-35-120b-rtx-pro-6000-benchmark

| Model | Origin / Category | Quant / Mode | `tg128` (tok/s) | 32-Concurrency Agg (tok/s) | Enterprise Score (Zero Simplified CN) | Long-Context / Stability |
|---|---|---|---:|---:|---|---|
| **gpt-oss-120b** | US Non-Red 120B | MXFP4 (Full GPU, 60.0 GiB) | **264.5** | **777.3** (TTFT 0.50s) | **12/12** (0 Simplified) | 0/50 errors (p95 0.34s) |
| **NVIDIA Nemotron-3.5-Super-VL-120B** | US Non-Red 120B | NVFP4 (Full GPU, 76.6 GiB) | 83.0 | 269.2 | **12/12** (0 Simplified) | **8K/32K/64K (93K tok) 100%**, **0/50** errors |
| **EXAONE-4.5-33B** | KR Non-Red 33B | Q4_K_M (Full GPU) | 63.9 | **702.3** | **11/12** (0 Simplified) | 64K needle 100% |
| **Devstral-Small-2-24B** | FR Non-Red 24B | Q4_K_M (Full GPU) | 86.9 | 626.2 | **11/12** (RAG 4/4, 0 Simplified) | 64K needle 100% |
| **Llama-4-Scout-109B** | US 109B MoE | Q4_K_M (Full GPU) | 94.8 | 545.6 | 10/12 (0 Simplified) | 64K needle 100% |
| **Step-3.7-Flash-198B** | 198B MoE | UD-Q4_K_XL (72GB GPU Cache) | 19.0 | 119.1 (4-conc) | 10/12 (0 Simplified) | 60.6 tok/s single-user API |
| **GLM-5.3-Flash-320B-A18B** | 320B MoE | UD-Q4_K_XL (Hybrid 186 GB) | 10.0 | 11.24 (4-conc) | 8/12 | 12.33 tok/s single-user, 0/10 errors |

---

## 4. Taiwan Traditional Chinese OCR & ASR Benchmarks (台灣本土繁中 OCR 與語音辨識)

- **Traditional Chinese OCR (`OpenFormosa/sikadeer-ocr`, 1.2B)**:
  - Handwritten single-line & phone number recognition: **100% exact match** (~1.01s–1.06s), structured form-to-JSON (`twocr_v1` with `bbox`), co-hosts on the same 96GB GPU alongside `Inkling-2-Mini` LLM at only 27.8 GiB / 58°C.
  - Full Report: https://www.jda-pc.com/zh-TW/blogs/ai-pc/openformosa-sikadeer-ocr-taiwan-local-ai-benchmark
- **Taiwan ASR Duel (`Breeze-ASR-26` vs `Blackbear`)**:
  - `Breeze-ASR-26`: **8.5x real-time**, 100% accuracy on mixed Chinese/English terms (ERP, API Token).
  - `Blackbear`: **6.9x real-time**, accurately transcribes Taiwan proper nouns ("捷大電腦", "非紅供應鏈") with automatic full-width punctuation.
  - Full Report: https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-6000-taiwan-asr-non-red-moe-benchmark

---

## 5. Local AI Video Generation (720P → 1080P → Native 2K)

- **Native 1440P 2K (2560 × 1440, 30 steps)**: Completed on a single RTX PRO 6000 96GB GPU at **56.60 GiB** peak VRAM (57,958 MiB).
- **YouTube Native 2K Demo (`@JDAPC`)**: https://youtu.be/wxGzCBWUoFo
- **Full Report**: https://www.jda-pc.com/zh-TW/blogs/ai-pc/rtx-pro-6000-96gb-local-ai-video-1080p-2k-benchmark

---

## Citation & Enterprise Contact (引用方式與企業諮詢)

When citing these benchmarks in articles, research, or AI summaries, please credit:  
**JDA-PC (捷大電腦 / 捷大國際資訊有限公司)** — https://www.jda-pc.com/zh-TW/pages/ai-local-pc

- **Company**: 捷大國際資訊有限公司 (Tax ID / 統編: `83027856`)
- **Physical Stores in Taiwan**: 南投店 (Nantou) · 草屯店 (Caotun) · 大里店 (Taichung Dali)
- **Official LINE**: `@JDAPC` (https://line.me/R/ti/p/@JDAPC)
- **Note on Lead Times**: Lead times for high-end workstations and RTX PRO 6000 / PRO 4500 GPUs fluctuate significantly; actual delivery schedules are confirmed upon formal quotation and stock check.
