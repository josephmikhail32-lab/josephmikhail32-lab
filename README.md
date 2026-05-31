# Joseph Mikhail

I build systems where AI handles the judgment calls and deterministic code handles everything else.

Three domains: **automated trading**, **content business automation**, and **local AI infrastructure**. All three projects share the same design pattern — fetch/filter with code, classify/decide with LLMs, gate on confidence before any irreversible action, log everything.

---

## Projects

### [Alpaca Intraday Trading Agent](https://github.com/josephmikhail32-lab/alpaca-trading-agent)
Autonomous Python trading system on Alpaca paper. Five intraday strategies gated by a real-time regime classifier (ADX + ATR ratio + VIX). LLM signal validation through a 5-provider cascade — Cerebras → Gemini → Groq — without dropping requests. 14-table SQLite schema, Monte Carlo backtester, Streamlit dashboard, Telegram bot interface.

`Python` `Alpaca SDK` `Streamlit` `SQLite` `LLM cascade` `multi-provider`

---

### [Brand Deal Email Auto-Triage](https://github.com/josephmikhail32-lab/brand-deal-triage)
Self-hosted n8n workflow that triages inbound brand-deal email for a TikTok creator business. Polls Gmail at 8am, filters spam by regex, classifies surviving emails into 5 categories + sender tier with Groq Llama 3.3 70B, drafts replies in my voice, auto-sends at confidence ≥ 0.75, creates Gmail drafts for the rest. Saves ~1 hour/day.

`n8n` `Gmail API` `Groq` `OAuth2` `JSONL audit log`

---

### [Custom Dual-GPU Inference Rig](https://github.com/josephmikhail32-lab/dual-gpu-inference-rig)
RTX 3060 12GB + RTX 2070 8GB workstation built to run Flux Dev diffusion and quantized LLMs locally. Dual-PSU sync relay to handle transient load spikes. Documents the PCIe lane tradeoffs, ComfyUI flags, PyTorch multi-GPU config, and thermal management that took 9°C off the 2070 and eliminated throttling. ~$1.5k build vs ~$3.5k prebuilt equivalent.

`PyTorch` `ComfyUI` `Flux Dev` `PuLID` `llama.cpp` `hardware`

---

### [MorphUGC Creation LLC — Content Automation](https://github.com/josephmikhail32-lab/morphugc-llc)
LLC running TikTok affiliate content for supplement and wellness brands. Custom tooling: a competitor intelligence scraper (yt-dlp + Claude classifies every video by hook type, format, product category, performance tier → strategy report), a watermark-free cross-post downloader, and the email triage workflow above. The engineering and the business share the same architecture.

`yt-dlp` `Claude API` `TikTok` `pandas` `content automation`

---

## Design Pattern

Every project here follows the same structure:

```
deterministic fetch / filter
          │
          ▼
     LLM classify / decide
          │
          ▼
  confidence gate
  (auto-act vs. human review)
          │
          ▼
     audit log
```

The LLM handles judgment. The code handles everything that can be made deterministic. Nothing irreversible happens without a confidence check.

---

## Stack Across Projects

Python 3.12 · Alpaca SDK · n8n · Groq · Cerebras · Gemini · Claude API  
SQLite · yfinance · pandas-ta · Streamlit · Plotly · yt-dlp  
PyTorch · ComfyUI · Flux Dev · PuLID · llama.cpp · apscheduler
