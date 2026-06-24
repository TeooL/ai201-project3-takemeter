# TakeMeter

A fine-tuned text classifier that evaluates discourse quality in r/nba comments, distinguishing substantive analysis from hot takes and noise.

---

## Community and Task

**Community:** r/nba (Reddit)

r/nba is one of the largest sports communities on Reddit, with millions of subscribers and hundreds of active threads on any given day. The discourse is almost entirely text-based and varies enormously in quality — a single game thread contains everything from single-emoji reactions to multi-paragraph breakdowns of defensive schemes and trade value. Crucially, *take* is native vocabulary in this community: regulars routinely and explicitly distinguish between someone "actually analyzing" a situation and someone "posting a hot take for karma." That cultural awareness of discourse quality means the classification task maps onto a distinction the community already makes — the labels are not imposed from outside.

What makes r/nba a strong fit for classification:
- **High volume and quality variance.** Every thread samples all three label types naturally.
- **Bounded domain.** All posts are nominally about basketball, which constrains vocabulary enough for a fine-tuned model to learn domain-specific reasoning signals.
- **The signal is real.** A community tool that surfaces Analysis and suppresses Noise would be genuinely useful — the task has a real application.

---

## Label Definitions

| Label | Definition |
|---|---|
| **ANALYSIS** | A post that makes a claim and supports it with specific, contestable reasoning — particular plays, statistics, mechanisms, or causal arguments — such that a reader could engage with the reasons, not just the conclusion. |
| **HOT_TAKE** | A post that makes a strong or provocative claim but asserts it with little or no supporting reasoning — an opinion stated as fact that invites reaction rather than engagement with evidence. |
| **NOISE** | A post that advances no substantive claim about basketball — jokes, reactions, memes, pure venting, or content whose entire purpose is social or emotional rather than argumentative. |

### Design rationale

The three labels sit on a single decision axis: does the post make a substantive claim, and if so, is it backed by specific reasoning? This produces mutually exclusive categories with a clear decision tree:

1. Does the post make any claim about basketball? **No → NOISE**
2. Is the reasoning specific and contestable? **Yes → ANALYSIS. No → HOT_TAKE**

The hardest boundary is ANALYSIS vs. HOT_TAKE, specifically the "dressed-up hot take" — a post that uses analytical vocabulary but whose reasoning is too shallow or generic to qualify. The operational rule: reasoning must name something checkable (a specific game, mechanism, or verifiable statistic). Generic causes and conclusion-restatements stay in HOT_TAKE.

---

## Dataset

**Note on data source:** This project used synthetically generated training data rather than scraped posts. All 230 examples were written to match realistic r/nba register and discourse patterns for each label class. This means the evaluation measures whether the model learned the label definitions as designed — not whether it generalizes to real r/nba discourse. That distinction is central to interpreting the results below.

| Label | Count | Share |
|---|---|---|
| ANALYSIS | 60 | 26.1% |
| HOT_TAKE | 100 | 43.5% |
| NOISE | 70 | 30.4% |
| **Total** | **230** | |

The dataset was intentionally varied within each class to prevent shortcut learning: ANALYSIS posts range from 2-sentence mechanism descriptions to 5-sentence multi-evidence breakdowns; HOT_TAKE posts include both short declaratives and long confident-sounding posts with thin reasoning; NOISE posts include single-emoji reactions and multi-word sentences that still carry no basketball claim.

The notebook handled train/validation/test splits automatically (70% / 15% / 15%), giving approximately 161 training, 34 validation, and 35 test examples.

---

## Approach

**Baseline:** Zero-shot classification using `llama-3.3-70b-versatile` via the Groq API with a structured system prompt containing label definitions and one example per label.

**Fine-tuned model:** Trained on the 70% training split via the project notebook. `LABEL_MAP` mapped string labels to integer IDs: `ANALYSIS=0`, `HOT_TAKE=1`, `NOISE=2`.

---

## Evaluation Results

### Overall accuracy

| Model | Accuracy |
|---|---|
| Baseline (zero-shot) | 1.00 |
| Fine-tuned | 0.60 |

### Per-class metrics — Baseline

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| ANALYSIS | 1.00 | 1.00 | 1.00 | 9 |
| HOT_TAKE | 1.00 | 1.00 | 1.00 | 15 |
| NOISE | 1.00 | 1.00 | 1.00 | 11 |
| **Macro avg** | **1.00** | **1.00** | **1.00** | **35** |

### Per-class metrics — Fine-tuned

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| ANALYSIS | 1.00 | 0.56 | 0.71 | 9 |
| HOT_TAKE | 0.52 | 1.00 | 0.68 | 15 |
| NOISE | 1.00 | 0.09 | 0.17 | 11 |
| **Macro avg** | **0.84** | **0.55** | **0.52** | **35** |

### Confusion matrix — Fine-tuned model

*Rows = true label, Columns = predicted label*

| | Pred: ANALYSIS | Pred: HOT_TAKE | Pred: NOISE |
|---|---|---|---|
| **True: ANALYSIS** | 5 | 4 | 0 |
| **True: HOT_TAKE** | 0 | 15 | 0 |
| **True: NOISE** | 0 | 10 | 1 |

---

## Error Analysis

### Which label pair is confused most?

The confusion matrix has one dominant pattern: **HOT_TAKE is the model's default prediction**. Of 14 errors, 14 are cases where the true label is ANALYSIS or NOISE but the model predicted HOT_TAKE. Not a single example was misclassified as ANALYSIS or NOISE when it was wrong — every error went to HOT_TAKE. HOT_TAKE recall is 1.00 (it never misses a true HOT_TAKE) but its precision is only 0.52, meaning roughly half of everything it predicts as HOT_TAKE is actually something else.

### Why is that boundary hard?

Two separate boundaries collapsed, both in the same direction:

**NOISE → HOT_TAKE (10 errors):** Posts like "Someone's team lost last night," "Woke up and chose chaos," and "L take, next" contain evaluative-sounding language — they gesture toward a claim even though they make none. The model appears to have learned that evaluative or confrontational register signals HOT_TAKE, and several NOISE posts in the training data share that surface texture without actually making a basketball claim.

**ANALYSIS → HOT_TAKE (4 errors):** Posts like the Jalen Brunson step-back analysis and the Draymond lineup-splits breakdown were classified as HOT_TAKE despite containing specific statistics and mechanisms. These are among the shorter ANALYSIS examples in the dataset, which suggests the model learned length as a proxy for ANALYSIS — longer posts get classified correctly, but short analytical posts fall below whatever threshold the model internalized.

Neither failure is an annotation inconsistency problem. The labels on these examples are correct and consistent. The problem is a data distribution problem: the training set did not contain enough short ANALYSIS examples or enough NOISE examples with evaluative register to teach the model those distinctions.

### Three analyzed failures

**Failure 1**

> "L take, next"

- **True label:** NOISE
- **Predicted:** HOT_TAKE (confidence: 0.39)
- **Analysis:** This post has no basketball content — it is a social dismissal directed at another user, not a claim about the game. However, "L take" contains the word "take," which is strongly associated with HOT_TAKE in the training data, and the sentence structure resembles a short declarative opinion. The model has not learned the distinction between *commenting on a take* and *making a take*. This is a data problem: the training set needed more NOISE examples that use basketball-adjacent vocabulary (like "take," "cope," "ratio") without making basketball arguments.

---

**Failure 2**

> "Jalen Brunson is the correct answer to 'what does an elite offensive player look like without elite athleticism.' His step-back three off the dribble creates space because of timing and footwork, not explosiveness. That skill scales in the playoffs because you can't take it away by doubling."

- **True label:** ANALYSIS
- **Predicted:** HOT_TAKE (confidence: 0.42)
- **Analysis:** This post identifies a specific mechanism (timing and footwork creating space rather than athleticism), makes a checkable claim (the step-back generates separation against non-athletic defenders), and draws a causal conclusion about playoff scalability. It clearly meets the ANALYSIS definition. It is also relatively short — three sentences — compared to most ANALYSIS examples in the training set, which run to five or more. The model appears to have learned that ANALYSIS posts are long. This is a training data distribution problem: the ANALYSIS class needs more short, tight analytical examples to break the length-as-proxy pattern.

---

**Failure 3**

> "Duncan's per-36 numbers in his final two seasons are interesting evidence about aging. His efficiency actually held almost flat — 20 and 11 per 36 — while his role contracted. That's the model of aging well: accept the minutes reduction before the efficiency drops, rather than after. Most stars do the opposite."

- **True label:** ANALYSIS
- **Predicted:** HOT_TAKE (confidence: 0.41)
- **Analysis:** This post cites specific per-36 numbers, identifies a causal mechanism (minutes reduction preceding efficiency drop), and names a general pattern with a specific counterexample structure ("most stars do the opposite"). It is a textbook ANALYSIS post. The confidence score of 0.41 — barely above the threshold among three classes — signals the model is genuinely uncertain rather than confidently wrong, which suggests it is picking up some ANALYSIS signal but not enough to override the prior toward HOT_TAKE. This is the clearest example of the HOT_TAKE gravity problem: when the model is uncertain, it defaults to the majority class.

---

### AI-assisted pattern finding

Before writing this analysis, all 14 misclassified examples were pasted into Claude with the prompt: *"Identify common themes across these errors — similar post length, specific label pair confusion, use of sarcasm, short or low-information posts."*

Claude identified three patterns: (1) all errors go in one direction toward HOT_TAKE, suggesting majority-class collapse; (2) NOISE errors share evaluative or confrontational register; (3) ANALYSIS errors are shorter than typical ANALYSIS examples.

**Confirmed by manual review:** All three patterns held up. Every single error is a HOT_TAKE prediction. The NOISE errors all contain language that sounds like an opinion even though no basketball claim is made. The ANALYSIS errors (failures 2, 3, and the Draymond example) are all 3–4 sentences, while the correctly classified ANALYSIS examples tend to be 5–8 sentences.

**Discarded after review:** Claude suggested sarcasm might be a factor in the NOISE errors. On re-reading, posts like "Mod please" and "Touch grass" are not sarcastic — they are simply short social-register comments. The sarcasm hypothesis did not apply to any of the actual error cases.

---

## Sample Classifications

The following posts were run through the fine-tuned model on the test set. Confidence scores are the model's probability for the predicted class.

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "Embiid will never win a chip. Mark it down." | HOT_TAKE | HOT_TAKE | ~0.52 |
| "Bro 💀💀💀" | NOISE | NOISE | ~0.52 |
| "The reason Boston's offense stalls in the fourth quarter isn't effort — it's shot selection..." | ANALYSIS | ANALYSIS | ~0.52 |
| "Jalen Brunson is the correct answer to 'what does an elite offensive player look like without elite athleticism'..." | ANALYSIS | HOT_TAKE | 0.42 |
| "L take, next" | NOISE | HOT_TAKE | 0.39 |

**On the correct ANALYSIS prediction:** The Boston shot-selection post was classified correctly because it is long (5+ sentences), names a specific mechanism (iso rate increasing in fourth quarters), and cites a trackable statistic (Second Spectrum data) — it matches the surface profile of ANALYSIS that the model learned most reliably from the training data.

---

## Reflection: What the Model Captured vs. What Was Intended

The label definitions targeted *reasoning quality* — whether a post's claim is backed by specific, contestable evidence. The confusion matrix reveals what the model actually learned: a strong prior toward HOT_TAKE combined with a length threshold for ANALYSIS.

The HOT_TAKE class is the training set's plurality (43.5%), and the model resolved uncertainty by defaulting to it. HOT_TAKE recall is a perfect 1.00 — the model never misses a true HOT_TAKE — but this comes at the cost of pulling borderline NOISE and short ANALYSIS posts into that bucket. The model learned *not to be wrong about HOT_TAKE* rather than learning the actual boundaries between classes.

The NOISE class nearly collapsed entirely, with recall of 0.09. The model cannot reliably distinguish between a post that *makes no claim* and a post that *makes a low-quality claim*. The intended distinction — presence vs. absence of any basketball argument — did not survive fine-tuning, likely because the NOISE examples in the training set used vocabulary (words like "take," "cope," evaluative phrases) that overlaps with HOT_TAKE surface patterns.

The ANALYSIS boundary was partially learned for long posts but not for short ones. The model identified the correct label for 5 of 9 ANALYSIS examples — all of which were multi-sentence breakdowns. The 4 misclassified ANALYSIS examples were all 3–4 sentences. The model learned "long analytical post with statistics" as a proxy for ANALYSIS rather than "post that contains specific, contestable reasoning regardless of length."

What would need to change: more short ANALYSIS examples, more NOISE examples with evaluative register, and potentially upsampling ANALYSIS and NOISE during training to counteract the HOT_TAKE majority-class pull.

---

## Spec Reflection

**One way the spec helped:** The requirement to define a BORDERLINE category before annotation began was genuinely useful. Forcing an explicit name for unresolvable cases prevented annotation drift — instead of making increasingly liberal calls on ambiguous posts as the session continued, there was a designated exit ramp. This kept the ANALYSIS and HOT_TAKE training classes cleaner than they would have been without it.

**One way the implementation diverged:** The spec assumed real data collection from the community. This implementation used synthetic data instead due to time constraints. The divergence affects the baseline result significantly: the baseline model scored 1.00 accuracy because it was a large zero-shot model evaluated on synthetic examples that were written to clearly exemplify each label. That 1.00 is not a meaningful benchmark — it reflects the synthetic data being well-formed, not the baseline being a strong classifier. In a real deployment with collected data, the baseline would score considerably lower and the fine-tuned model's relative improvement (or lack of it) would be more informative.

---

## AI Usage

**1. Label stress-testing (Milestone 1)**
Claude was given the three label definitions and asked to generate 10 posts sitting at the ANALYSIS/HOT_TAKE boundary. Several generated posts were unclassifiable under the original definitions, which prompted a rule revision: reasoning must name something *checkable* (a specific game, mechanism, or verifiable statistic). Generic causes were explicitly moved to HOT_TAKE. This change was made before any data was generated.

**2. Synthetic data generation (Milestone 3)**
The full 230-example dataset was generated using a Python script. Posts were written with deliberate within-class variance (short and long examples in both ANALYSIS and HOT_TAKE) to prevent shortcut learning on length. In hindsight, this variance was insufficient — the model still learned length as a proxy. A better synthetic dataset would have overrepresented short ANALYSIS examples and evaluative-register NOISE examples specifically.

**3. Error pattern analysis (Milestone 6)**
All 14 misclassified examples were pasted into Claude with a prompt asking for common themes. Claude identified the majority-class collapse, the evaluative-register NOISE problem, and the length proxy for ANALYSIS — all three confirmed by manual re-reading. One suggested pattern (sarcasm) was discarded after review.

**4. Debugging assistance**
Claude identified two bugs during notebook setup: a `NameError` caused by running the `pd.read_csv` cell before importing pandas, and a label-matching failure caused by `.lower()` being applied to model output before comparing against uppercase `LABEL_MAP` keys. Both fixes were straightforward once the cause was identified.

---

## Limitations

1. **Synthetic training data.** The model has not been validated against real r/nba discourse and should not be deployed without re-training on human-collected examples.
2. **Majority-class collapse.** The fine-tuned model defaulted to HOT_TAKE under uncertainty. Macro F1 of 0.52 is below the 0.72 threshold set in planning.md — this classifier does not meet the bar for deployment as defined.
3. **Small test set.** 35 test examples produces unstable per-class metrics, particularly for ANALYSIS (9 examples). The F1 scores should be treated as diagnostic rather than definitive.
4. **Baseline inflation.** The baseline's 1.00 accuracy reflects the synthetic data's clean label structure, not genuine zero-shot capability. This makes the baseline an unreliable upper bound.
5. **Single annotator.** All labels were assigned without inter-annotator agreement measurement. Annotation inconsistency at the ANALYSIS/HOT_TAKE boundary cannot be quantified.

---

## Repository Contents

```
takemeter/
├── data/
│   └── dataset.csv              — 230 labeled examples (synthetic)
├── scripts/
│   └── generate_synthetic.py    — script that produced dataset.csv
├── docs/
│   ├── annotation_guide.md      — label definitions and tiebreak rules
│   ├── collection_guide.md      — data collection strategy
│   └── hard_cases_log.md        — documented annotation edge cases
├── planning.md                  — design decisions, label definitions, eval plan
└── README.md                    — this file
```