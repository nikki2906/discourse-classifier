# TakeMeter: K-pop Discourse Classifier

TakeMeter is a fine-tuned text classifier that evaluates the quality and type of discourse on r/kpopthoughts, a subreddit where K-pop fans share opinions, analysis, and reactions. The classifier distinguishes between structured analysis, unsupported hot takes, and emotional appreciation posts using a DistilBERT model fine-tuned on 203 hand-labeled examples.

## Community Choice

I chose r/kpopthoughts because it is one of the most active text-heavy K-pop communities on Reddit. Unlike r/kpop, which centers on news links and announcements, r/kpopthoughts is specifically designed for longer form opinions and discussions. This means the posts naturally vary in how much reasoning they contain. Some posters write multi-paragraph breakdowns of production credits or industry trends. Others drop a one-sentence hot take and leave. Others gush about a new comeback with pure excitement. These distinctions are real and recognizable to anyone who participates in the community, which makes it a good fit for a classification task where the labels are grounded in how the community actually talks.

## Label Taxonomy

**analysis** — A post that makes a structured argument or observation backed by specific evidence such as comparisons, industry context, charting data, or technical observations about music or performance.
- Example 1: "Why is Dr. Luke suddenly in the credits of all new THE BLACK LABEL releases? Looking at the production credits across their recent releases..."
- Example 2: "BTS's comeback has made me rethink how I viewed the kpop landscape during their hiatus" (traces the impact of BTS's absence on specific industry dynamics)

**hot_take** — A bold opinion or assertion stated confidently without substantial supporting argument. May be provocative, contrarian, or declarative.
- Example 1: "4th gen groups have zero stage presence compared to 2nd gen and it's not even close"
- Example 2: "Is there a reason facial/body hair is rarely seen on K-pop idols?" (opens a broad question without grounding it in specific evidence)

**appreciation** — An emotional or positive response to a group, song, performance, or moment. Expresses feelings rather than building an argument.
- Example 1: "Xikers has ONCE AGAIN dropped a banger. If you still haven't checked out their stuff, please do yourself a favor and do so ASAP."
- Example 2: "Happy STAYC comeback day today everyone! I hope everyone's enjoying 2:Love and the rest of the b-sides!"

## Data Collection

**Source:** r/kpopthoughts, collected manually by browsing posts sorted by new and top over several months.

**Process:** I read each post and assigned a label based on my taxonomy definitions. I did not use any LLM for pre-labeling. Each post was read individually rather than labeled in bulk by skimming.

**Label distribution (203 total):**

| Label | Count | Percentage |
|-------|-------|-----------|
| analysis | 86 | 42% |
| hot_take | 76 | 37% |
| appreciation | 41 | 20% |

**Split:** 142 train / 30 validation / 31 test (70/15/15, stratified)

### Difficult-to-Label Examples

1. **"One of My Favorite Things About I-DLE Is Their Message!"** — This post is framed as appreciation (the title is enthusiastic and personal) but the body walks through specific lyrical themes across multiple I-DLE songs and argues that their messaging differentiates them from other groups. I labeled it appreciation because the emotional framing drives the post and the lyrical references serve to express admiration rather than build a detached argument.

2. **"In My Opinion, Going Seventeen Is the Best K-pop Group-Owned Variety Series"** — This looks like a hot take from the title (bold superlative claim) but the post provides specific comparisons to other variety content and explains why Going Seventeen's format works. I labeled it appreciation because the core energy of the post is enthusiasm and praise, and the reasoning is in service of expressing that enthusiasm rather than making a detached argument.

3. **"unstanning stray kids?? (pls help me to not)"** — This post is emotionally driven but negative rather than celebratory. The poster is processing their changing relationship with a group. I labeled it appreciation because the taxonomy captures emotional engagement with an artist, not strictly positive sentiment. This was the hardest call because "appreciation" as a word implies positivity, but the underlying category is about emotional rather than analytical or assertive discourse.

## Fine-Tuning Approach

**Base model:** distilbert-base-uncased from HuggingFace

**Training setup:** Fine-tuned on Google Colab with a T4 GPU using the HuggingFace Trainer API. Training took approximately 30 seconds on 142 examples.

**Hyperparameters:**
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16
- Max token length: 256

I chose 3 epochs because validation accuracy plateaued early (0.57 at epoch 1, then dropped to 0.43 at epoch 2 before recovering to 0.47 at epoch 3), suggesting the model was already at the limits of what it could learn from 142 examples. More epochs would risk overfitting to the training set without improving generalization. I kept the learning rate at 2e-5 and batch size at 16, which are standard for DistilBERT fine-tuning on small datasets. With a test set of only 31 examples, there was not enough signal to justify an extensive hyperparameter search.

## Baseline

**Model:** Groq llama-3.3-70b-versatile (zero-shot)

**Prompt used:**
> You are a text classifier for the r/kpopthoughts subreddit. Classify the following post into exactly one of these three labels:
> - analysis: A post that makes a structured argument or observation backed by specific evidence such as comparisons, industry context, charting data, or technical observations.
> - hot_take: A bold opinion or assertion stated confidently without substantial supporting argument. May be provocative, contrarian, or declarative.
> - appreciation: An emotional or positive response to a group, song, performance, or moment. Expresses feelings rather than building an argument.
> Respond with ONLY the label name (analysis, hot_take, or appreciation). No explanation, no punctuation, no extra text.

**Results collection:** Each of the 31 test examples was sent to Groq with temperature=0 and max_tokens=10. Responses were parsed by matching the returned string to the label map.

**Baseline accuracy:** 0.4839

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|-----|---------|
| analysis | 0.58 | 0.54 | 0.56 | 13 |
| hot_take | 0.57 | 0.33 | 0.42 | 12 |
| appreciation | 0.33 | 0.67 | 0.44 | 6 |

## Evaluation Report

### Overall Comparison

| Metric | Baseline (Llama 3.3) | Fine-Tuned (DistilBERT) |
|--------|---------------------|------------------------|
| Accuracy | 0.48 | 0.55 |

### Fine-Tuned Model: Per-Class Metrics

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|-----|---------|
| analysis | 0.57 | 0.62 | 0.59 | 13 |
| hot_take | 0.53 | 0.75 | 0.62 | 12 |
| appreciation | 0.00 | 0.00 | 0.00 | 6 |
| **Weighted Avg** | **0.44** | **0.55** | **0.49** | **31** |

### Confusion Matrix (Fine-Tuned Model)

| | Predicted: analysis | Predicted: hot_take | Predicted: appreciation |
|---|---|---|---|
| **True: analysis** | 8 | 5 | 0 |
| **True: hot_take** | 3 | 9 | 0 |
| **True: appreciation** | 3 | 3 | 0 |

The model never predicted "appreciation" at all. It split everything between analysis and hot_take, effectively reducing the three class problem to a binary one. Appreciation was completely unlearned.

### Wrong Prediction Analysis

**1. "Loving the Aespa comeback and live vocals!!"**
True: appreciation, Predicted: hot_take (39.72%)

This post opens with excitement about a comeback and praises live vocal performances. The model classified it as hot_take rather than appreciation, likely because the enthusiastic tone and exclamation marks pattern matched to the bold, declarative style of hot take posts. The model has no representation of appreciation in its decision space, so emotional posts get funneled into whichever of the other two labels their surface features most resemble.

**2. "Ddi Ro Ri should have been released during the fall season or around Halloween"**
True: analysis, Predicted: hot_take (40.61%)

This post makes a specific argument about marketing timing backed by observations about the song's aesthetic and seasonal fit. The model labeled it hot_take, likely because the title reads as a bold assertion ("should have been released..."). The model appears to be picking up on declarative framing in titles rather than reading into the body where the reasoning lives. This suggests the model overweights the opening sentence.

**3. "I genuinely think Day6 is the most consistent group in kpop right now."**
True: appreciation, Predicted: analysis (37.45%)

This post uses evaluative language like "most consistent" and "every single they drop is a hit" which sounds analytical. But the post is expressing admiration for Day6 rather than building a data backed argument. The model cannot distinguish between using evaluative language to express a feeling and using it to support a claim. With zero appreciation examples learned, any post containing reasoning-adjacent words gets routed to analysis.

### Sample Classifications

| Post (truncated) | Predicted | Confidence | Actual | Correct? |
|---|---|---|---|---|
| "Would the reaction to Babymonsters' Sugar honey ice tea be different if they were all adults?" | hot_take | 39.36% | hot_take | Yes |
| "How do you view 'Separating the art from the artist' in kpop?" | analysis | 38.97% | analysis | Yes |
| "I.O.I's new song is skyrocketing on the charts" | analysis | 40.24% | analysis | Yes |
| "Does anyone else find themselves outgrowing the whole having a bias element of Kpop?" | hot_take | 39.06% | analysis | No |
| "Ddi Ro Ri should have been released during the fall season or around Halloween" | hot_take | 40.61% | analysis | No |

The first correct prediction ("Would the reaction to Babymonsters' Sugar honey ice tea be different if they were all adults?") is reasonable because the post poses a provocative hypothetical question without grounding it in evidence. The framing is assertive and opinion driven, which aligns with the hot_take label.

## Reflection: What the Model Learned vs. What I Intended

I intended the model to learn the difference between three types of discourse: structured reasoning, unsupported assertion, and emotional expression. What the model actually learned is a rough binary between analysis-like and hot-take-like posts, with appreciation completely invisible.

The fine-tuned model never predicted appreciation for a single test example. With only 41 appreciation examples in the full dataset (roughly 29 in training after the split), the model did not see enough examples of that class to learn its features. The appreciation posts that exist often contain specific references to songs and groups, which overlaps with the surface features of both analysis and hot_take posts. The model cannot distinguish between mentioning a song to praise it and mentioning a song to analyze it or assert an opinion about it.

An interesting finding is that the zero-shot baseline actually outperformed the fine-tuned model on appreciation (F1 of 0.44 vs 0.00). The baseline, with no training at all, was able to recognize emotional posts because it understands language at a semantic level. The fine-tuned DistilBERT model, working from token patterns in a tiny dataset, collapsed appreciation into the other two classes entirely. This suggests that for underrepresented classes, a general purpose LLM with good prompting can outperform a fine-tuned small model.

The confidence scores also reveal a problem. The model's highest confidence on any prediction was around 40%, meaning it was never confident about anything. This suggests the three way classification task is too ambiguous for the amount of training data available. A larger dataset (500+ examples) with more balanced representation of appreciation posts would likely improve separation. Alternatively, collapsing to a two class taxonomy (analysis vs. hot_take) might produce a more learnable boundary given this data size, and handling appreciation as a separate filter.

The model did learn a meaningful distinction between analysis and hot_take. Hot_take F1 improved from 0.42 (baseline) to 0.62 (fine-tuned), and analysis F1 improved from 0.56 to 0.59. So fine-tuning helped on the two larger classes, but at the cost of completely sacrificing the smallest class.

## Spec Reflection

**One way the spec helped:** The spec's emphasis on checking label distribution before training was genuinely useful. When I first counted my labels, I noticed appreciation was only at 20% and considered collecting more. While I ultimately proceeded with 41 examples, being aware of the imbalance from the start helped me anticipate the failure mode I eventually observed and plan my evaluation around per class metrics rather than just accuracy.

**One way implementation diverged:** The spec suggested I might want to adjust hyperparameters based on validation performance. In practice, with only 142 training examples and validation accuracy fluctuating between 0.43 and 0.57 across three epochs, there was not enough signal to meaningfully tune. The validation loss decreased slightly each epoch but accuracy was unstable, which is typical for small datasets. I kept standard DistilBERT defaults and focused my analysis on understanding why the model failed rather than trying to squeeze out marginal gains.

## AI Usage

**Instance 1: Failure pattern analysis.** After training, I gave Claude the full list of 14 wrong predictions and asked it to identify common patterns. Claude noted that the model never predicted appreciation and that all 6 true appreciation posts were split between analysis and hot_take based on surface features like exclamation marks or evaluative language. I verified this by re-reading the wrong predictions and confirmed that appreciation posts containing specific artist or song names were routed to analysis, while those with enthusiastic or declarative phrasing were routed to hot_take. Claude also pointed out that the baseline outperformed the fine-tuned model on appreciation, which I incorporated into my reflection as evidence that semantic understanding matters more than token patterns for underrepresented classes.

**Instance 2: Document drafting assistance.** I used Claude to help draft the structure and language of this README and the planning document, providing it with my results, label definitions, and evaluation output. I revised the reflection section to more accurately capture my own observations about why the model failed and tightened the edge case descriptions based on my actual labeling experience rather than the generic framing Claude initially produced.
