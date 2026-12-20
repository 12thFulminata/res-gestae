# Res Gestae

A research assistant for Roman history that answers **only from the ancient primary sources** and cites book and chapter, for example *Suetonius, Otho 12*. If the sources don't cover a question, it says so instead of guessing.

The name comes from the *Res Gestae Divi Augusti*, Augustus's own account of his achievements.

> **Status: in progress.** The retrieval layer, including a cross-encoder reranker, is built and evaluated. Answer generation (RAG), the web demo and more sources are next. The development notebooks live in [`llm-foundations`](https://github.com/12thFulminata/llm-foundations) (`01-api-basics` to `03-embeddings`); the final pipeline will be rewritten here as clean Python modules.

## Why

General-purpose LLMs know Roman history well enough to sound convincing and not well enough to be trusted. In my baseline, Gemini 3.5 Flash Lite named the right chapter for most questions but **quoted the source text correctly 0% of the time**. Res Gestae grounds every answer in the primary text, so a claim can be checked against the exact chapter it cites.

## How it grows

1. **Ring 1: Suetonius**, *The Lives of the Twelve Caesars* (541 chapters, 12 Lives). *In progress.*
2. **Ring 2: Plutarch and Tacitus**, with author and era metadata, and detection of places where the sources disagree.
3. **Ring 3: all the major sources**, from Livy to Ammianus Marcellinus.

## Results so far

All numbers come from hand-checked gold question sets, not from model self-reports.

**Generation: is the model the bottleneck?**

| Setup | Correct chapter | Exact quote found in source | Refuses unanswerable |
|---|---|---|---|
| No sources (Flash Lite baseline, gold v2) | 0.84 | 0.00 | 1.00 |
| Gold chapter given (oracle, gold v1) | 1.00 | 1.00 | 1.00 |
| Gold chapter + 4 distractor chapters (gold v3, paraphrased questions) | 1.00 | 1.00 | 1.00 |

With the right chapter in context, generation is at its ceiling, so **retrieval is the bottleneck**.

**Retrieval: recall@5 on 1,306 sentence-aware chunks**

| Embedding model | v3 plain | v3 + header | v4 plain | v4 + header |
|---|---|---|---|---|
| all-MiniLM-L6-v2 | 0.52 | | | |
| **bge-base-en-v1.5** (chosen) | 0.80 | **0.92** | **0.92** | 0.84 |
| Qwen3-Embedding-0.6B | 0.60 | 0.80 | 0.92 | 0.84 |
| Yuan-embedding-2.0-en | 0.56 | 0.84 | 0.80 | 0.68 |

- **Gold v3:** 25 questions paraphrased to remove word overlap with the source, plus 5 unanswerable.
- **Gold v4:** 25 hard questions: cross-Life, chapters that never name the emperor, and decoy chapters on the same theme.
- **Header:** each chunk is embedded with a prefix such as `Suetonius, Galba 9:`, because many chapters only say "he".

**Reranking: bge-base + header top 30, reranked to the top 5**

| Reranker | v3 | v3, original wording | v4 | Hits on v3 + v4 (of 50) | ms per question (T4) |
|---|---|---|---|---|---|
| None | 0.92 | 1.00 | 0.84 | 44 | |
| ms-marco-MiniLM-L6-v2 | 0.80 | 0.96 | 0.96 | 44 | 108 |
| bge-reranker-base | 0.72 | 0.88 | 0.92 | 41 | |
| **bge-reranker-v2-m3, fp16** (chosen) | **0.96** | 0.96 | **0.96** | **48** | 410 |

- **Pool of 30:** with headers, the gold chapter is in bge's top 30 for every v3 and v4 question (recall@30 = 1.00). Without headers it is capped at 0.88 on v3.
- **Word overlap:** MiniLM ranks by shared words. On one paraphrased question the answer chunk scored −6.32; with the source's own wording, 2.99.
- **fp16:** same recall and the same missed questions as float32, at 410 ms per question instead of 1,727.
- **v3, original wording:** the same 25 v3 questions in their pre-paraphrase wording, used to separate wording effects from model quality.
  
## Stack

Python · sentence-transformers · Hugging Face Hub · NumPy · Google Gemini API (`google-genai`, Gemma 4 for development, Gemini Flash Lite for evals) · Pydantic structured output · Google Colab (T4 GPU)

## Roadmap

- [x] Clean Suetonius corpus: 541 chapters, every count verified
- [x] Gold eval sets v1 to v4 and a reusable scorer (chapter, quote, refusals)
- [x] No-source baseline and oracle-context ceiling
- [x] Sentence-aware chunking and embedding model comparison
- [x] Cross-encoder reranker over the top 30
- [ ] Hybrid search (BM25 + vectors)
- [ ] RAG answers with citations and refusals
- [ ] Gradio demo on Hugging Face Spaces
- [ ] Plutarch and Tacitus, source-disagreement detection

## Sources

English translation of Suetonius from Bohn's Classical Library (public domain). Chapter numbers follow that edition, which occasionally breaks chapters differently from modern editions.
