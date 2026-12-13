---
title: "AI puts its own ideas about human behaviour to the test"
collection: paper_reading
category: autoresearch
permalink: /paper_reading/experigen
---

**An AI system called ExperiGen uses the outcome of one statistical test to decide what to investigate next. Its promise for social scientists is perhaps clearest in a hypothesis it discarded.**

How much can four words reveal about a politician’s views? In a collection of speeches delivered in the US Congress, the phrase ‘I ask unanimous consent’ was significantly associated with Republican speakers. Yet when Democrats controlled Congress, the same words were more likely to be spoken by a Democrat.

In [work selected for a NeurIPS 2026 Spotlight](https://neurips.cc/virtual/2026/loc/sydney/poster/149912), Jishu Sengupta and colleagues describe how two artificial-intelligence (AI) agents came to look for this reversal. Having spotted the association with Republicans, the agents pursued a hunch that the phrase might signal who was managing the business of the chamber. Some 95% of the speeches analysed came from sessions in which Republicans held the majority. Once the agents accounted for majority status, the apparent link to party affiliation all but disappeared.

The original finding could easily have survived a conventional check. Splitting the speeches at random into two sets, one to discover the association and another to test it, would tend to preserve the political imbalance in both. What impressed me was that the agents had identified the circumstances in which the two explanations made opposite predictions.

This is a tricky step to automate. Many AI systems that generate hypotheses from text judge them by how well they predict outcomes in previously unseen examples. Others can run sophisticated statistical tests, provided that a researcher specifies the hypothesis and the variables of interest. But it often takes a first round of analysis to work out which variables matter.

In ExperiGen, two agents powered by large language models take turns. One, the Generator, proposes a hypothesis. The other, the Experimenter, works out how to measure the quantities involved, writes code to analyse the data and reports the size and statistical significance of the effect. Its suggestions for further tests help the Generator refine the original idea (Fig. 1).

[![ExperiGen’s two agents use a citation indicator to test an idea about persuasion and return the results to the agent that proposed it.]({{ '/images/ExperiGen-fig1.png' | relative_url }})]({{ '/images/ExperiGen-fig1.png' | relative_url }})

**Fig. 1 &#124; What makes an argument persuasive?** The Experimenter records whether each reply in an online debate cites a source and tests whether replies with citations are more likely to change someone’s mind. The Generator could then ask whether citations account for the apparent advantage of writing a longer reply. From [Sengupta et al., Fig. 1](https://arxiv.org/pdf/2602.07983v1#page=4).
{: .small}

This exchange sits within a broader search. Drawing on a bank of hypotheses that have passed earlier tests, the Generator proposes fresh lines of enquiry. The authors liken this process to Bayesian optimisation, a way of choosing which costly experiment to do next. The analogy goes only so far. A prompt asks the language model to weigh plausibility against novelty using its implicit knowledge. There is no explicit calculation of a Bayesian posterior or numerical optimisation of that trade-off.

The advance, in my view, lies in how the authors connect familiar techniques. A statistical test can change both the way an idea is measured and the direction of the search. But which parts of that process actually require an agent to reason about earlier results?

Consider one of the ten tasks the authors set ExperiGen. On *Change My View*, a Reddit forum in which people invite others to challenge their opinions, the system found that 19.9% of first replies were credited with changing the original poster’s mind, compared with 9.5% of subsequent replies. In 2016, [Chenhao Tan and colleagues](https://arxiv.org/pdf/1602.01103#page=4) had already reported an advantage for people who joined these discussions early.

Being quick and being first are different things. A reply posted five minutes into a discussion might be the first in one thread and the twentieth in another. ExperiGen found that both timing and position predicted success. Its ability to separate the two owes much to its code interpreter, which can group replies by discussion and sort them by time. In this comparison, two earlier systems, [HypoGeniC](https://arxiv.org/abs/2404.04326) and [HypotheSAEs](https://arxiv.org/abs/2502.04382), extracted features from individual replies. A reply read in isolation gives little indication of its place in the queue.

The strongest evidence for the value of following up a lead comes from a [comparison in the appendix](https://arxiv.org/pdf/2602.07983v1#page=16). The authors allowed the same number of calls to the language model for refining hypotheses as for testing independent ideas in parallel. On data that differed from those used to generate the hypotheses, refinement improved accuracy by 5 percentage points in predicting which headlines would attract more clicks, and by 8 points in spotting deceptive hotel reviews.

Some of the gain might be down to how the systems selected their best ideas. The parallel approach kept the largest effects, whereas ExperiGen also favoured diversity. But a second comparison suggests that the substance of the feedback mattered. Giving the Generator only a yes-or-no verdict on each proposal halved the number of statistically significant hypotheses on both tasks.

The very freedom that allows the agents to expose a misleading association can also help them generate one. An agent can use a chance pattern to devise a more specific hypothesis and then find support for it in the same observations. The authors tighten the threshold for statistical significance to account for the number of refinements of each idea. This Bonferroni correction alone offers no guarantee against false positives across the entire search. The authors also [report a separate analysis](https://arxiv.org/pdf/2602.07983v1#page=7) of data held in reserve. For such a check to be convincing, the hypotheses, measurements and tests should be fixed in advance, with a correction covering all the claims tested together.

Even a reproducible predictor might amount to a clever piece of automated feature engineering. Would a scientist advise a graduate student to spend months investigating it? Sengupta and colleagues asked five academics to make just such a judgement. The reviewers assessed the novelty and testability of hypotheses about persuasion, along with the rigour of the proposed experiments. Of [25 assessments](https://arxiv.org/pdf/2602.07983v1#page=10), 22 rated an idea as moderately or strongly novel and 19 recommended pursuing it.

How often would a typical run yield such a proposal? The [study protocol](https://arxiv.org/pdf/2602.07983v1#page=20) describes sampling from ideas already judged novel on this one task. A larger panel could compare a representative sample of the agents’ output with proposals from researchers and other AI systems, without knowing which came from whom.

The authors went a step further with a commercial website. Having observed that visitors seldom saw sign-up forms placed at the foot of a page, the agents investigated which design features might help a form stand out wherever it appeared. One suggestion was to centre the form horizontally and give it a soft shadow (Fig. 2).

[![Three examples of horizontally centred web forms with a soft shadow against the page behind them.]({{ '/images/ExperiGen-fig9.png' | relative_url }})]({{ '/images/ExperiGen-fig9.png' | relative_url }})

**Fig. 2 &#124; A design worth testing.** In the authors’ [observational analysis](https://arxiv.org/pdf/2602.07983v1#page=27), the sign-up rate was 1.08% for horizontally centred forms with a soft shadow and 0.28% for other designs. The forms shown here illustrate those features. From [Sengupta et al., Fig. 9](https://arxiv.org/pdf/2602.07983v1#page=25).
{: .small}

The company randomly assigned half its traffic to the redesigned page and half to the original. The authors [report 15,100 sign-ups](https://arxiv.org/pdf/2602.07983v1#page=10) for the new version and 3,400 for the original, an increase of 344%. This is compelling evidence that the redesign increased sign-ups on that website. Testing the two changes together leaves the contribution of each unresolved.

Most of ExperiGen’s findings remain observational. Even so, the congressional example has an intriguing parallel in medicine. A researcher might ask whether an association found in hospital records survives a change in how diagnoses are coded. The ability to analyse text, images and relationships between observations makes the approach appealing across disciplines. Its value to biologists and clinicians will depend on whether the hypotheses it generates from their data stand up to independent tests.

The website experiment suggests a way to test the larger claim in the paper’s title, that ExperiGen accelerates research. This time, I would randomise access to the tool among research teams tackling comparable questions on equal budgets. I would measure how long it takes each team to reach a finding that another group can reproduce. One way an AI system might shorten that time is by showing a researcher, early on, which promising idea to abandon.

*J. Sengupta et al.* [Accelerating Social Science Research via Agentic Hypothesization and Experimentation](https://arxiv.org/abs/2602.07983v1). Expanded version selected for a [NeurIPS 2026 Spotlight](https://neurips.cc/media/neurips-2026/Slides/149912.pdf).
{: .small}
