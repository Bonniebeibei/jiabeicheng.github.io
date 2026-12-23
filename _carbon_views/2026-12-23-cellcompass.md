---
title: "How do AI agents model context-dependent cellular dynamics?"
date: 2026-12-23
permalink: /carbon_views/cellcompass/
excerpt: "Many dynamic modelling approach have been developed to help researchers explore how cells change their state in living systems. However, no single modelling approach work equally well across all biological contexts. Recently , a new preprint proposes CellCompass, which leverages an AI agent to automatically design dynamical formulations tailored different biology contexts."
---

**Paper:** Zhang et al., “Building virtual cell dynamics that evolve with biological measurements” (bioRxiv preprint). DOI: [10.64898/2026.10.23.761350](https://doi.org/10.64898/2026.10.23.761350)

Many dynamic modelling approach have been developed to help researchers explore how cells change their state in living systems. However, no single modelling approach work equally well across all biological contexts. Recently , a new preprint proposes CellCompass, which leverages an AI agent to automatically design dynamical formulations tailored different biology contexts.

![CellCompass workflow for modelling virtual-cell dynamics]({{ site.baseurl }}/images/cellcompass-figure1.jpg)

*Figure 1. CellCompass maps biological questions and single-cell measurements to co-evolving virtual-cell dynamics. Source: Zhang et al., [bioRxiv](https://doi.org/10.64898/2026.10.23.761350).*

To comprehensively evaluate the ability of CellCompass to model cellular dynamics, the authors constructed a benchmark dataset DynBench100, and demonstrated that CellCompass achieved the highest overall performance among the general-purpose coding agents and biomedical agents tested.

To illustrate the advantages of context-dependent dynamical modelling, the authors presented four case studies. First, they applied CellCompass to an epithelial–mesenchymal transition (EMT) dataset covering four different cancer cell lines. CellCompass fitted condition-specific models and revealed that the same stimulus could induce distinct cell-state trajectories depending on the cancer cell line. This suggests that CellCompass can provide biological insights through context-specific modelling. 

Next, the authors showed how CellCompass designed a new method PulseBridge to introduce metabolic RNA-labelling measurements as directional information, thereby enabling the inference of  the direction of molecular changes following drug perturbation. In addition, CellCompass defined a new metric, pulse-control identifiability error (PCIE), to evaluate directional fidelity. 

The authors then demonstrated how CellCompass incorporated clonal information into a dynamical model to develop LineageBridge, enabling the prediction of future fates from early single-cell states. These two cases demonstrate that CellCompass can automatically incorporate new measurement modalities into the design of new algorithms when exisiting models are insufficient.

Finally, the authors used Cellcompass to address the challenging task of modelling surface-protein dynamics. Changes in surface-protein abundance are not necessarily synchronous with changes in the corresponding transcipt levels. To address this challenge, CellCompass designed ProteinBridge, which used iime-resolved CITE-seq to generate predictions consistent with known megakaryocyte-erythroid biology and the RNA-surface protein obserbed in the dataset.

Taken together, what makes Cellcompass particularly promising is its ability to leverage the flexibility of AI agent to model cellular dynamics. Personally speaking, this flexibility offers a promising direction for agentic scientific discovery, as biological processes are inherently context-dependent and no single method works equally well across all biological contexts.

However, one potential limitation of Cellcompass is that it organises approaches to modellling cellular dynamics within a general mathematical framework and restricts the agent’s design choices to a set of model components. I find this structured design particularly sensible because it may improve both controllability and interpretability of the modelling process. However, it may also limit the exploration of alternative forms of dynamical modelling. It also remains unclear whether this strategy could be extended to other tasks, such as inferring spatial gene expression from histological image, for which a common mathematical framework may be less straightforward to establish.

Overall, I find this work exciting because it illustrates how the flexibility of AI agents can be harnessed to address biological problems. It also raises the possibility that, in the future, formulating biological problems in computational terms may become more important than designing specific algorithms to solve them.