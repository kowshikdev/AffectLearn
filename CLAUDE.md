# CLAUDE.md — AffectLearn

## What this is

A sentiment-aware adaptive STEM tutor. Adapts explanations, quiz difficulty, and
instructional tone to the learner's detected emotional state, using multimodal
signals (text sentiment, speech, facial affect) plus RAG over OpenStax textbooks.

## Stack

FastAPI · Next.js + TypeScript · Supabase · PyTorch / transformers / PEFT (LoRA) ·
RoBERTa (text sentiment) · Whisper (speech) · FER2013 CNN (facial) ·
FAISS (retrieval) · Google Cloud TTS

## Layout

- `backend/` — FastAPI server, model code, `supabase_client.py`
- `frontend/` — Next.js app (32 `.tsx`)
- Model weights committed: final LoRA adapter only (`backend/model/lora-tinyllama-stem-10k/`);
  the intermediate `checkpoint-*` folders were removed from HEAD (still in history)

## Running

```bash
cd backend && pip install -r requirements.txt && uvicorn main:app --reload
cd frontend && npm install && npm run dev
```

Needs Supabase credentials and a Google Cloud TTS service account.

## Known issues

- **The model layer is the obsolete part.** LoRA-tuned TinyLLaMA was a reasonable
  2025 choice; today a small instruction-following model with good prompting
  beats it at a fraction of the complexity. The fine-tuning pipeline, the
  committed adapters, and `peft==0.7.1` can all likely go.
- Deps pinned to late-2023 / early-2024 (`torch==2.1.2`,
  `transformers==4.36.2`, `fastapi==0.104.1`). Expect a real upgrade pass.
- No tests, no CI. Code is MIT; the LoRA adapter is non-commercial (SciQ is CC BY-NC), see README.
- Model weights in git — move to LFS or drop them.

## What's worth keeping

The *pedagogy* is the contribution, not the model plumbing: emotion→difficulty
adaptation, the RAG-over-OpenStax grounding, and the feedback loop that tunes
future interactions. Rebuild the model layer underneath and that design survives.

## Ethical note

Webcam-based affect inference on students is sensitive, and emotion recognition
in education is restricted under the EU AI Act. Any serious version needs
explicit consent flows, an opt-out that doesn't degrade the product, and honest
documentation of FER accuracy limits across demographics.
