---
title: "ExperiGen closes the loop between agentic hypothesization and experimentation"
collection: paper_reading
category: autoresearch
permalink: /paper_reading/experigen
---

**In a collection of US congressional speeches, ‘I ask unanimous consent’ looked like a verbal signature of Republicans. Yet in sessions with a Democratic majority, [Democrats used the phrase more often](https://arxiv.org/html/2602.07983v1#S8.SS2).**

Testing the finding on another random sample of speeches might well have confirmed it. Some 95% of the speeches came from sessions with a Republican majority, an imbalance that a random split would tend to preserve.

Two AI systems, HypotheSAEs and ExperiGen, picked up the association. Both had access to information about each congressional session. ExperiGen used it to devise a test that could distinguish between two explanations. If the phrase was a Republican habit, Republicans should still use it more often when in the minority. If it reflected the procedural duties of the majority party, the pattern should reverse.

Once ExperiGen [accounted for the congressional session](https://arxiv.org/html/2602.07983v1#S4.SS2), the original association disappeared. Together with the reversal, this weakens the case for a partisan habit. It leaves open who was managing the agenda when the words were spoken.

That choice of comparison gets to the heart of what Jishu Sen Gupta and colleagues call [*Agentic Hypothesization and Experimentation*](https://arxiv.org/abs/2602.07983v1). Many AI systems propose hypotheses and judge them by how well they predict an outcome. Statistical tools can test for alternative explanations once a researcher specifies what to measure. The central contribution of ExperiGen, selected for a [NeurIPS 2026 Spotlight](https://neurips.cc/media/neurips-2026/Slides/149912.pdf), is to connect these activities in a **propose–test loop** (Fig. 1).

In the inner loop, one AI agent, the Generator, puts an idea into words. A second, the Experimenter, turns the idea into measurable variables, chooses which other factors to account for and writes code to run the test. It sends back an estimate of the effect, its statistical significance and suggestions for what to investigate next.

[![ExperiGen’s two agents use a citation indicator to test an idea about persuasion and return the results to the agent that proposed it.]({{ '/images/ExperiGen-fig1.png' | relative_url }})]({{ '/images/ExperiGen-fig1.png' | relative_url }})

**Fig. 1 &#124; Are arguments with citations more persuasive?** The Experimenter records which replies cite a source and tests whether they are more likely to change someone’s mind. The Generator can then ask whether citations account for the apparent advantage of writing a longer reply. From [Fig. 1 of the preprint](https://arxiv.org/pdf/2602.07983v1#page=4).
{: .small}

The Generator uses this feedback to revise its hypothesis. In the outer loop, it consults a [record of accepted and rejected ideas](https://neurips.cc/media/neurips-2026/Slides/149912.pdf#page=8) to choose a new line of enquiry. The authors [liken this choice to Bayesian optimisation](https://arxiv.org/html/2602.07983v1#S2.SS4.SSS1). The language model’s expectations guide the search, but the analogy has limits. A prompt asks it to weigh plausibility against novelty, without computing a Bayesian posterior or optimising the trade-off numerically.

To my mind, the most revealing experiment in [Table 2 of the February preprint](https://arxiv.org/html/2602.07983v1#S6.SS2) is the one in which the Experimenter could reply [only yes or no](https://arxiv.org/html/2602.07983v1#S6.SS1.SSS3). The Generator could still revise its ideas, yet the number of statistically significant hypotheses fell by half, from 18 to 9 for news headlines and from 16 to 8 for deceptive hotel reviews. **Telling an agent why a proposal failed seems to help it more than simply telling it that it failed.** A verdict alone offers little guidance on whether to try a different phrase or a different Congress.

Another comparison is harder to interpret. Given the [same number of calls to the language model](https://arxiv.org/html/2602.07983v1#S6.SS1.SSS5), ExperiGen outperformed a system that tested independent proposals in parallel. On data from new domains, its accuracy was 5 percentage points higher for predicting which headlines would attract clicks and 8 points higher for detecting deceptive reviews. But the parallel system selected hypotheses with the largest effects, whereas ExperiGen also [favoured diversity](https://arxiv.org/html/2602.07983v1#S2.SS4.SSS2). The gains support the strategy as a whole. How much credit the loop alone deserves remains unclear.

The choice of tools also matters. On *Change My View*, a Reddit forum for debating opinions, [early replies were already known to have an advantage](https://arxiv.org/pdf/1602.01103#page=4). But a reply posted after five minutes might be the first in one discussion and the twentieth in another. ExperiGen found that [both speed and position predicted persuasion](https://arxiv.org/html/2602.07983v1#S8.SS1). The ability to separate the two owes much to the code interpreter, which can sort replies within each discussion. Earlier systems such as HypoGeniC and HypotheSAEs [examined replies in isolation](https://arxiv.org/html/2602.07983v1#S12.SS4), making position hard to infer.

The freedom to follow up a clue has a statistical cost. An agent can seize on a chance pattern, tailor a hypothesis to it and find support for that hypothesis in the very same observations. The authors’ [Bonferroni correction](https://arxiv.org/html/2602.07983v1#S2.SS4.SSS2) covers successive refinements of each idea. Controlling false positives across the entire search also requires accounting for how many ideas were tried and how they were chosen.

Would the associations hold up in fresh data? The authors [held back observations for testing](https://arxiv.org/html/2602.07983v1#S3.SS2) in the original study. At NeurIPS they reported a more stringent check. They preregistered 16 hypotheses about persuasion on *Change My View*. On new data, [11 showed statistically significant associations in the predicted direction](https://neurips.cc/media/neurips-2026/Slides/149912.pdf#page=13). Whether intervening would change anyone’s mind remains open.

On a commercial website, the researchers could intervene. ExperiGen suggested centring a sign-up form horizontally and giving it a soft shadow (Fig. 2). The company randomly split traffic equally between the original page and the redesign. The [February preprint reports a 344% increase in sign-ups](https://arxiv.org/html/2602.07983v1#S4.SS3) on the redesigned page. That is evidence for the redesign as a whole on this site. Separating the effects of centring and shadow would require testing each change on its own.

[![Three examples of horizontally centred web forms with a soft shadow against the page behind them.]({{ '/images/ExperiGen-fig9.png' | relative_url }})]({{ '/images/ExperiGen-fig9.png' | relative_url }})

**Fig. 2 &#124; Two features, one intervention.** Each of these forms sits midway across the page and casts a soft shadow. From [Fig. 9 of the preprint](https://arxiv.org/pdf/2602.07983v1#page=25).
{: .small}

The [NeurIPS slides (p. 13)](https://neurips.cc/media/neurips-2026/Slides/149912.pdf#page=13) report statistically significant effects in 15 of 25 A/B tests across seven companies. The [conference abstract](https://neurips.cc/virtual/2026/loc/sydney/poster/149912) adds that 14 of those 15 effects were in the predicted direction.

A company can put a value on an extra sign-up. How should a scientist distinguish a useful predictor from a discovery worth pursuing? In the [initial study](https://arxiv.org/html/2602.07983v1#S7.SS2), five experts reviewed ideas already judged novel on one task. The [expanded study](https://neurips.cc/virtual/2026/loc/sydney/poster/149912) involved 26 specialists and covered 19 tasks, including analyses of clinical and single-cell data. I would like to see experts in each field review a representative sample of proposals from ExperiGen, other AI systems and human researchers. With the source concealed, which would they choose to test independently?

The website trials randomised visitors. To find out whether ExperiGen accelerates discovery, I would randomise research teams. Teams tackling the same question would have equal budgets for staff time and computing. One group would work as usual and a second would use ExperiGen. A third would test ideas in parallel, using the same models, tools and rules for selecting hypotheses as ExperiGen.

Each team would preregister the same number of predictions for an independent group to test on fresh data. I would measure the time to the first independently replicated finding and the proportion of teams that reached one by a fixed deadline.

For a scholar of Congress, the time saved might be the months otherwise spent explaining a supposedly Republican turn of phrase.

Jishu Sen Gupta *et al.* [Accelerating Social Science Research via Agentic Hypothesization and Experimentation](https://arxiv.org/abs/2602.07983v1). arXiv, 8 February 2026.
{: .small}

Jishu Sengupta *et al.* [ExperiGen: Agentic Hypothesis Discovery from Observational Data](https://neurips.cc/media/neurips-2026/Slides/149912.pdf). NeurIPS 2026 Spotlight presentation.
{: .small}
