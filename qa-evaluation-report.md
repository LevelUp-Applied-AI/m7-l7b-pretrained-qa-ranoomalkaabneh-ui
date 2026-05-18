# QA Evaluation Report

## 1. Dataset Description
The dataset consists of CNN-style news articles paired with fact-based questions and extractive answers. Each example includes a question, a context excerpt from a news article, and a gold answer span. The task evaluates how well a pretrained extractive QA model generalizes to noisy, real-world news text.

## 2. Model
- Model: distilbert-base-cased-distilled-squad  
- Hugging Face URL: https://huggingface.co/distilbert-base-cased-distilled-squad  

## 3. Aggregate Metrics
- Exact Match (EM): 0.34  
- Token F1: 0.46  

The gap between EM and F1 shows that the model frequently retrieves partially correct spans. In many cases, the prediction overlaps with the gold answer but fails to match exactly, suggesting boundary extraction errors rather than completely wrong reasoning.

## 4. Failure-Mode Taxonomy

### Failure Mode 1: Named Entity Mismatch / Wrong Entity Selection
The model sometimes selects a semantically related but incorrect entity from the same context.

Example:
- qid: NEWS_0221_Q5  
- Question: Who is fast-tracking to get married?  
- Gold: Jade Goody  
- Predicted: Tweed  

---

### Failure Mode 2: Overly Long or Narrative Spans Instead of Exact Answer
The model often returns a full descriptive phrase instead of the concise answer span.

Example:
- qid: NEWS_0054_Q1  
- Question: Where will the movie play?  
- Gold: theaters worldwide  
- Predicted: Glendale Forest Lawn Memorial Park  

---

### Failure Mode 3: Boundary / Partial Span or Formatting Noise
The model sometimes includes extra words, punctuation, or incomplete spans, causing EM to drop even when meaning is close.

Example:
- qid: NEWS_0521_Q3  
- Question: What year is the Bureau of Labor Statistics report?  
- Gold: 2008  
- Predicted: (May 2008)  

---

## 5. Domain Judgment
If deployed in a real-world domain such as journalism or enterprise knowledge-base search, this model would be moderately useful but not production-safe. While it performs reasonably in extracting relevant spans, it suffers from entity confusion and span boundary errors that could lead to incorrect factual outputs. I would not ship it for fully automated use; instead, it would be suitable for assistive QA systems where a human verifies answers before publication.