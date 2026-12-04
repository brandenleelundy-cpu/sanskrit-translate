---
title: Sanskrit Translate API
emoji: 📜
colorFrom: yellow
colorTo: red
sdk: docker
app_port: 7860
pinned: false
---

# Sanskrit Translate API

Translation between English and Sanskrit, Hindi, Bengali, Punjabi, Nepali, Tamil (IndicTrans2), Modern Greek (OPUS-MT), Latin and Old English (Qwen 2.5 7B via llama.cpp); other pairs go via English, for the site at
https://brandenleelundy-cpu.github.io/sanskrit-translate/

```
POST /translate
{ "text": "Where is the train station?", "source": "en", "target": "sa" }
→ { "translation": "…", "romanized": "…" }
```

Settings (Space → Settings → Variables and secrets):

| Name | Kind | Purpose |
|---|---|---|
| `HF_TOKEN` | secret | Read token, needed only if the model repo is gated |
| `MODEL_EN_SA` | variable | Swap in your fine-tuned English→Sanskrit model |
| `MODEL_EN_INDIC` | variable | English→other languages model (default: IndicTrans2 en-indic 200M) |
| `MODEL_INDIC_EN` | variable | Indic→English model (default: IndicTrans2 indic-en 200M) |
| `MODEL_EN_EL` / `MODEL_EL_EN` | variable | Greek models (default: Helsinki-NLP opus-mt-tc-big) |
| `LLM_REPO` / `LLM_FILE` | variable | GGUF model for Latin and Old English (default: bartowski/Qwen2.5-7B-Instruct-GGUF, Q4_K_M) |
| `LLM_THREADS` | variable | CPU threads for the LLM (default 4) |
| `TORCH_THREADS` | variable | CPU threads for the other models (default 2) |
| `ALLOWED_ORIGINS` | variable | Comma-separated sites allowed to call the API |
