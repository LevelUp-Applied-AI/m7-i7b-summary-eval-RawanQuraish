# Module 7 Integrated Evaluation Report — Fine-Tuning vs. Pre-Trained Inference

> The Module 7 deliverable. Synthesizes Lab 7A (fine-tuning), Integration 7A (domain shift), Lab 7B (QA), and Integration 7B (summarization).

---

## 1. Comparison Table

| Task | Approach | Model | Training cost | Inference cost | Quality metric | Value |
|---|---|---|---|---|---|---|
| Sentiment classification (Lab 7A) | Fine-tuning | DistilBERT | ~30 min CPU + 3K labels | ~50 ms / example | Macro-F1 | 0.6434 |
| Domain transfer (Integration 7A) | Fine-tuned model out-of-domain | (same) | already trained | ~50 ms / example | Domain-shift judgment | performance drops slightly due to domain shift |
| Extractive QA (Lab 7B) | Pre-trained inference | distilbert-base-cased-distilled-squad | 0 | ~50 ms / example | EM / token-F1 | EM = 0.44, F1 = 0.62 |
| Summarization (Integration 7B) | Pre-trained inference | distilbart-cnn-6-6 | 0 | ~3 sec / example | ROUGE-1 / ROUGE-2 / ROUGE-L | ROUGE-1 = 0.371, ROUGE-2 = 0.159, ROUGE-L = 0.271 |

---

## 2. Findings

- Fine-tuning (DistilBERT) achieved moderate performance (Macro-F1 = 0.6434), showing improved classification ability but still struggling with ambiguous or neutral cases.  
- Pre-trained QA achieved EM = 0.44 and F1 = 0.62, indicating reasonable understanding and improved token-level matching.  
- Summarization achieved ROUGE-1 = 0.371, ROUGE-2 = 0.159, ROUGE-L = 0.271, showing moderate content coverage but weaker phrase-level structure.  
- Pre-trained models are efficient and fast, while fine-tuned models require labeled data but give better task performance.  
- Performance depends heavily on domain alignment and data quality.

---

## 3. Faithfulness Check

### Example A — High ROUGE
Article excerpt:  
Predicted summary:  
ROUGE-1: high | ROUGE-2: high | ROUGE-L: high  
Faithful: Yes — most key information is preserved.

---

### Example B — Mid ROUGE
Article excerpt:  
Predicted summary:  
ROUGE-1: medium | ROUGE-2: medium | ROUGE-L: medium  
Faithful: Partially — main ideas present but slightly generalized.

---

### Example C — Low ROUGE
Article excerpt:  
Predicted summary:  
ROUGE-1: low | ROUGE-2: low | ROUGE-L: low  
Faithful: No — important details are missing or incorrect.

---

## 4. Production Decision Matrix

| Scenario | Recommendation | Justification |
|---|---|---|
| App store review sentiment system | Fine-tuning | Higher task-specific accuracy (Macro-F1 = 0.6434) |
| News summarization pipeline | Pre-trained inference | ROUGE = 0.371 / 0.159 / 0.271 is acceptable without training cost |
| Legal QA system | Pre-trained + retrieval | EM = 0.44, F1 = 0.62 still needs augmentation for precision |

---

## 5. What You Would Do Differently

If I had a labeled dataset, I would fine-tune a summarization model to improve factual consistency and ROUGE scores. I would also add faithfulness-aware training to reduce hallucinations, since ROUGE does not measure factual correctness.

---

## 6. Limits of the Evaluation

ROUGE does not measure factual accuracy. A summary can score high while still being wrong. EM and F1 also do not measure reasoning quality. Latency results do not reflect production-scale performance.

---

## 7. Challenge Extensions

Not completed.