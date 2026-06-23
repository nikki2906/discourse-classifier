# TakeMeter: Planning Document

## Community

I chose r/kpopthoughts, a subreddit dedicated to longer form opinions, reflections, and discussions about K-pop. Unlike r/kpop which focuses on news and updates, r/kpopthoughts is where fans go to share their actual perspectives on groups, songs, industry trends, and the fandom itself. This makes it a strong fit for a classification task because the discourse naturally spans a range from emotional reactions to reasoned arguments, and regular participants in the subreddit can tell the difference between a low effort hot take and a well supported analysis. The community is also very active and text heavy, which means plenty of publicly available posts to work with.

## Labels

**analysis** — A post that makes a structured argument or observation backed by specific evidence such as comparisons between groups or songs, industry context, charting data, production credits, or technical observations about vocals and performance. The key marker is that the post is building toward a conclusion using identifiable supporting details.

Examples:
- "Why is Dr. Luke suddenly in the credits of all new THE BLACK LABEL releases? Looking at the production credits across their recent releases..." (examines specific credits as evidence for an industry observation)
- "The Grammys changes come across as containment rather than inclusion" (uses the specific new categories and compares them to existing Grammy structures to build an argument)

**hot_take** — A bold opinion or assertion stated confidently without substantial supporting argument. The claim might be valid, but the post asserts rather than argues. May be provocative, contrarian, or declarative in tone. The key marker is that the post leads with a strong opinion and does not ground it in verifiable specifics.

Examples:
- "4th gen groups have zero stage presence compared to 2nd gen and it's not even close" (sweeping generational claim with no specific comparisons)
- "It doesn't matter if an idol has had plastic surgery" (strong declarative stance that expresses a viewpoint without building an argument)

**appreciation** — An emotional or positive response to a specific group, song, performance, or moment in K-pop. The post is primarily expressing feelings (excitement, admiration, nostalgia, joy) rather than building an argument or making a provocative claim.

Examples:
- "Xikers has ONCE AGAIN dropped a banger. If you still haven't checked out their stuff, please do yourself a favor and do so ASAP." (pure enthusiasm and recommendation)
- "Happy STAYC comeback day today everyone! I hope everyone's enjoying 2:Love and the rest of the b-sides!" (celebratory and emotional)

## Hard Edge Cases

The hardest boundary is between appreciation and analysis. Many posts start with a positive emotional reaction to a song or group but then move into structured reasoning about why the song works or what makes the group stand out. For example, "One of My Favorite Things About I-DLE Is Their Message!" is framed as appreciation but the body of the post walks through specific lyrical themes and how they differentiate I-DLE from other groups.

**Decision rule:** If the post spends the majority of its length building an argument with specific evidence (naming songs, comparing lyrics, referencing industry context), it is analysis even if the emotional framing is positive. If the post is primarily expressing excitement or admiration and any reasoning is incidental or brief, it is appreciation. The test is whether removing the emotional framing would leave behind a substantive argument.

A second difficult boundary is between hot_take and analysis when a post makes a bold claim and includes one or two pieces of evidence that are more decorative than structural. For example, "Do you guys think that JYP's slower paced start with their group is good for long term?" names JYP specifically but the post is more of a speculative opinion than a grounded argument.

**Decision rule:** If the evidence is specific, verifiable, and central to the argument, it is analysis. If the evidence is vague, cherry picked, or just enough to sound credible while the post is fundamentally asserting an opinion, it is hot_take.

A third edge case I encountered is posts that express negative emotions or frustration. Posts like "unstanning stray kids??" read as emotional processing but are not positive or celebratory. I labeled these as appreciation when the core of the post was about the poster's personal emotional relationship with the group, since appreciation in this taxonomy captures emotional engagement broadly, not just positive sentiments.

## Data Collection Plan

I collected posts manually from r/kpopthoughts by browsing the subreddit sorted by new and by top posts from the past several months. I copied post titles and body text into a spreadsheet. My target was at least 200 examples with no single label exceeding 70% of the dataset. I aimed for roughly 40% analysis, 35% hot_take, and 25% appreciation, knowing that appreciation posts are somewhat less common on the subreddit since many appreciation posts get removed or redirected to weekly threads. If appreciation was underrepresented after 200 examples, my plan was to search specifically for posts flaired as "Appreciation" to supplement.

Final distribution: 86 analysis (42%), 76 hot_take (37%), 41 appreciation (20%). Appreciation is at the lower end but still meets the requirement of no single class above 70%.

## Evaluation Metrics

Accuracy alone is insufficient because my dataset is imbalanced. With appreciation at only 20% of the data, a model that never predicts appreciation could still achieve reasonable overall accuracy. I will use per class precision, recall, and F1 score to understand how the model performs on each label independently. F1 is particularly important because it balances precision and recall, and I expect the model to struggle with appreciation given the smaller number of training examples. I will also use a confusion matrix to see which specific label pairs are being confused and in which direction.

## Definition of Success

A genuinely useful classifier for this task would need per class F1 of at least 0.60 across all three labels, with overall accuracy above 0.65. Given only 203 training examples and a subjective labeling task, I would accept overall accuracy of 0.60 and F1 above 0.50 for analysis and hot_take as "good enough" for a proof of concept. If appreciation F1 is near zero, I would consider that a meaningful failure that the evaluation report should explain rather than ignore.

The fine-tuned model should meaningfully outperform the zero-shot baseline. If it does not, that suggests either the labels are too easy for a general model or the fine-tuning data is too noisy to help.

## AI Tool Plan

**Label stress testing:** I will give Claude my label definitions and ask it to generate 5 to 10 synthetic posts that sit at the boundary between two labels. If I cannot classify these cleanly, I will tighten my definitions before annotating the full dataset.

**Annotation assistance:** I will not use an LLM to pre-label examples. Given only 203 posts and the subjective nature of this task, I want to read and label each one myself to maintain consistency and catch edge cases in real time.

**Failure analysis:** After training, I will paste my list of wrong predictions into Claude and ask it to identify common patterns (post length, tone, label pair confusion, presence of mixed signals). I will then verify those patterns myself by re-reading the misclassified examples and checking whether the pattern holds.
