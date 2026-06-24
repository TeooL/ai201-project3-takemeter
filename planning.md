# TakeMeter — Project Planning
**Project:** Fine-tuned text classifier for discourse quality in r/nba  
**Milestone:** 1 — Community selection, label design, and evaluation plan

---

## 1. Community

**Chosen community:** r/nba (Reddit)

r/nba is one of the largest sports communities on Reddit, with several million subscribers and hundreds of active threads on any given day during the season or offseason. The discourse is almost entirely text-based — comments range from single-sentence reactions to multi-paragraph breakdowns of defensive schemes, trade value, and historical comparisons. Crucially, *take* is native vocabulary there: regulars routinely distinguish between someone "actually analyzing" a situation and someone "posting a hot take for karma." That cultural awareness of discourse quality means the classification task maps onto a real distinction the community already makes — the labels are not being imposed from outside.

What makes r/nba a strong fit for classification specifically:

- **High volume.** There are enough posts and comments to collect 200+ labeled examples without scraping across multiple time periods.
- **Genuine quality variance.** A single game thread contains everything from "LeBron cooked 🔥🔥" to a 400-word breakdown of how the Nuggets' second-unit defensive rotations broke down in the fourth quarter. That range is the signal.
- **Bounded domain.** All posts are nominally about basketball, which constrains the vocabulary enough that a fine-tuned model can learn domain-specific reasoning signals (e.g., references to specific plays, positions, or statistics correlate with Analysis; hyperbolic present-tense declarations correlate with Hot Take).
- **Public and scrapeable.** Reddit's API (or Pushshift archives, or manual collection) provides clean plaintext at scale.

---

## 2. Label Definitions and Examples

The label scheme uses a single decision axis: **does the post make a substantive claim, and if so, is it backed by specific, contestable reasoning?** This produces three mutually exclusive labels.

### Label 1: ANALYSIS

**Definition:** A post that makes a claim or evaluation and supports it with specific, contestable reasoning — particular plays, statistics, mechanisms, or causal arguments — such that a reader could engage with the *reasons*, not just the conclusion.

**Example A:**
> "People calling for trading Edwards are overreacting. The half-court problem isn't him — Minnesota is near the bottom of the league in screen-assist possessions this season. He's getting doubled before he can create because there's no off-ball movement to occupy the weak-side help. Fix the spacing before you blame your franchise player."

*Why this is Analysis:* The post identifies a specific mechanism (lack of screen-assist possessions → early doubles), cites a checkable fact (bottom of league in that category), and provides a causal chain someone could dispute.

**Example B:**
> "Jokic's passing efficiency comes from timing the help defender's eyes, not just court vision. He holds the ball at the elbow until the weak-side defender commits to rotating, then hits Gordon in exactly the gap that rotation created. That's why Gordon's cuts look so easy — it's a designed two-man action, not instinct."

*Why this is Analysis:* The post names a specific two-player mechanism, describes a checkable sequence of events (hold → rotation → gap), and makes a claim that can be confirmed or refuted by watching film.

---

### Label 2: HOT TAKE

**Definition:** A post that makes a strong or provocative claim but asserts it with little or no supporting reasoning — an opinion stated as fact that invites reaction rather than engagement with evidence.

**Example A:**
> "Embiid will never win a chip. Injury-prone, mentally fragile, disappears when it matters. Mark it down."

*Why this is a Hot Take:* Three descriptors are offered as self-evident truths; none are grounded in specific events or evidence someone could examine.

**Example B:**
> "Prime T-Mac over prime Kobe and it's not close. T-Mac was the more complete offensive player and anyone who disagrees didn't watch the early 2000s."

*Why this is a Hot Take:* The claim is strong and the poster has strong conviction, but "more complete offensive player" is offered without any supporting breakdown. The dismissal of disagreement ("didn't watch") substitutes for reasoning.

---

### Label 3: NOISE

**Definition:** A post that advances no substantive claim about basketball — jokes, single-word reactions, memes, pure venting, off-topic chatter, or content whose entire purpose is social/emotional rather than argumentative.

**Example A:**
> "Bro 💀💀💀"

*Why this is Noise:* No claim, no reasoning, no subject — purely a reaction.

**Example B:**
> "ratio + you're a Lakers fan"

*Why this is Noise:* A social move (ratio attempt) with an ad hominem. No basketball content whatsoever.

---

## 3. Hard Edge Cases

### Primary edge case: The dressed-up hot take

The hardest category of post is one that has the *form* of Analysis — it mentions a stat, offers a cause, or uses analytical vocabulary — but the reasoning is too shallow, cherry-picked, or circular to constitute real support. Examples:

> "Luka's defense being a problem is overrated. He's roughly -2 on D but +8 on O, net positive, so who cares."

This looks like Analysis (it cites a number and draws a conclusion) but it's a single cherry-picked stat wielded dismissively, with no engagement with how that net value was calculated or what context makes it informative or misleading.

> "The Celtics are frauds — they padded their record against a weak East and they'll get exposed in the Finals."

This offers a reason ("weak East") but the reason is a gesture, not a checkable detail. No opponent is named, no strength-of-schedule figure is cited, no mechanism for being "exposed" is specified.

**Operational rule for handling this during annotation:**

For a post to qualify as Analysis, the reasoning must be **specific and contestable**: it names particular games, plays, mechanisms, or statistics that a reader could verify or push back on. Generic causes ("weak schedule"), conclusion-restatements ("he's clutch because he hits big shots"), and one-stat dismissals stay in Hot Take.

When a post sits genuinely on this seam and the rule doesn't resolve it cleanly, it goes into a separate `BORDERLINE` bucket during annotation. That bucket is **not used for training**. It is held out as a dedicated evaluation slice — reporting accuracy on borderlines separately from the main eval is exactly the kind of honest failure analysis this project requires.

### Secondary edge case: One-line Hot Take vs. Noise

Posts like "LeBron is washed" feel like noise (no effort, no reasoning) but they *do* advance a claim about a player. By definition that is a Hot Take, not Noise. The tiebreak rule: if a post contains a named subject and a predicate that evaluates the subject, it is at minimum a Hot Take, regardless of how brief or unsubstantiated it is. Noise is reserved for posts with no evaluative claim at all.

### Third edge case: Trained On synthetic data

The test-set evaluation will measure whether the model learned the label definitions, not whether it generalizes to real r/nba discourse.
---

## 4. Data Collection Plan

### Sources

- **Primary:** Reddit API (PRAW) or manual collection from r/nba. Comment threads from game threads, trade discussions, and "film breakdown" posts naturally sample all three label types.
- **Secondary:** If volume is short, Pushshift historical archives or manual browsing of top-voted comments from the past 30 days.

### Target counts per label

| Label | Target | Rationale |
|---|---|---|
| ANALYSIS | 70 | Substantive posts are rarer; this sets a realistic ceiling |
| HOT TAKE | 90 | The dominant post type in r/nba; naturally overrepresented |
| NOISE | 70 | Common but easy to identify quickly |
| BORDERLINE (held out) | 20–30 | Collected opportunistically; not used in training |
| **Total** | **230–260** | Buffer above 200 to allow for annotation disagreements and discards |

### Sampling strategy

Do not collect only from one thread type. Sample across:
- Game threads (high Noise and Hot Take density)
- Trade discussion threads (moderate Analysis and Hot Take mix)
- "Change my mind" or "unpopular opinion" threads (Hot Take heavy — good for label balance)
- Film/breakdown posts (Analysis heavy)

This prevents the model from learning thread type as a proxy for label.

### If a label is underrepresented after 200 examples

**Most likely underrepresented:** ANALYSIS (substantive breakdowns are less frequent than reactions).

Remediation options, in order of preference:
1. Target Analysis-dense thread types: weekly "analytical posts," film breakdown megathreads, and long-form comment chains under "basketball IQ" discussions.
2. Broaden the collection window — go back 60–90 days rather than 30.
3. If still short, lower the Analysis target to 50 and note the imbalance in evaluation. Do **not** oversample by labeling borderline posts as Analysis to hit the number — that degrades label quality and misleads the model.

---

## 5. Evaluation Metrics

**Accuracy alone is insufficient** for this task for two reasons. First, the class distribution is uneven (Hot Take is the most common label), so a classifier that mostly predicts Hot Take will achieve misleadingly high accuracy. Second, the costs of different errors are not equal — misclassifying Analysis as Noise is worse than misclassifying a Hot Take as Analysis, because the former destroys the signal the whole system is trying to surface.

### Metrics to use

**Per-class precision, recall, and F1**  
Report these for each label separately. This exposes the failure modes accuracy hides. A low recall for Analysis means the model misses substantive posts — the worst outcome for a community tool designed to surface good discourse. A low precision for Analysis means it's flooding users with false positives.

**Macro-averaged F1**  
Average F1 across all classes, weighting each class equally regardless of size. This is the primary headline metric because it penalizes poor performance on minority classes (Analysis, Noise) rather than rewarding the model for getting the frequent class (Hot Take) right.

**Confusion matrix**  
Required for understanding which label pairs are confused most often. The Analysis/Hot Take seam is the theoretically predicted failure mode — the confusion matrix will confirm or deny this empirically.

**Borderline accuracy (reported separately)**  
Accuracy on the held-out BORDERLINE slice, reported separately from the main eval. This is the most honest number in the evaluation because it measures performance exactly where the task is hardest.

**Why not weighted F1?**  
Weighted F1 weights by class frequency, which would over-credit performance on Hot Take. Macro F1 is the right choice when all three categories matter independently.

---

## 6. Definition of Success

### Threshold for "genuinely useful"

A classifier deployed as a community tool — e.g., a bot that flags high-quality posts, or a filter that hides pure noise — would need to meet all of the following:

| Metric | Threshold | Rationale |
|---|---|---|
| Macro F1 | ≥ 0.72 | Minimum bar for label scheme to generalize beyond training data |
| Analysis recall | ≥ 0.70 | The primary surfacing goal — missing 30%+ of good posts defeats the purpose |
| Analysis precision | ≥ 0.65 | Below this, users lose trust when flagged "analysis" is obviously a hot take |
| Noise precision | ≥ 0.80 | False noise classification suppresses real content — high bar required |
| Hot Take F1 | ≥ 0.70 | The dominant class; low performance here suggests systematic failure |

These are hard thresholds, not aspirational targets. If the model meets all five, it is ready for use in a low-stakes community tool (a sorting aid, not an automated moderator). If it fails any one of them, the evaluation section must diagnose *why* before any deployment claim is made.

### "Good enough for deployment" interpretation

"Deployment" here means: surfacing the model's predictions as a supplementary signal to human readers or moderators, with the predictions clearly labeled as model output. It does **not** mean automated moderation or suppression of posts. At the thresholds above, the model's error rate is low enough to be useful without being low enough to act on without human review.

### Objective pass/fail

At the end of the project, run the test set, compute all five metrics above, and answer: did every metric meet its threshold? If yes, the classifier is useful. If no, name which thresholds were missed and report the most common error type from the confusion matrix.

---

## 7. AI Tool Plan

This project's primary challenge is annotation quality and label boundary precision, not code generation. AI tools are useful in exactly three places.

### 7.1 Label stress-testing (before annotation begins)

**What to do:** Give an LLM (Claude, GPT-4, or equivalent) the three label definitions from Section 2 and ask it to generate 8–10 posts that sit at the boundary between Analysis and Hot Take — specifically the "dressed-up hot take" pattern described in Section 3. Ask it to also generate 3–5 posts that sit at the Noise/Hot Take seam (one-liners with a claim).

**What to look for:** Posts that the LLM produces which you cannot cleanly classify using the current rules. Each unclassifiable generated post is evidence of a gap in the label definitions. Revise the operational rule in Section 3 until every generated borderline post can be assigned with a written justification.

**When to do it:** Before annotating any real examples. Fixing the definitions now costs 30 minutes; fixing them after 200 annotations costs the entire dataset.

**Prompt template to use:**
```
Here are three label definitions for a discourse quality classifier on r/nba:

ANALYSIS: [paste definition]
HOT TAKE: [paste definition]
NOISE: [paste definition]

Generate 10 Reddit comments that are genuinely ambiguous between ANALYSIS and HOT TAKE.
For each comment, note which label you would assign and why.
Then generate 5 comments ambiguous between HOT TAKE and NOISE.
```

**Decision:** Will use this step before beginning data collection.

---

### 7.2 Annotation assistance

**Decision:** Will use LLM pre-labeling on a batch of 100 examples, then review every pre-label manually before treating it as ground truth.

**Procedure:**
1. Collect 230 raw examples and store them in `data/raw.jsonl`.
2. Submit the first 100 to Claude (claude-sonnet-4-6 via API) with the label definitions and the operational tiebreak rules as a system prompt. Record model output labels in a `prelabel` field.
3. Review every pre-labeled example manually. Track disagreements in a `disagreement` boolean field.
4. For the remaining 130 examples, annotate cold (no pre-labeling) to establish a disagreement baseline that is free of anchoring bias.
5. Report in the AI Usage section: how many examples were pre-labeled, the human-model agreement rate on those examples, and whether pre-labeled examples were over- or under-represented in any label class.

**Why this disclosure matters:** If the model at training time was fine-tuned partly on labels that a different LLM assigned, that is a form of data leakage. Tracking and disclosing it is required for honest evaluation.

**Tool:** Claude API (claude-sonnet-4-6). Prompt will include the full label definitions, the tiebreak rules, and an instruction to return exactly one of {ANALYSIS, HOT TAKE, NOISE, BORDERLINE}.

---

### 7.3 Failure analysis

**Plan:** After the model produces test-set predictions, export the list of wrong predictions (predicted label, true label, and post text) to a file and give it to an LLM with the following prompt:

```
Here are [N] posts that a discourse quality classifier got wrong.
Each entry has: the true label, the predicted label, and the post text.

Identify the most common patterns in these errors. Specifically:
- What features of the text seem to mislead the model toward the wrong label?
- Is there a systematic confusion between specific label pairs?
- Are there structural patterns (post length, presence of statistics, use of names) that correlate with errors?

List your top 3 patterns with 2 example posts each.
```

**What to verify manually:** Every pattern the LLM identifies must be confirmed by reading the actual examples it cites. LLMs can hallucinate patterns that don't hold up when you read 5 more examples from the same claimed category. Do not report a failure pattern in the write-up unless you can point to at least 5 concrete examples in the error set that fit it.

**Decision:** Will use this step. It will be documented in the Evaluation section of the final write-up with explicit disclosure that pattern generation was AI-assisted and human-verified.

---

## Summary

| Decision | Choice |
|---|---|
| Community | r/nba |
| Number of labels | 3 (ANALYSIS, HOT TAKE, NOISE) |
| Primary axis | Claim presence + reasoning specificity |
| Target dataset size | 230–260 (200 training, 30+ held out) |
| Primary metric | Macro F1 |
| Deployment threshold | Macro F1 ≥ 0.72, Analysis recall ≥ 0.70 |
| AI pre-labeling | Yes, 100 examples, all human-reviewed |
| AI stress-testing | Yes, before annotation begins |
| AI failure analysis | Yes, human-verified patterns only |