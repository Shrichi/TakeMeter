# TakeMeter

A fine-tuned text classifier that evaluates discourse quality on r/soccer, telling apart grounded tactical analysis, unsupported hot takes, and pure emotional reactions.

## Community

I chose r/soccer. With the World Cup currently going on, the subreddit has a ton of active threads, so collecting 200+ real examples was fast. More importantly, the discourse on r/soccer varies a lot in quality within the same thread. Technical tactical breakdowns sit right next to confident, ungrounded takes and pure emotional reactions to a goal or red card. That variation is exactly what this classifier needed to learn to tell apart.

## Label Taxonomy

| Label | Definition |
|---|---|
| `analysis` | The post makes a logical argument about tactics, formation, match decisions, or player performance by citing specific, verifiable details or stats. |
| `hot_take` | The post makes a confident claim with no supporting details. The claim might be true, but no evidence is given for it. |
| `reaction` | A raw emotional response to an event (goal, red card, penalty, injury). No argument is being made, just a feeling being expressed. |

**Examples:**

`analysis`:
> "The breaks have become systematic and integrated, and anytime something becomes systematic, it gets exploited for its dependable regularity... It really should have remained circumstantial. Cooling breaks are a good thing on occasions where heat is extreme, that is not the case with a lot of these games."

> "It was 25 degrees celsius and lower in all four games so far. So the breaks were definitely not because of the high temperature."

`hot_take`:
> "Dropping Nico in the game you start Guehi is a bit dumb."

> "We should all hope Ronaldo never retires. When he does, he's gonna miss the spotlight and become a right wing politician to chase that attention high, and he'll probably get elected too."

`reaction`:
> "Must be a bit embarrassing to not get a hattrick against a team like Uzbekistan"

> "Been watching the world cup since 2002. Cant explain it but every achievement at this world cup feels extremely tinpot"

## Data Collection

I collected examples from a mix of r/soccer thread types, picking sources by label on purpose instead of scraping at random, since different thread types reliably produce different labels. Goal clip and live match threads are mostly `reaction`. Daily Discussion threads and "unpopular opinion" / "is finished" / "should be sacked" posts are reliably `hot_take`. `analysis` was the hardest label to fill. It mostly came from debate style posts (tactical breakdowns, "why did X lose," manager criticism threads) and from r/footballtactics, a related community focused specifically on tactical discussion.

**Labeling process:** Each example was read individually and labeled by hand against the definitions above. No LLM pre-labeling was used (see AI Usage below for why).

**Label distribution (208 total examples):**

| Label | Count |
|---|---|
| `analysis` | 71 |
| `hot_take` | 69 |
| `reaction` | 68 |

No label goes over 35% of the dataset, well under the 70% imbalance threshold.

**Three difficult examples and what I decided:**

1. *"Should only make sense if it's actually hot."* vs. *"It was 25 degrees celsius and lower in all four games so far. So the breaks were definitely not because of the high temperature."* Both make the same underlying claim, that cooling breaks should depend on temperature, but only the second cites a checkable number. I labeled the first `hot_take` and the second `analysis`. This pair became the core of my decision rule (see planning.md, Hard Edge Cases).
2. *"The breaks have become systematic and integrated, and anytime something becomes systematic, it gets exploited for its dependable regularity..."* No hard stat here, but a real chain of reasoning from premise to conclusion. I labeled this `analysis` because removing the opinion still leaves a checkable claim behind. This is what convinced me "evidence" can't just mean "has a number in it."
3. *"I have to admit I was so wrong about the team pre-tournament. The team looks great, the midfield is hardworking..."* This one stayed difficult even after training. The fine-tuned model also missed it, predicting `analysis`. It reads as enthusiastic and detailed, but it doesn't actually cite anything specific and checkable, no stat, no named passage of play, so I kept it as `hot_take`. The model making the same mistake suggests this kind of detailed sounding but ungrounded post is a genuine boundary case, not just my own annotation inconsistency.

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased`, fine-tuned with a 3-class classification head.

**Training setup:** 70/15/15 train/validation/test split (145/31/32 examples), stratified by label.

**Hyperparameter decision:** I started with the notebook's defaults (3 epochs, learning rate 2e-5, batch size 16). That run did much worse than the baseline, 0.469 accuracy vs. 0.844. Almost every misclassification sat at around 0.35 confidence, barely above chance for a 3-class task, which told me the model hadn't learned a real decision boundary yet rather than learning the wrong one. So I increased training to 10 epochs at a learning rate of 1e-5 (down from 2e-5) to give the small dataset (145 training examples) more exposure with more stable convergence. This is a deliberate departure from the notebook's default, because the default clearly underfit on a dataset this small.

That change worked. Accuracy went from 0.469 to 0.781, and wrong predictions shifted from near chance confidence (~0.35) to more decisive confidence levels (0.44 to 0.81), which means the model actually learned a meaningful boundary instead of guessing. These are the final settings used for the results below.

## Baseline

**Model:** `llama-3.3-70b-versatile` via Groq, zero-shot, temperature 0.

**Prompt:** The model got the three label definitions and one example post per label (same ones in the table above), then was told to respond with only the label name. Full prompt is in the notebook, Section 5.

**Baseline results (32-example test set):**

| Metric | Value |
|---|---|
| Accuracy | 0.844 |

| Label | Precision | Recall | F1 |
|---|---|---|---|
| analysis | 1.00 | 1.00 | 1.00 |
| hot_take | 0.88 | 0.64 | 0.74 |
| reaction | 0.71 | 0.91 | 0.80 |

## Evaluation Report

### Fine-tuned model results (test set)

| Metric | Value |
|---|---|
| Accuracy | 0.781 |

| Label | Precision | Recall | F1 |
|---|---|---|---|
| analysis | 0.77 | 1.00 | 0.87 |
| hot_take | 0.83 | 0.45 | 0.59 |
| reaction | 0.77 | 0.91 | 0.83 |

### Baseline vs. fine-tuned comparison

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq, llama-3.3-70b) | 0.844 |
| Fine-tuned DistilBERT | 0.781 |

Fine-tuning did not beat the baseline. It landed about 6 points below it. This is a real, honest result and not a bug. A 70B parameter model with the label definitions handed to it directly in the prompt has a structural advantage over a 66M parameter model trained on only 145 examples. The fine-tuned model did substantially recover from my first attempt (0.469 with the default 3 epochs), which confirms the gap is mostly about data volume and training time, not the modeling approach being wrong.

### Confusion matrix (fine-tuned model)

Rows are true label, columns are predicted label.

| | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 10 | 0 | 0 |
| **True: hot_take** | 3 | 5 | 3 |
| **True: reaction** | 0 | 1 | 10 |

### Wrong predictions analysis

At an earlier training run (3 epochs, lr 2e-5), the model confused `hot_take` and `reaction` constantly, and most errors had very low confidence (~0.35), which meant it hadn't learned a real boundary at all. After retraining at 10 epochs / 1e-5, the confusion matrix shows `hot_take` is now the model's clear weak point. It caught all 10 `analysis` examples and 10 of 11 `reaction` examples, but only 5 of 11 `hot_take` examples (recall 0.45). The 6 missed `hot_take` posts split evenly, 3 predicted as `analysis`, 3 predicted as `reaction`, which tells me `hot_take` is sitting right in the middle of the other two labels instead of being confused with just one.

1. **`hot_take` mislabeled as `analysis` (3 cases)**, e.g. *"I have to admit I was so wrong about the team pre-tournament. The team looks great, the midfield is hardworking..."* (predicted `analysis`, confidence 0.81). This post is detailed and uses football-specific vocabulary like fullbacks, attack, midfield, which probably reads as analysis-shaped to the model even though it doesn't cite anything specific and checkable. My guess is the model is picking up on vocabulary and length as a stand-in for "analysis" rather than the actual presence of a checkable claim.
2. **`hot_take` mislabeled as `reaction` (3 cases)**, e.g. *"His finishing has been terrible this season idk what people think they are watching tbh"* (predicted `reaction`, confidence 0.50) and *"Colombia press is insane"* (predicted `reaction`, confidence 0.51). Both are short and informal, which may be pushing the model toward `reaction` even though they're stating a confident verdict, not expressing a feeling about a specific match moment.
3. **`analysis` mislabeled as `hot_take`**, this didn't actually happen in the final confusion matrix (analysis got 0 errors, 10/10 recall). I'd worried earlier that *"Ronaldo with 24 shots and only 2 goals scored, one of them a penalty"* would be a hard case for that boundary, but it didn't show up as a problem at this training length, worth noting since it suggests the longer training run specifically helped with borderline stat posts.

**Is this a labeling problem or a model problem?** Mostly a model/data problem, not annotation inconsistency. When I re-read these wrong predictions, the original labels still seem right to me under my own decision rule. The pattern instead suggests `hot_take` is the genuinely hardest label for the model to pin down, because it's defined by an absence (no checkable evidence) rather than a positive feature, so it can look like either of the other two labels depending on tone and vocabulary. More `hot_take` training examples, especially short informal ones and longer detailed-but-ungrounded ones, would probably help the model anchor this boundary better than just adding more total data spread evenly across labels.

## Sample Classifications

| Post | Predicted Label | Confidence |
|---|---|---|
| "It was 25 degrees celsius and lower in all four games so far. So the breaks were definitely not because of the high temperature." | analysis | high (correct, cites a specific checkable fact) |
| "Must be a bit embarrassing to not get a hattrick against a team like Uzbekistan" | reaction | high (correct, pure emotional jab, no claim) |
| "Colombia press is insane" | reaction | 0.51 (incorrect, true label is hot_take) |
| "His finishing has been terrible this season idk what people think they are watching tbh" | reaction | 0.50 (incorrect, true label is hot_take) |
| "I have to admit I was so wrong about the team pre-tournament. The team looks great, the midfield is hardworking..." | analysis | 0.81 (incorrect, true label is hot_take) |

The first prediction is a clean correct case worth explaining. The post cites a specific, checkable number (25°C across four games) as the basis for its conclusion, which is exactly the structural feature `analysis` is supposed to capture, so the model picked up on a genuinely substantive signal here, not just surface vocabulary. The last three rows are real test set errors, included because they show the `hot_take` recall problem from the Evaluation Report above. Notice the model's confidence on all three errors is fairly close to even odds (0.50 to 0.81), which fits with it genuinely struggling at this boundary rather than confidently getting it wrong.

## Reflection: What the Model Learned vs. What I Intended

I intended the model to learn a structural distinction, whether a post grounds its claim in something specific and checkable, regardless of tone or length. What it seems to have partly learned instead is a correlation between surface features (length, vocabulary, informality) and label, which overlaps with the real distinction often enough to perform okay, but breaks down on posts where tone and structure disagree, like a short post that's still a real claim, or a long post that's still ungrounded.

The clearest evidence for this is the per-class F1 spread. `analysis` (0.87) and `reaction` (0.83) are both strong, but `hot_take` is clearly the weak point at 0.59, driven entirely by low recall (0.45), not low precision (0.83). So when the model does call something a `hot_take`, it's usually right, but it misses more than half of the actual `hot_take` posts, splitting them evenly toward `analysis` and `reaction` instead. That tracks with how I defined the label. `hot_take` is defined by the absence of a positive feature (no checkable evidence), not by a positive feature of its own the way `analysis` (cites something checkable) and `reaction` (expresses an emotion) are. A model trained on limited data has an easier time learning "this looks like X" than learning "this is missing the thing that would make it X," which is exactly the pattern the confusion matrix shows.

## Spec Reflection

**How the spec helped:** Writing out the hard edge case in planning.md before collecting data (the "should only make sense if it's actually hot" comment vs. the 25°C one) gave me an actual decision rule to apply consistently while annotating, instead of making a fresh judgment call on every ambiguous post. Without that step I think my own labels would have been a lot less consistent.

**Where I diverged:** The spec's default hyperparameters (3 epochs, lr 2e-5) badly underfit my dataset, the fine-tuned model scored worse than the zero-shot baseline (0.469 vs. 0.844). I diverged by training longer at a lower learning rate (10 epochs, lr 1e-5), which the project hints explicitly allow for ("increase cautiously"). This closed most of the gap (0.781 vs. 0.844) but not all of it, which I think is an honest result given the model and data sizes involved rather than something I should keep tuning hyperparameters to fix. A 66M parameter model trained on 145 examples landing within about 6 points of a 70B parameter model that got the label definitions handed to it directly is a reasonable outcome, not a failure.

## AI Usage

1. **Label stress-testing (planned, used):** I used Claude to find and pull real candidate examples for each label from pasted Reddit threads, and to flag genuine edge cases (like the cooling breaks temperature comments) instead of generating synthetic ones. I specifically required this since AI-generated examples would defeat the purpose of using real annotated data. I reviewed and approved every example before it went into the dataset.
2. **Failure analysis:** After the first training run badly underperformed (0.469 vs. 0.844 baseline), I asked Claude to help interpret the wrong-predictions output (low confidence scores across nearly all errors) and figure out the likely cause (underfitting from too few epochs on a small dataset) before deciding how to adjust hyperparameters. I checked this myself by confirming the confidence scores really were close to chance level (about 33% for 3 classes) before accepting the explanation and retraining.
3. **Annotation assistance:** Not used for pre-labeling. I labeled every example myself, as planned in section 7 of planning.md, specifically to keep full control over the taxonomy while I was still sanity-checking the label boundaries.