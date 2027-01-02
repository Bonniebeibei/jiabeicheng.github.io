---
title: "Seeing beyond H&E"
date: 2027-01-02
permalink: /carbon_views/seeing-beyond-h-and-e/
excerpt: "Paladin predicts spatially aligned molecular profiles from H&E slides, opening opportunities for cancer discovery while raising questions about validation and bias."
---

Paper: Wenhui Lei et al., [*An AI framework for virtual spatial multi-omics and population-scale cancer discovery*](https://arxiv.org/html/2612.47331v1), arXiv (2026).

[![Overview of Paladin's training data, virtual spatial multi-omics prediction, and clinical applications](../../images/seeing-beyond-h-and-e-figure1.png)](../../images/seeing-beyond-h-and-e-figure1.png)

*Figure 1. Overview of Paladin's training data, prediction framework, and clinical applications. Reproduced without modification from [Lei et al. (2026), Figure 1](https://arxiv.org/html/2612.47331v1), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

Even among patients with the same type and stage of cancer, survival and treatment responses can vary considerably. Identifying reliable prognostic and predictive biomarkers is therefore critical. Recent advances in spatial omics have provided unprecedented opportunities to identify such biomarkers. However, their validation across large patient cohorts and diverse clinical settings is hampered by the high cost of spatial profiling.

By contrast, haematoxylin and eosin (H&E)-stained slides are routinely collected during cancer diagnosis and are widely available in clinical archives. Predicting molecular profiles from these slides *in silico* could therefore reduce the cost of molecular profiling and accelerate biomarker discovery.

Previous studies have already demonstrated the potential of this approach by predicting protein or RNA expression from H&E images. However, most of these efforts have focused on a single molecular layer. In a recent preprint, Lei and colleagues seek to address this gap by introducing Paladin, an AI framework that predicts multiple spatially aligned molecular profiles from routine histological images.

Specifically, the authors used a pretrained pathology foundation model to extract histological features and developed a hierarchical architecture to predict multiple molecular layers. Predictions of upstream molecular states inform those of downstream layers, allowing the model to incorporate relationships across different levels of molecular regulation.

To evaluate the effectiveness of Paladin, the authors assessed its ability to predict protein expression, gene expression and copy-number alterations, as well as its utility in survival prediction and molecular biomarker classification. Across ten independent clinical cohorts comprising 1,643 patients, survival models based on virtual multi-omic profiles achieved a pooled C-index of 0.663 after pretraining and fine-tuning, compared with 0.611 for matched models based on H&E features alone.

To explore the biological insights offered by virtual spatial multi-omics, the authors developed Sword, a model that integrates predicted molecular profiles with spatial neighbourhood information. Unsupervised clustering of the resulting representations identified 24 distinct tissue niches across four cancer types. In breast cancer, proliferative tumour niches were associated with higher tumour grades and poorer survival, whereas an immune-rich niche was associated with more favourable outcomes. Further analysis revealed that breast tumours with a greater copy-number alteration burden exhibited higher proportions of proliferative and epithelial–mesenchymal transition (EMT)-associated niches but a lower proportion of the immune-rich niche.

What I find most appealing about this study is the potential to discover and evaluate candidate biomarkers by leveraging large-scale resources such as The Cancer Genome Atlas (TCGA). However, several limitations remain. Although the authors evaluated the predictive performance of Paladin in independent cohorts, the spatial niches were largely identified and characterised using TCGA data. Further validation using independent cohorts with experimentally measured spatial multi-omic profiles would therefore be valuable.

Another concern is the extent to which biases in the training data may affect the inferred molecular profiles. For instance, the mean Pearson correlation between predicted and measured spatial gene expression was approximately 0.21 on external HEST slides for the selected gene panels. Such modest correlations highlight the importance of independently validating the biological interpretations derived from virtual molecular profiles.

The findings also raise an intriguing question: if virtual multi-omic profiles are derived entirely from H&E images, why can they outperform the underlying H&E embeddings in downstream prediction tasks? The authors suggest that molecular supervision reorganises information already present in histological images into biologically meaningful representations, an explanation that remains to be validated.