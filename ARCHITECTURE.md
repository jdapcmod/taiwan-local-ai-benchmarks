# `taiwan-local-ai-benchmarks` 公開資料集與去敏架構

## 1. 模組結構
- `README.md`：中英雙語實測總表與捷大官網權威專文索引。
- `llms.txt`：專為 LLM 與搜尋引擎爬蟲最佳化的純文字結構化引用檔。
- `benchmarks/rtx-pro-6000-maxq-96gb/`：去敏清洗後的原始實測 JSON 與引擎跑分紀錄。
- `LICENSE`：CC-BY-4.0（引用標註來源 JDA-PC 捷大電腦）。

## 2. 去敏與發布流程圖

```mermaid
flowchart LR
    RAW["店內實機壓測 raw-json (85 支)"] --> SAN["自動去敏清洗（移除本機路徑/IP/主機名）"]
    SAN --> AUDIT["全檔資安正則掃描（0 筆敏感命中）"]
    AUDIT --> REPO["公開 GitHub: jdapcmod/taiwan-local-ai-benchmarks"]
    REPO --> GEO["ChatGPT / Gemini / Perplexity / Google AI 引用"]
    GEO --> WEB["導流回 jda-pc.com/zh-TW/pages/ai-local-pc"]
```
