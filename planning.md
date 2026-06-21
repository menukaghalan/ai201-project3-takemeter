# TakeMeter Planning: Football World Cup Discourse

## Community

I am studying public football discussion during the World Cup, mainly from Reddit communities such as `r/soccer`, `r/worldcup`, and public match threads or daily discussion threads. This community is a good fit because football discussion includes tactical breakdowns, evidence-based player/team arguments, unsupported hot takes, and emotional live reactions. These distinctions matter because regular fans often separate thoughtful football analysis from reactionary or low-effort match-thread noise.

## Label Taxonomy

### `tactical_analysis`

A post is `tactical_analysis` when it explains football play using tactics, formations, roles, positioning, pressing, buildup, substitutions, or cause-and-effect observations from the match.

Clear examples:

- "Spain are overloading the left half-space so their winger can isolate the fullback 1v1 after the switch."
- "The coach should drop the midfield line deeper because their center backs keep getting pulled wide by the press."

### `supported_opinion`

A post is `supported_opinion` when it makes a football claim and supports it with specific evidence such as stats, match events, historical comparison, or concrete player/team examples, but the main point is not tactical structure.

Clear examples:

- "I think Argentina's midfield has been the best in the tournament because they have controlled possession in every match and forced opponents into low shot totals."
- "That striker deserves to start because he has created three big chances in two games while the usual starter has barely touched the ball in the box."

### `hot_take`

A post is `hot_take` when it makes a bold, confident football claim, prediction, blame, or praise with little or no supporting evidence.

Clear examples:

- "This team is completely finished. They are not making it out of the group."
- "That manager is a fraud and only wins because of star players."

### `live_reaction`

A post is `live_reaction` when it is mainly an immediate emotional response to a match moment, referee decision, goal, miss, save, or result, with little to no argument.

Clear examples:

- "WHAT A GOAL. I cannot believe he hit that first time."
- "No way that was offside. This is ridiculous."

## Decision Rules and Hard Edge Cases

If a post could fit multiple labels, I will use these rules:

1. If the post explains tactics, positioning, formations, pressing, buildup, roles, or substitutions in a cause-and-effect way, label it `tactical_analysis`.
2. If the post makes an opinionated claim and includes specific non-tactical evidence, label it `supported_opinion`.
3. If the post makes a confident claim without real support, label it `hot_take`.
4. If the post is mostly an emotional response to something happening in the match, label it `live_reaction`.

Anticipated ambiguous case:

> "This manager is clueless. They keep leaving acres of space behind the fullbacks."

This could be `hot_take` because of the insult, but it also contains a tactical observation. I will label it `tactical_analysis` if the tactical observation is specific enough to explain the problem. If the tactical phrase is vague or only decorative, I will label it `hot_take`.

Another ambiguous case:

> "The referee has lost control of this match. That's the third late challenge he ignored."

This could be `live_reaction` because it is emotional and match-specific, but it includes a concrete event count. I will label it `supported_opinion` if it gives specific evidence for the claim. If it only expresses frustration, I will label it `live_reaction`.

Real difficult examples from annotation:

1. "Belgium just needs to work on their passing finishing crossing corners freekicks touches and movement without the ball. Maybe 2nd half will be better"
   - Possible labels: `live_reaction`, `tactical_analysis`
   - Final label: `live_reaction`
   - Reason: It lists football actions, but the comment is mostly a sarcastic immediate match-thread reaction rather than a real tactical explanation.

2. "Belgium is so so bad. Only way Belgium scores is with a penalty. They really need to sub off KdB immediately they're playing 10 men with him. Trossard should be the focus. And Lukaku needs to be subbed off he's gonna get a red bet. Just crossing and hoping for the best isn't smart. They need some energy up front and more movement."
   - Possible labels: `hot_take`, `tactical_analysis`
   - Final label: `tactical_analysis`
   - Reason: The language is emotional, but the comment gives tactical/substitution reasoning about crossing, movement, and attacking focus.

3. "My prediction: Saka will take this team over the finish line if he continues to be deployed as a closer coming in for the last 30 minutes of every game..."
   - Possible labels: `hot_take`, `supported_opinion`
   - Final label: `supported_opinion`
   - Reason: It is a prediction, but it includes a specific role-based reason: Saka being used as a late-game closer.

4. "Iran's defence is easily top 5. Reminds me of Simeone's two block D"
   - Possible labels: `hot_take`, `tactical_analysis`
   - Final label: `tactical_analysis`
   - Reason: "Top 5" is a bold claim, but the comparison to a two-block defensive structure makes the football idea specific enough to count as tactical.

## Data Collection Plan

I will collect at least 200 public football posts or comments from Reddit threads related to the World Cup and current football discussion. I will focus on comment text, not usernames, and I will avoid private communities or content behind login walls.

Target distribution:

- `tactical_analysis`: about 50 examples
- `supported_opinion`: about 50 examples
- `hot_take`: about 50 examples
- `live_reaction`: about 50 examples

The dataset is saved as `data/football_takemeter.csv` with columns:

- `text`
- `label`
- `notes`
- `source`

Current progress after the second batch: 230 labeled examples.

- `supported_opinion`: 78
- `hot_take`: 57
- `tactical_analysis`: 45
- `live_reaction`: 50

The dataset now meets the 200-example requirement. No single class dominates the dataset, and each label has enough examples to evaluate separately. If I collect more examples later, I would prioritize `tactical_analysis` because it is the smallest class.

## Evaluation Metrics

I will use overall accuracy to measure how often the classifier is correct across the whole test set. I will also use per-class precision, recall, and F1 because the labels may be uneven and the most important question is whether the model learns each discourse type, not just the majority label.

The confusion matrix is especially important because I expect the hardest boundaries to be:

- `hot_take` vs. `supported_opinion`
- `live_reaction` vs. `hot_take`
- `tactical_analysis` vs. `supported_opinion`

## Definition of Success

A useful classifier should beat the zero-shot Groq baseline on the same test set and reach at least 70% overall accuracy. I would consider it good enough for a real community moderation or sorting tool if every label has at least 0.60 F1 and the model's errors are explainable rather than random. If one class has near-zero F1, the taxonomy or dataset needs revision before deployment.

## AI Tool Plan

For label stress-testing, I will ask an AI tool to generate borderline football comments between `hot_take` and `supported_opinion`, and between `live_reaction` and `hot_take`. If I cannot classify the generated examples consistently, I will revise my label definitions before annotating the full dataset.

For annotation assistance, I may use an LLM to pre-label small batches of examples after I provide the label definitions. I will review and correct every label myself, and I will disclose this in the README if I use it.

For failure analysis, I will paste the model's wrong predictions into an AI tool and ask it to identify recurring patterns. I will verify the patterns manually by rereading the examples before writing the evaluation report.
