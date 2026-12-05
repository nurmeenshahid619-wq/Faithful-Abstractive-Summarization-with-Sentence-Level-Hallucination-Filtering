# Faithful Summarization with Hallucination Filtering (Group 5)
MSDS NLP Course, Fall 2026

Members: Nurmeen Shahid (26L-8010), Zahra Qaisar (26L-8024), Ayesha Mazhar (26L-8005), Kainat Bashir (26L-8026)

## Pipeline
BART baseline summary -> sentence-level verifier (retrieval + NLI) -> FLAN-T5 rewrites only flagged
sentences (max 2 retries) -> independent NLI judge + ROUGE / BERTScore / Faithfulness Index.

## How to run
1. `pip install -r requirements.txt`
2. Open the notebook and run all cells top to bottom (GPU recommended).
3. Outputs are written to `data/`, `figures/`, `tables/` and `human_eval/`.

## Folders
- data/      test sets (100 docs per dataset), summaries, verifier/judge scores, correction logs
- figures/   all report figures (PDF + PNG)
- tables/    LaTeX tables used in the report
- human_eval/ blinded rating sheet, answer key and rater files
