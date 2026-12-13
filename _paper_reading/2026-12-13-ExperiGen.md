---
title: "ExperiGen closes the loop between agentic hypothesization and experimentation"
collection: paper_reading
category: autoresearch
permalink: /paper_reading/experigen
---

**One AI agent proposes a hypothesis and another tests it. In ExperiGen, selected for a [NeurIPS 2026 Spotlight](https://neurips.cc/media/neurips-2026/Slides/149912.pdf), the evidence returns to the first agent and shapes its next proposal. Even a failed test can suggest a better question.**

Which variables should a scientist measure? Often, the most interesting answer emerges only after the first experiment. Jishu Sengupta and colleagues have found a way to automate this part of scientific enquiry. Their term for it is [*Agentic Hypothesization and Experimentation*](https://behavior-in-the-wild.github.io/experigen).

Many AI systems can suggest explanations for patterns in unstructured data and judge them by their predictive accuracy. Others can run statistical tests once a researcher has specified the hypothesis and the variables. The central contribution of ExperiGen is a **propose–test loop** that links these activities. The result of each test can change both the explanation under consideration and the choice of what to measure next.

Consider four words from the floor of the US Congress. In a collection of speeches, ExperiGen found that the phrase ‘I ask unanimous consent’ was significantly associated with Republican speakers. A random split of the speeches into two sets, one to discover the association and another to test it, could easily have confirmed the finding.

The agents pursued a different explanation. Perhaps the phrase revealed who was managing the business of the chamber. That idea called for a new variable — which party held the majority when each speech was made. Some 95% of the speeches came from sessions with a Republican majority, an imbalance that a random split would tend to preserve. Once the agents accounted for majority status, the apparent link to party affiliation all but disappeared. In a Congress controlled by Democrats, [the association reversed](https://arxiv.org/pdf/2602.07983v1#page=28).

What impressed me was how the agents arrived at a test in which the two explanations made opposite predictions. In the inner loop of ExperiGen, a large language model acting as the Generator proposes a hypothesis in words. Its counterpart, the Experimenter, turns those words into measurable features, chooses which other variables to account for and writes code to run the analysis. It returns the estimated effect, its statistical significance and possible alternative explanations. The Generator can then revise the claim and ask for a test that distinguishes between the alternatives (Fig. 1).

[![ExperiGen’s two agents use a citation indicator to test an idea about persuasion and return the results to the agent that proposed it.]({{ '/images/ExperiGen-fig1.png' | relative_url }})]({{ '/images/ExperiGen-fig1.png' | relative_url }})

**Fig. 1 &#124; The propose–test loop in action.** The Generator proposes that replies citing a source are more persuasive. The Experimenter records which replies contain citations and tests how often they change someone’s mind. The evidence returns to the Generator, which can now ask whether citations explain the apparent advantage of writing a longer reply. From [Sengupta et al., Fig. 1](https://arxiv.org/pdf/2602.07983v1#page=4).
{: .small}

The outer loop determines which line of enquiry to pursue next. The Generator consults a [record of accepted and rejected hypotheses](https://neurips.cc/media/neurips-2026/Slides/149912.pdf#page=8), together with the evidence for each. A failed test can therefore redirect the search long after the agents have abandoned the original idea.

The authors draw inspiration from Bayesian optimisation, a way of choosing which costly experiment to do next. Here, the language model’s implicit beliefs guide the choice. A prompt asks it to weigh plausibility against novelty, with no explicit calculation of a Bayesian posterior or numerical optimisation of that trade-off. In my view, the ingenuity lies in how the authors have connected familiar techniques to make evidence guide the search.

How much of ExperiGen’s success can be attributed to this loop? On *Change My View*, a Reddit forum in which people invite others to challenge their opinions, the system found that 19.9% of first replies were credited with changing the original poster’s mind, compared with 9.5% of subsequent replies. In 2016, [Chenhao Tan and colleagues](https://arxiv.org/pdf/1602.01103#page=4) had already reported an advantage for people who joined these discussions early.

Being quick and being first are different things. A reply posted five minutes into a discussion might be the first in one thread and the twentieth in another. ExperiGen found that both timing and position predicted success. Its ability to separate the two owes much to its code interpreter, which can group replies by discussion and sort them by time. In this comparison, two earlier systems, [HypoGeniC](https://arxiv.org/abs/2404.04326) and [HypotheSAEs](https://arxiv.org/abs/2502.04382), extracted features from individual replies. A reply read in isolation gives little indication of its place in the queue.

The strongest evidence for the value of the propose–test loop comes from a [comparison in the original paper](https://arxiv.org/pdf/2602.07983v1#page=16). The authors allowed the same number of calls to the language model for refining hypotheses as for testing independent ideas in parallel. On data that differed from those used to generate the hypotheses, refinement improved accuracy by 5 percentage points in predicting which headlines would attract more clicks, and by 8 points in spotting deceptive hotel reviews.

Some of the gain might be down to how the systems selected their best ideas. The parallel approach kept the largest effects, whereas ExperiGen also favoured diversity. But a second comparison suggests that the substance of the feedback mattered. Giving the Generator only a yes-or-no verdict on each proposal halved the number of statistically significant hypotheses on both tasks.

The freedom that allows the agents to expose a misleading association can also help them generate one. An agent can use a chance pattern to devise a more specific hypothesis and then find support for it in the same observations. The Bonferroni correction the authors apply to successive refinements of each idea offers no guarantee against false positives across the entire search.

The authors [held data in reserve](https://arxiv.org/pdf/2602.07983v1#page=7) to check their findings. A further test [reported at NeurIPS](https://neurips.cc/media/neurips-2026/Slides/149912.pdf#page=13) is particularly encouraging. The team preregistered 16 hypotheses about persuasion on *Change My View*. On fresh data, 11 showed statistically significant effects in the predicted direction. I would still want to know how the authors account for all the claims tested together and how often the findings replicate independently.

Even a reproducible predictor might amount to a clever piece of automated feature engineering. Would a scientist advise a graduate student to spend months investigating it? In the [initial study](https://arxiv.org/pdf/2602.07983v1#page=20), five academics assessed the novelty and testability of ideas about persuasion, along with the rigour of the proposed experiments. Of [25 assessments](https://arxiv.org/pdf/2602.07983v1#page=10), 22 rated an idea as moderately or strongly novel and 19 recommended pursuing it. The authors had sampled from ideas already judged novel on this one task.

The [conference report](https://neurips.cc/virtual/2026/loc/sydney/poster/149912) expands the evaluation to 26 specialists. The comparison I would most like to see is a blinded one. Given a representative sample of proposals from ExperiGen, other AI systems and human researchers, which projects would reviewers choose to pursue?

The authors went a step further with a commercial website. Having observed that visitors seldom saw sign-up forms placed at the foot of a page, the agents investigated which design features might help a form stand out wherever it appeared. One suggestion was to centre the form horizontally and give it a soft shadow (Fig. 2).

[![Three examples of horizontally centred web forms with a soft shadow against the page behind them.]({{ '/images/ExperiGen-fig9.png' | relative_url }})]({{ '/images/ExperiGen-fig9.png' | relative_url }})

**Fig. 2 &#124; A design worth testing.** In the authors’ [observational analysis](https://arxiv.org/pdf/2602.07983v1#page=27), the sign-up rate was 1.08% for horizontally centred forms with a soft shadow and 0.28% for other designs. The forms shown here illustrate those features. From [Sengupta et al., Fig. 9](https://arxiv.org/pdf/2602.07983v1#page=25).
{: .small}

The company randomly assigned half its traffic to the redesigned page and half to the original. The authors [report 15,100 sign-ups](https://arxiv.org/pdf/2602.07983v1#page=10) for the new version and 3,400 for the original, an increase of 344%. This is compelling evidence that the redesign increased sign-ups on that website. Testing the two changes together leaves the contribution of each unresolved.

The [wider set of trials reported at NeurIPS](https://neurips.cc/virtual/2026/loc/sydney/poster/149912) puts this striking example in perspective. Across seven companies and 5.1 million users, 15 of 25 A/B tests yielded a statistically significant effect. In 14 of those 15, the effect was in the predicted direction.

The authors now report [19 tasks](https://neurips.cc/virtual/2026/loc/sydney/poster/149912), including analyses of clinical data and single-cell RNA sequencing data. A medical researcher might recognise a counterpart to the congressional example in a change in how hospitals code diagnoses. Establishing the biological or clinical significance of a finding still calls for independent tests in the relevant setting.

The website trials suggest an experiment to test whether the propose–test loop itself accelerates discovery. This time, I would randomise access to ExperiGen among research teams tackling comparable questions on equal budgets. I would measure how long it takes each team to reach a finding that another group can reproduce. One way an AI system might shorten that time is by showing a researcher, early on, which promising idea to abandon.

*J. Sengupta et al.* [Accelerating Social Science Research via Agentic Hypothesization and Experimentation](https://arxiv.org/abs/2602.07983v1). The expanded work was selected for a [NeurIPS 2026 Spotlight](https://neurips.cc/media/neurips-2026/Slides/149912.pdf) under the title [*ExperiGen: Agentic Hypothesis Discovery from Observational Data*](https://neurips.cc/virtual/2026/loc/sydney/poster/149912).
{: .small}
