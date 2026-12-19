# AI Starter Kit

**Same task, different models.** Small Python scripts that run the same job on a cloud model, an open model and a local model, then compare the answers, speed and cost.

This is project 0 of my 12-month AI engineering plan. Each script proves one skill I am learning, and the results table below is filled in from real runs.

## What's inside

| # | Script | Skill it shows | Status |
|---|--------|----------------|--------|
| 01 | `01_prompt_compare.py` | One prompt sent to Gemini and a local model, answers side by side | In progress |
| 02 | `02_structured_output.py` | Getting clean, validated JSON back from each model | Planned |
| 03 | `03_tool_calling.py` | A bot that calls a currency or weather API as a tool | Planned |
| 04 | `04_semantic_search.py` | Embeddings and search over 50 short documents | Planned |
| 05 | `RESULTS.md` | Write-up: same task, three models — cost, speed, quality | Planned |

## Stack

| Part | Tool | Why |
|------|------|-----|
| Language | Python 3.11+ | The common language of AI tooling |
| Cloud model | Google Gemini API (free tier) via `google-genai` | Free to start, strong models |
| Open models | Hugging Face Inference via `huggingface_hub` | Try open models without downloading them |
| Local model | Ollama via `ollama` (optional) | Runs offline on my own machine |
| Config | `python-dotenv` | Keeps API keys out of the code |

The scripts are model-neutral: each one takes the model as a setting, so adding another provider is one small function.

## Quick start

**Windows (PowerShell)**

```powershell
git clone https://github.com/Diyoh/ai-starter-kit.git
cd ai-starter-kit
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env    # then paste your keys into .env
python 01_prompt_compare.py
```

**macOS / Linux**

```bash
git clone https://github.com/Diyoh/ai-starter-kit.git
cd ai-starter-kit
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # then paste your keys into .env
python 01_prompt_compare.py
```

You need a free Gemini API key from Google AI Studio. A Hugging Face token and Ollama are optional; scripts skip any model that isn't set up.

## Results

Filled in from real runs as each script is finished.

| Task | Model | Time (s) | Cost | Notes |
|------|-------|----------|------|-------|
| — | — | — | — | — |

## What I'm learning alongside

- Google Skills generative AI badges
- Hugging Face AI Agents Course

## Licence

[MIT](LICENSE): free to use, copy and change, with credit.

## Author

**Diyoh Shiloh** · Full-stack developer, Buea, Cameroon · [diyoh.github.io](https://diyoh.github.io) · [GitHub](https://github.com/Diyoh)
