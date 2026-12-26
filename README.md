# 💊 PillSense — AI Medicine Leaflet Assistant

PillSense answers questions about medicines **only from their leaflets**, in Arabic (Egyptian dialect) or English, and can identify a medicine from a photo of its box. It is a retrieval-augmented generation (RAG) project built around Google Gemini.

> ⚠️ **Disclaimer:** PillSense is an educational project. It is not a substitute for a doctor or pharmacist, and it never invents doses — if the answer is not in the leaflet, it says so.

## How it works

1. **Name unification** — Egyptian brand names and Arabic names (e.g. بنادول, Cataflam, Augmentin) are mapped to one generic name via `config/brands.json`, with dose/form stripping and typo tolerance (`paracetmol` → `paracetamol`).
2. **Leaflet knowledge base** — one plain-text leaflet per drug in `data/` (10 drugs: paracetamol, ibuprofen, aspirin, amoxicillin, warfarin, omeprazole, metformin, diclofenac, cetirizine, atorvastatin), each split into sections (Uses / How to take / Warnings / Side effects / Interactions) → 50 chunks.
3. **Retrieval** — chunks are embedded with `gemini-embedding-001`; a question retrieves the most relevant sections, optionally restricted to the drugs mentioned.
4. **Grounded answer** — Gemini answers using only the retrieved excerpts, cites its sources (`drug | section`), replies in the question's language, and checks both leaflets for interaction questions.
5. **Image identification** — a vision model reads the brand/generic name off a medicine-box photo, which is then normalized and fed into the same pipeline.
6. **UI** — a Gradio interface with image upload, question box, answer, detected medicine and sources.

## Example questions

- ينفع آخد بروفين مع وارفارين؟
- What is the maximum daily dose of paracetamol?
- إيه أعراض الأوجمنتين الجانبية؟
- Upload a box photo and ask: ينفع آخده مع وارفارين؟

## Run it

```bash
pip install -r requirements.txt
export GEMINI_API_KEY="your-key"   # get one from Google AI Studio; never commit it
```

Then open `PillSense.ipynb` and run it top to bottom. The notebook reads the leaflets from the fixed `data/` folder (no manual upload step), regenerates the synthetic test box images in `test_images/`, runs the test questions, and launches the Gradio UI at the end.

## Project structure

```
PillSense.ipynb      # full pipeline: normalization → RAG → assistant → Gradio UI
data/                # medicine leaflets (one .txt per generic drug)
config/brands.json   # brand / Arabic name → generic name mapping
requirements.txt
```

## Tech stack

Python · Google Gemini (generation, vision, embeddings) · NumPy (cosine-similarity retrieval) · Pillow · Gradio

## Author

Ahmed Kamal Youssef — [github.com/ahmedkemo99](https://github.com/ahmedkemo99)
