# Evaluating RAG Retrievers for a University Q&A Assistant — BSc thesis (HSE, 2024)

**Question:** which retriever setup gives a Russian-language university assistant the most relevant context and best answers, and which metrics can tell?

**Context:** the thesis is part of a team project to build an MVP smart voice assistant for HSE students. **My part was the evaluation:** building the test set, implementing the metrics and comparing retriever configurations.

## Method

- **Test set:** 61 question–answer pairs I wrote from HSE student regulations (`data/main_doc.docx`).
- **6 retriever configurations** on the same LLM:

| # | Retriever |
|---|---|
| 1 | bert-base-multilingual-cased + cosine similarity (baseline) |
| 2 | rubert-tiny2 + cosine similarity |
| 3 | rubert-tiny2 + Euclidean distance |
| 4 | Jaccard similarity |
| 5 | Jaccard + lemmatisation + query expansion (YandexGPT) |
| 6 | rubert-tiny2 + cosine + query expansion (YandexGPT) |

- **4 families of metrics:** distance (cosine, Euclidean, Jaccard), ranking (MAP@k, MRR, NDCG), text quality (ROUGE-1/2/L, BERTScore) and LLM-as-judge (GPT-4o and YandexGPT-3 scoring answers).

## Results

- **rubert-tiny2 + cosine (model 2) was the best overall:** BERTScore F1 0.724 vs 0.628 for the multilingual BERT baseline, and the top result on distance and text-quality metrics.
- ROUGE scores were low for every model while BERTScore stayed around 0.7: answers were semantically right but worded differently from the reference, so lexical metrics alone under-rate RAG output.
- Query expansion helped ranking: model 6 had the highest MRR (0.572), but not better answer quality.

## Files

| File | What it is |
|---|---|
| `READY 6 Models.ipynb` | Retrievers, answer generation and all metrics ([Colab](https://colab.research.google.com/drive/1lID08vm59ToCgAJ-BTfuiCbwNbYCtRuA?usp=sharing)) |
| `data/` | Source document and per-model question / context / answer tables |
| `bachelor_thesis_rag_evaluation.pdf` | Thesis |
| `thesis_defence_slides.pdf` | Defence slides |

Running the notebook needs a YandexGPT API key (not included).

**Stack:** Python · Hugging Face Transformers (rubert-tiny2, mBERT) · scikit-learn · NLTK · pymorphy2 · ROUGE · BERTScore · YandexGPT API
