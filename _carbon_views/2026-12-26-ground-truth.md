---
title: "The trouble with ground truth"
date: 2026-12-26
permalink: /carbon_views/ground-truth/
excerpt: "A recent study suggests that the apparent ceiling on the performance of histology-based gene expression prediction may partly arise from the use of noisy experimental measurements as ground truth. In some cases, predictions from histology may even denoise spatial transcriptomic data and outperform the measurements themselves."
---

A recent study suggests that the apparent ceiling on the performance of histology-based gene expression prediction may partly arise from the use of noisy experimental measurements as ground truth. In some cases, predictions from histology may even denoise spatial transcriptomic data and outperform the measurements themselves.

Paper: Jean-Philippe Vert, *Beyond the noisy ground truth: when do in silico predictions outperform spatial transcriptomics observations?* bioRxiv (2026). DOI: [10.64898/2026.12.11.773232](https://doi.org/10.64898/2026.12.11.773232)


Computational methods for predicting spatial gene expression from histological images often yield seemingly modest performance. Yet this may partly reflect the limitations of the experimental measurements used for evaluation. In a recent preprint, Jean-Philippe Vert challenges the assumption that experimental measurements constitute an infallible gold standard and puts forward a provocative hypothesis: in silico predictions may sometimes be more accurate than the observations against which they are evaluated.

Vert’s reasoning stems from the fact that spatial transcriptomics technologies face an inherent trade-off between spatial resolution and detection sensitivity. Experimental measurements therefore provide noisy samples of an underlying gene expression signal. Against this background, Vert seeks to answer two questions. When can an in silico prediction be more accurate than a physical measurement? And how can measurement precision be estimated when the true expression level is unknown?

Through mathematical derivation, Vert establishes a criterion for determining when predictions outperform experimental observations. Let $P$, $O$ and $T$ denote predicted, observed and true gene expression, respectively. Assuming that predictions and observations are conditionally independent given the true expression and that measurements are conditionally unbiased, a prediction is more strongly correlated with the truth than the observation is if and only if

$$\mathrm{Corr}(P,O)>\mathrm{Corr}(O,T)^2.$$

![Figure 1: regimes where predictions outperform observations]({{ site.baseurl }}/images/ground-truth-figure1.gif)

*Figure 1. Regimes in which predictions can outperform experimental observations. Source: [Vert (2026), bioRxiv](https://doi.org/10.64898/2026.12.11.773232).*


To address the second question, Vert develops estimators of measurement precision for three commonly used data representations — raw counts, log-transformed counts and proportions. Importantly, he emphasises that the correlation between predictions and observations and the estimate of measurement precision must be calculated on the same scale.

To evaluate the proposed framework, Vert conducts a series of experiments. In a cross-patient analysis of 23 prostate cancer tissue sections from two patients, predictions from histology significantly outperform experimental measurements for 12.5% of the tested slide–gene pairs on the log-count scale and 5.6% on the proportion scale. Vert further illustrates these findings using two genes, EPCAM and FOXA1. Their observed expression maps appear speckled, whereas the histology-based predictions reveal spatial patterns resembling those obtained by averaging expression across neighbouring spots.

![Figure 4: observed and predicted expression for EPCAM and FOXA1]({{ site.baseurl }}/images/ground-truth-figure4.png)

*Figure 4. Observed, smoothed and histology-predicted expression for EPCAM and FOXA1. Source: [Vert (2026), bioRxiv](https://doi.org/10.64898/2026.12.11.773232).*


To further assess whether the predictions genuinely outperform the observations, Vert splits the observed counts into two halves. If the prediction correlates more strongly with the second half than the first half does, this supports the conclusion that the prediction is more accurate than the half-depth measurement. Among the slide–gene pairs identified by the test at half sequencing depth, 98.8% on the log-count scale and 96.1% on the proportion scale were confirmed using the held-out counts.

What I find particularly appealing about this study is that it encourages researchers to rethink what constitutes ground truth. In biological research, we often take experimental measurements for granted as the reference against which computational predictions should be evaluated.

However, several limitations remain. Although the central mathematical result does not require a specific noise distribution, estimating measurement precision in practice requires additional assumptions. For example, to estimate measurement precision on the log-count scale, Vert assumes that the underlying expression rates across spots follow a Gamma distribution. Given the complexity and heterogeneity of biological tissues, it remains unclear how robust these estimates are to departures from the assumed distribution.

Overall, I find this work innovative, although further validation is needed because true expression levels are not directly observable. One particularly promising direction would be to extend this framework to other biological prediction tasks in which experimental measurements are themselves noisy. Accounting for measurement noise could help researchers distinguish limitations in predictive models from those inherent in the experimental data used to evaluate them.