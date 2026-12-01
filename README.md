# Navigational Affordance | NMA Computational Neuroscience 2026

A collaborative computational neuroscience project completed as part of the Neuromatch Academy Computational Neuroscience Cohort 2026, exploring navigational affordance representations in human brain activity, behavioural data and computer vision models.

## Project Overview

Navigational affordances describe action-relevant possibilities offered by an environment, such as potential paths through a scene. This project explored how representations of navigational affordances can be investigated using representational similarity analysis (RSA), comparing behavioural and neural representations with representations derived from computer vision models.

The project was based on the dataset and research associated with Bonner & Epstein (2017).

## Research Question

Can representations learned by computer vision models capture representational structure associated with navigational affordances in the human visual system?

Our team explored computer vision models trained for different visual tasks, including depth estimation, scene recognition and semantic segmentation.

## My Contribution: DeepLabV3+ Representational Analysis

My contribution involved exploring **DeepLabV3+ with a ResNet50 encoder** and analysing its intermediate feature representations in relation to brain and behavioural representational dissimilarity matrices (RDMs).

The analysis included:

- Loading and preprocessing the indoor-scene images used in the experiment.
- Running images through DeepLabV3+.
- Extracting intermediate representations from encoder layers, including Layer 1, Layer 3 and Layer 4, as well as additional model components.
- Applying spatial averaging to extracted feature maps.
- Standardising features and applying PCA to retain 95% of the variance.
- Constructing representational dissimilarity matrices using squared Euclidean distance.
- Comparing model-layer RDMs with behavioural and fMRI RDMs using Spearman rank correlation.

## Analysis Pipeline

1. **Image input:** Indoor-scene stimuli from the Bonner & Epstein dataset.
2. **Feature extraction:** Intermediate representations from DeepLabV3+ with a ResNet50 encoder.
3. **Feature processing:** Spatial averaging, standardisation and dimensionality reduction using PCA.
4. **RDM construction:** Pairwise squared Euclidean distances between processed feature representations.
5. **Representational comparison:** RSA using Spearman correlation against behavioural and fMRI RDMs.

## Brain and Behavioural Representations

The comparisons explored the following representational dissimilarity matrices:

- **OPA:** Occipital Place Area
- **PPA:** Parahippocampal Place Area
- **EVC:** Early Visual Cortex
- **NAM:** Navigational Affordance Model / behavioural RDM

## Project Presentation

[View the NeuroCompass project presentation (PDF)](./Neurocompass_Project_Presentation-pdfa-3u.pdf)

## Notebook

[`DeepLabV3Plus_Navigational_Affordance_RSA.ipynb`](./DeepLabV3Plus_Navigational_Affordance_RSA.ipynb)

The notebook documents the computational analysis and visualisations.

## Team Project

This work was completed collaboratively as part of **Team NeuroCompass** during the NMA Computational Neuroscience Academy.

The broader team project explored computer vision models and their representations in relation to navigational affordance and human brain representations. The notebook linked here documents my contribution to the DeepLabV3+ analysis.

## References

1. Bonner, M. F., & Epstein, R. A. (2017). *Coding of navigational affordances in the human visual system.* Proceedings of the National Academy of Sciences (PNAS). https://doi.org/10.1073/pnas.1618228114

2. Kriegeskorte, N., et al. (2008). *Representational similarity analysis – connecting the branches of systems neuroscience.* Frontiers in Systems Neuroscience. https://doi.org/10.3389/neuro.06.004.2008

3. Bonner, M. F., & Epstein, R. A. (2018). *Computational mechanisms underlying cortical responses to the affordance properties of visual scenes.* PLoS Computational Biology. https://doi.org/10.1371/journal.pcbi.1006111

---

*This repository documents a contribution to a collaborative educational research project and is not a standalone or independently conducted research study.*
