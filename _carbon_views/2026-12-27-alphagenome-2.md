---
title: "Reading genetic variation in cellular context"
date: 2026-12-27
permalink: /carbon_views/alphagenome-2/
excerpt: "Single-cell atlases capture the diversity of human cells, but often lack the genetic diversity needed to study regulatory variants. AlphaGenome 2 connects these resources with sequence-based predictions, expanding the biological questions that can be addressed using existing data."
---

Single-cell atlases capture the diversity of human cells, but often lack the genetic diversity
needed to study regulatory variants. AlphaGenome 2 connects these resources with
sequence-based predictions, expanding the biological questions that can be addressed using
existing data.

![AlphaGenome 2 overview]({{ site.baseurl }}/images/alphagenome-2-figure1.png)

*Figure: AlphaGenome 2 inputs, architecture, predictions and capabilities. Source: [Gayoso et al., Figure 1](https://doi.org/10.64898/2026.11.11.765857), CC BY-NC 4.0.*


Although most cells in the human body share the same genome, they use it in different ways. A
genetic variant may increase the expression of a gene in one cell type but decrease it in another,
making its effects difficult to resolve in bulk tissue measurements. Understanding such
context-dependent effects is particularly important for interpreting genome-wide association studies
(GWAS), which have identified thousands of disease-associated loci without necessarily revealing
their underlying mechanisms. Single-cell technologies provide an opportunity to investigate these
mechanisms at higher resolution. However, an atlas containing millions of cells may represent only
a handful of individuals. Increasing cellular diversity does not necessarily increase genetic
diversity. In a recent preprint, Gayoso and colleagues introduce AlphaGenome 2 (AG2), a
computational approach to bridging this gap.

Sequence-based models have become increasingly capable of predicting molecular phenotypes
from DNA. Enformer extended the modelling of long-range regulatory interactions, while the
original AlphaGenome unified predictions across multiple molecular readouts. However, models
that predict a predefined set of molecular profiles remain limited in their ability to distinguish
closely related cell states. AG2 builds on previous efforts in cellular conditioning by incorporating
information about the cellular environment throughout its network. This allows the model to learn
different representations of the same DNA sequence depending on the cellular context. Importantly,
these representations can be derived from newly acquired single-cell expression profiles, enabling
predictions in previously unseen cell states without dataset-specific retraining.

The importance of this approach is illustrated by a variant associated with opposing effects on
IL20RA expression across tissues. AG2 predicts that the variant disrupts an activating transcription
factor binding motif in epithelial cells but a repressive motif in endothelial cells. These predictions
offer a possible explanation for genetic effects that appear contradictory in bulk measurements.
Beyond individual examples, AG2 increases the recall of putatively causal regulatory variants from
16% to 30% at 90% precision on the TenK10K single-cell expression quantitative trait locus
benchmark. Although the improvement is substantial, most benchmark-positive variants remain
undetected at this precision. AG2 may therefore be more useful for prioritising candidate
mechanisms than for ruling them out.

What makes this development particularly interesting is the opportunity to revisit existing
biological data. Many single-cell atlases were generated to characterise cellular diversity rather than
investigate genetic variation. By conditioning on expression profiles, AG2 allows researchers to
explore regulatory variant effects and infer unmeasured molecular features from these resources.
Furthermore, the availability of an application programming interface and precomputed predictions
for nearly seven million variants across 510 biological conditions makes these computational
capabilities accessible without requiring individual laboratories to train their own models. Rather
than replacing large genetic cohorts or multimodal experiments, such resources could help
researchers determine which additional measurements would be most informative.



An important question, however, is how improvements in predictive performance translate into
biological discoveries. At a locus associated with inflammatory bowel disease, AG2 recovers a
previously established regulatory mechanism involving a non-coding variant, its distal target gene
ETS2 and the relevant immune cell lineage. This demonstrates the model's ability to recover known
biology, but the original discovery did not depend on AG2. A more direct assessment of its
discovery potential would involve prospectively testing mechanisms nominated by the model. One
opportunity is its prediction that a variant associated with COVID-19 severity preferentially reduces
CXCR6 expression in particular immune cell states. Experimental investigation of this prediction
would provide evidence beyond the retrospective recovery of established mechanisms.

Even experimentally confirming a variant's effect on gene expression would represent only one step
towards explaining disease. Changes in molecular phenotypes may influence cellular behaviour,
interactions between cells and ultimately tissue function. The causal relationships connecting these
processes remain difficult to establish. Models that incorporate spatial information, additional
molecular modalities and dynamic responses to perturbations could help investigate these
relationships. A broadly trained model might also serve as a reference against which unusual
regulatory activities in specific biological contexts can be examined, although deviations from its
predictions would need to be distinguished from model errors.

The development of reliable predictive models may have broader implications for emerging agentic
approaches to biological research. AI agents can generate and refine hypotheses rapidly, but
biological experimentation imposes much longer iteration cycles. Models such as AG2 could
provide a means of exploring alternative regulatory hypotheses in silico before undertaking targeted
experiments. Extending their predictive capabilities across biological contexts could increase the
range of hypotheses that can be investigated computationally. The opportunity is not simply to
make individual predictions faster, but to enable more iterative approaches to scientific
investigation.

However, repeated computational predictions do not constitute independent biological evidence. An
agent may converge on a mechanism that reflects the biases of its underlying models rather than the
behaviour of living cells. Reliable computational experimentation will therefore require
complementary molecular measurements, diverse and independent validation datasets, and models
that communicate uncertainty in their predictions. Experimental feedback must remain an integral
part of this process. Ultimately, the value of genomic foundation models may lie not in a single
prediction or even a single discovery, but in their ability to support a research process that
repeatedly leads to new, experimentally supported biological knowledge.
