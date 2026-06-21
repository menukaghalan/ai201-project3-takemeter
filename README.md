# TakeMeter: Football World Cup Discourse Classifier

TakeMeter is a text classifier for public football discussion during the World Cup. It classifies comments into four discourse labels: `tactical_analysis`, `supported_opinion`, `hot_take`, and `live_reaction`.

## Project Status

- Planning document: complete in `planning.md`
- Dataset: 230 labeled examples in `data/football_takemeter.csv`
- Fine-tuning: complete with `distilbert-base-uncased`
- Baseline evaluation: complete with Groq `llama-3.3-70b-versatile`
- Evaluation artifacts: `evaluation_results.json` and `confusion_matrix.png`

## Community Choice

I chose football discussion during the World Cup because the community produces many different kinds of comments: tactical breakdowns, evidence-based arguments, emotional live reactions, and unsupported hot takes. These distinctions are meaningful to football fans because they separate match-thread noise from comments that are useful for understanding the game.

## Label Taxonomy

| Label | Definition | Example 1 | Example 2 |
| --- | --- | --- | --- |
| `tactical_analysis` | Explains football play using tactics, roles, positioning, formations, pressing, substitutions, or cause-and-effect match observations. | "They are leaving too much space between the midfield and back line, so every through ball is dangerous." | "The winger keeps dragging the fullback inside, which opens the overlap on the left." |
| `supported_opinion` | Makes a football claim and supports it with specific evidence, but is not mainly tactical. | "He should start the next match because he scored today and created two big chances off the bench." | "Spain had 27 shots, most without a goal in a World Cup match since 1966." |
| `hot_take` | Makes a bold claim, prediction, blame, or praise with little or no supporting evidence. | "This team is completely finished. They are not making it out of the group." | "That manager is a fraud." |
| `live_reaction` | Mainly expresses an immediate emotional response to a match moment or result. | "WHAT A SAVE. I cannot believe he got to that." | "Absolute upset!" |

## Dataset

Dataset file: `data/football_takemeter.csv`

The dataset contains public Reddit football comments from match threads, post-match threads, a daily tournament megathread, and a World Cup news discussion thread. I removed ads, usernames, flair commands, deleted comments, and off-topic side conversations before labeling. I labeled each remaining comment using the decision rules in `planning.md`, kept notes for ambiguous examples, and checked the final class distribution before training.

| Label | Count |
| --- | ---: |
| `tactical_analysis` | 45 |
| `supported_opinion` | 78 |
| `hot_take` | 57 |
| `live_reaction` | 50 |

The notebook split the dataset into 161 training examples, 34 validation examples, and 35 test examples.

### Difficult Labeling Examples

| Text | Possible Labels | Final Label | Reason |
| --- | --- | --- | --- |
| "Belgium just needs to work on their passing finishing crossing corners freekicks touches and movement without the ball. Maybe 2nd half will be better" | `live_reaction`, `tactical_analysis` | `live_reaction` | It lists football actions, but it is mostly sarcastic match-thread emotion rather than a real tactical explanation. |
| "Belgium is so so bad. Only way Belgium scores is with a penalty... Just crossing and hoping for the best isn't smart. They need some energy up front and more movement." | `hot_take`, `tactical_analysis` | `tactical_analysis` | The language is emotional, but the comment gives tactical and substitution reasoning. |
| "My prediction: Saka will take this team over the finish line if he continues to be deployed as a closer coming in for the last 30 minutes of every game..." | `hot_take`, `supported_opinion` | `supported_opinion` | It is a prediction, but it gives a role-based reason for the claim. |

## Fine-Tuning Approach

Base model: `distilbert-base-uncased`

Training setup: Google Colab with T4 GPU using the course starter notebook.

Hyperparameters:

| Hyperparameter | Value | Reason |
| --- | ---: | --- |
| Epochs | 3 | The starter notebook recommended 3 epochs for small datasets. |
| Learning rate | `2e-5` | Standard starting point for fine-tuning BERT-family models. |
| Train batch size | 16 | Fits comfortably on a free Colab T4 GPU. |
| Max token length | 256 | Long enough for most Reddit comments without wasting memory. |

Training completed successfully, but validation accuracy stayed low: 0.206 after epoch 1 and 0.382 after epochs 2 and 3.

## Baseline

The baseline used Groq `llama-3.3-70b-versatile` as a zero-shot classifier. The prompt included the football community context, all four label definitions, one example per label, decision rules, and an instruction to return only one exact label string.

The baseline was run on the same 35-example locked test set as the fine-tuned model. The prompt used was:

```text
You are classifying public football discussion comments from World Cup Reddit threads.

Assign each comment to exactly one of the following categories.

tactical_analysis: The comment explains football play using tactics, formations, player roles, positioning, pressing, buildup, substitutions, or cause-and-effect match observations.
Example: "They are leaving too much space between the midfield and back line, so every through ball is dangerous."

supported_opinion: The comment makes a football claim and supports it with specific evidence such as stats, match events, historical comparison, or concrete player/team examples, but it is not mainly tactical.
Example: "He should start the next match because he scored today and created two big chances off the bench."

hot_take: The comment makes a bold football claim, prediction, blame, praise, or criticism with little or no supporting evidence.
Example: "This team is completely finished. They are not making it out of the group."

live_reaction: The comment is mainly an immediate emotional response to a match moment, referee decision, goal, miss, save, player performance, or result, with little to no argument.
Example: "WHAT A SAVE. I cannot believe he got to that."

Decision rules:
If the comment explains tactics, positioning, formations, pressing, buildup, player roles, or substitutions in a cause-and-effect way, choose tactical_analysis.
If the comment makes a claim and gives specific non-tactical evidence, choose supported_opinion.
If the comment makes a confident claim without real support, choose hot_take.
If the comment is mostly emotional or in-the-moment, choose live_reaction.

Respond with ONLY the label name.
Do not explain your reasoning.

Valid labels:
tactical_analysis
supported_opinion
hot_take
live_reaction
```

## Evaluation Report

### Overall Results

| Model | Accuracy |
| --- | ---: |
| Zero-shot baseline, Groq `llama-3.3-70b-versatile` | 0.571 |
| Fine-tuned DistilBERT | 0.314 |

Fine-tuning did not beat the baseline. The fine-tuned model performed 0.257 accuracy points worse than the zero-shot Groq baseline on the same 35-example test set.

### Fine-Tuned DistilBERT Metrics

| Label | Precision | Recall | F1 | Support |
| --- | ---: | ---: | ---: | ---: |
| `tactical_analysis` | 1.00 | 0.14 | 0.25 | 7 |
| `supported_opinion` | 0.36 | 0.42 | 0.38 | 12 |
| `hot_take` | 0.36 | 0.44 | 0.40 | 9 |
| `live_reaction` | 0.11 | 0.14 | 0.12 | 7 |
| Accuracy |  |  | 0.31 | 35 |
| Macro avg | 0.46 | 0.29 | 0.29 | 35 |
| Weighted avg | 0.44 | 0.31 | 0.31 | 35 |

### Groq Baseline Metrics

| Label | Precision | Recall | F1 | Support |
| --- | ---: | ---: | ---: | ---: |
| `tactical_analysis` | 0.75 | 0.43 | 0.55 | 7 |
| `supported_opinion` | 0.64 | 0.58 | 0.61 | 12 |
| `hot_take` | 0.47 | 0.78 | 0.58 | 9 |
| `live_reaction` | 0.60 | 0.43 | 0.50 | 7 |
| Accuracy |  |  | 0.57 | 35 |
| Macro avg | 0.61 | 0.55 | 0.56 | 35 |
| Weighted avg | 0.61 | 0.57 | 0.57 | 35 |

### Fine-Tuned Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True \ Predicted | `tactical_analysis` | `supported_opinion` | `hot_take` | `live_reaction` |
| --- | ---: | ---: | ---: | ---: |
| `tactical_analysis` | 1 | 5 | 0 | 1 |
| `supported_opinion` | 0 | 5 | 3 | 4 |
| `hot_take` | 0 | 2 | 4 | 3 |
| `live_reaction` | 0 | 2 | 4 | 1 |

The largest error pattern is that true `tactical_analysis` examples were usually predicted as `supported_opinion`. The model also confused `live_reaction` with `hot_take`, which makes sense because both labels often contain short, emotional, low-evidence comments.

### Wrong Prediction Analysis

1. Text: "When there's a notable difference in height between two teams, spamming crosses into the box is highly ineffective. Scoring a goal doesn't change that."
   - True label: `tactical_analysis`
   - Predicted label: `supported_opinion`
   - Analysis: The model recognized that the comment was supported by reasoning, but missed that the reasoning was specifically tactical: height mismatch, crossing strategy, and box play. This shows the model did not learn the boundary between evidence-based opinions and tactical explanations.

2. Text: "Tunisia might finish bottom"
   - True label: `live_reaction`
   - Predicted label: `hot_take`
   - Analysis: This is genuinely ambiguous. It is a short in-the-moment reaction, but it also sounds like a bold prediction. The model favored the claim structure over the live-thread context.

3. Text: "Spain is another team to watch in the tournament. Balanced gameplay, good defense, and their ace in the hole, Lamine Yamal."
   - True label: `hot_take`
   - Predicted label: `supported_opinion`
   - Analysis: The phrase "balanced gameplay, good defense" sounds like evidence, but it is vague and not tied to a specific match event or statistic. The model appears to treat any positive football reason as support, even when the support is thin.

### Sample Classifications

| Text | True Label | Fine-Tuned Prediction | Confidence |
| --- | --- | --- | ---: |
| "22 shots to 3, ouch. I guess money can only buy so much" | `supported_opinion` | `live_reaction` | 0.26 |
| "Tunisia might finish bottom" | `live_reaction` | `hot_take` | 0.26 |
| "Spain is another team to watch in the tournament. Balanced gameplay, good defense, and their ace in the hole, Lamine Yamal." | `hot_take` | `supported_opinion` | 0.26 |
| "England might have the actual best midfield in the WC" | `hot_take` | `hot_take` | 0.26 |

The correctly predicted England midfield example is reasonable because it is a bold ranking claim with no supporting evidence. It sounds like a confident football take, but it does not explain tactics or cite match evidence.

### What The Model Learned vs. What I Intended

I intended the model to learn discourse type: tactical explanation, supported argument, unsupported hot take, or live emotional reaction. The fine-tuned model learned some surface patterns, especially that short bold comments often look like `hot_take`, but it did not reliably learn the deeper decision rules.

The biggest gap was between `tactical_analysis` and `supported_opinion`. Many tactical comments are also supported opinions, so the model needed to learn that tactical content should take priority. With only 31 tactical examples in the training split, DistilBERT did not see enough varied examples to learn that rule. The low confidence scores around 0.25 to 0.27 also show that the model was often close to guessing among four classes.

The Groq baseline performed better because a large instruction-following model could use the written label definitions directly. Fine-tuning a smaller model on 161 training examples was not enough for this subjective classification task.

## Spec Reflection

The spec helped most by forcing the labels to be mutually exclusive and by requiring difficult edge cases before training. That made the evaluation easier to interpret because the main failures map directly to known hard boundaries: `tactical_analysis` vs. `supported_opinion`, and `live_reaction` vs. `hot_take`.

The implementation diverged from the original success definition. I hoped the fine-tuned model would beat the zero-shot baseline and reach 70% accuracy. Instead, the baseline reached 57.1% and the fine-tuned model reached 31.4%. I kept these results rather than tuning until they looked better because the assignment asks for an honest assessment of where the model works and where it falls apart.

## AI Usage

AI was used to draft the initial football-specific label taxonomy, planning document structure, and README structure. I revised the labels around real football community norms and used the final labels while annotating the dataset.

AI was also used during annotation support and documentation. I provided raw Reddit thread exports and asked for usable football comments to be filtered, labeled, and added to the CSV. I reviewed the label definitions and hard cases, and the final dataset was checked for class balance and CSV validity.

AI was used for failure analysis after training. I provided the wrong-prediction output and used the pattern analysis to identify the main failure modes: tactical comments being reduced to supported opinions, and live reactions being confused with hot takes.

## Demo Video

The demo video should show 3-5 comments being classified, one correct prediction, one incorrect prediction, and a brief walkthrough of this evaluation report.
