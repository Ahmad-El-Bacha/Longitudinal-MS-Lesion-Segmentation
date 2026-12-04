# Longitudinal-MS-Lesion-Segmentation
Development and optimization of a triplanar U-Net for new multiple sclerosis lesion segmentation in longitudinal MRI scans, incorporating temporal change gating, probability averaging, and cross-time feature matching.
# Longitudinal MS Lesion Segmentation

### Development, Optimization and Extension of a Triplanar U-Net

**Ahmad El Bacha**  
American University of Beirut (AUB)  
Department of Electrical and Computer Engineering  
VIPP 301A — Vertically Integrated Project

## Project Overview

This project investigates the automatic segmentation of new multiple sclerosis (MS) lesions using longitudinal FLAIR MRI scans.

The research progressed from the reconstruction of an existing triplanar U-Net architecture to systematic hyperparameter optimization, evaluation on an expanded dataset, and the development of three contributions aimed at improving segmentation and lesion detection performance.

## Model Development

### Original Model

A shared 2D U-Net processes corresponding baseline and follow-up MRI slices across three anatomical orientations. The resulting predictions are combined through lesion-wise voting.

### Contribution 1 (C1) — Temporal Change Modeling and 2.5D Context

- Shared encoder for baseline and follow-up scans.
- Explicit temporal change gates at multiple feature levels.
- Neighboring-slice inputs to incorporate additional spatial context.

### Contribution 2 (C2) — Probability Averaging

An alternative inference strategy that replaces lesion-wise voting with equal probability averaging across the three anatomical orientations.

This contribution requires no additional model training and can be applied independently to different architectures.

### Contribution 3 (C3) — Local Cross-Time Feature Matching

An extension of Contribution 1 that establishes local correspondences between baseline and follow-up feature representations before temporal change modeling, improving the network's ability to compare longitudinal information.

## Repository Structure

| Notebook | Description |
|---|---|
| Original_Model.ipynb | Original architecture with lesion-wise voting |
| C1_and_C2.ipynb | Temporal change modeling with both inference strategies |
| C3_and_C2.ipynb | Cross-time feature matching with both inference strategies |

## Experimental Results

### Quantitative Evaluation

All final configurations were evaluated using a common dataset of 100 longitudinal cases, divided into 50 training, 10 validation and 40 testing cases.

| Model | Mean Dice | Median Dice | Zero-Dice Cases |
|---|---:|---:|---:|
| Original | 0.4842 | 0.5653 | 5/40 |
| Original + C2 | 0.5146 | 0.5736 | 5/40 |
| C1 | 0.5005 | 0.5956 | 5/40 |
| C1 + C2 | 0.5215 | 0.5861 | 5/40 |
| C3 | 0.5084 | 0.5989 | 6/40 |
| **C3 + C2** | **0.5260** | 0.5724 | 6/40 |

The final C3+C2 configuration achieved the highest mean Dice score, representing an approximately **8.6% relative improvement** over the original model.

### Exploratory Manual Lesion-Wise Evaluation

Manual inspection was conducted to complement voxel-wise segmentation metrics with lesion-level detection measures. The following results represent an exploratory four-case subset.

| Model | Precision | Sensitivity | F1 Score |
|---|---:|---:|---:|
| Original | 0.438 | 0.778 | 0.560 |
| C1 + C2 | 0.615 | 0.889 | 0.727 |
| **C3 + C2** | **0.667** | **0.889** | **0.762** |

These results suggest promising improvements in lesion detection but require further verification and evaluation on a larger cohort.

## Implementation

The notebooks are developed in Python using PyTorch and designed for execution in Google Colab with GPU acceleration.

Each notebook includes MRI preprocessing, model architecture, training and validation, checkpoint loading, held-out evaluation and qualitative visualization.

Reproducing the experiments requires access to an authorized longitudinal MRI dataset and the corresponding dataset configuration.

## Future Work

Future development will focus on reducing false-positive predictions, improving small-lesion detection, refining temporal feature matching and introducing automated three-dimensional lesion-wise evaluation. Further validation on larger independent datasets will also be necessary to assess generalizability.

## Data Privacy

The underlying MRI dataset, patient identifiers, segmentation masks, private dataset manifests and trained checkpoints are not distributed through this repository.

This project is intended for academic research and development, not clinical use.

## Reference

Hitziger et al. *Triplanar U-Net with lesion-wise voting for the segmentation of new lesions on longitudinal MRI studies.
