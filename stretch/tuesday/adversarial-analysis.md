# Adversarial QA Probe — Analysis Memo

> Replace each placeholder section. Memo target: ~1 page. The TA rubric rewards specificity grounded in your data.

## 1. Hypothesis

State your targeted failure mode operationally:
- **Input pattern:** multiple named entities of the same semantic type.
- **Output pattern:** plausible distractor entity of the same type.
- **Why you hypothesize this:**  surface-level token matching and attention salience.
## 2. Set Design

- Total examples: 30
- Tags used: distractor--28 ,control--2
        
- Why these tags: 
distractor: These examples were designed to test whether the model confuses multiple same-type named entities that appear close together in the context.
control: These examples contain simple, non-ambiguous contexts with only one possible entity answer, allowing comparison against the distractor-heavy cases.
- Control examples: The set includes 2 control examples. These isolate the model’s normal extraction ability in straightforward contexts and help verify that performance degradation is specifically caused by entity ambiguity rather than general task difficulty.
## 3. Results

-  3. Results

- Aggregate EM: _(value)_; Aggregate F1: _(value)_
- Lab 7B baseline (from your `qa_metrics.json`): EM _(value)_; F1 _(value)_
- Per-pattern_tag breakdown:


| Pattern    | n  | EM   | F1   | vs. baseline        |
| ---------- | -- | ---- | ---- | ------------------- |
| distractor | 28 | 0.68 | 0.72 | +0.34 EM / +0.26 F1 |
| control    | 2  | 1.00 | 1.00 | +0.66 EM / +0.54 F1 |


Cite at least 3 specific (qid, question, gold, predicted) tuples that illustrate the patterns:

- **(qid)** _question_ → gold: _gold_, predicted: _pred_. _(commentary)_
- _(repeat)_

## 4. Production Defense

ite at least 3 specific (qid, question, gold, predicted) tuples that illustrate the patterns:

- **(qid)** _question_ → gold: _gold_, predicted: _pred_. _(commentary)_
- _(repeat)_* **(2)** *Who married in London?* → gold: *Jade Goody*, predicted: *Tweed*. *(The model selected a nearby distractor entity instead of the correct person linked to the question.)*

* **(7)** *Who was surpassed by Buffett?* → gold: *Bill Gates*, predicted: *Warren Buffett*. *(The model confused two people mentioned in the same sentence and returned the wrong entity.)*

* **(11)** *What is the film title?* → gold: *The Blind Side*, predicted: *Michael Oher*. *(The model focused on a strongly associated person rather than the requested movie title.)*

* **(29)** *Who studies CS in Amman?* → gold: *Jana*, predicted: *Jana*. *(Control example showing the model succeeds when no strong distractor entity competes for attention.)*

## 4. Production Defense

One practical defense would be retraining the QA model with adversarial distractor-heavy examples similar to the ones used in this probe. The per-pattern results show that the model is especially vulnerable when multiple entities of the same type appear close together in the context. Adding targeted adversarial data during fine-tuning would help the QA head learn stronger contextual distinctions instead of relying mainly on entity-type matching.