# Robust Plant Disease Classification under Illumination Changes

**LCEN360 Neural Network (Deep Learning) - Fall 2026 - Project Paper (Checkpoint 2)**

**Authors:**  
Ahmed Mahmoud Bahgat Mohamed Abdelmoula  
Mahamadou Massaman Traore   

**Department of Computer Engineering, Istanbul Arel University**

**Project track:** B - Model Understanding and Improvement  

**Report stage:** Checkpoint 2 | Version 2.1 | Updated: 30 November 2026

---

## Overview

This repository contains the checkpoints, data manifests and supporting files for a controlled ablation study on tomato leaf disease classification under brightness changes.

We compare two ImageNet-pretrained MobileNetV3-Small models trained on the same frozen PlantVillage tomato split (10 classes):

- **E1** (baseline): random horizontal/vertical flips only  
- **E2** (candidate): same flips + random brightness augmentation in [0.65, 1.35]

On the clean test set both models reach ~99.3% macro-F1. Under synthetic brightness multipliers 0.50 and 1.50, E2 improves average macro-F1 by **+0.1965** relative to E1 while showing no loss on clean images.

---

## Repository Contents

| File / folder | Description |
|---------------|-------------|
| `E1_mobilenet_best.pth` | Best checkpoint of the baseline model (no brightness aug.) |
| `E2_mobilenet_best.pth` | Best checkpoint of the candidate model (with brightness aug.) |
| `manifest_train_v2.csv` | Frozen training split (11 607 images) |
| `manifest_val_v2.csv` | Frozen validation split (2 901 images) |
| `manifest_test_v2.csv` | Frozen held-out test split (3 639 images) |
| `E1_vs_E2_comparison.csv` | Summary comparison table (produced by the notebook) |

The PlantVillage image archive is **not** redistributed. The Colab notebook downloads it directly from the upstream Hugging Face source.

---

## Colab Notebook

Full experiment notebook (viewable / runnable):

https://colab.research.google.com/drive/17gozG05y9cApRUePOOZm_9OSyZVcn6oJ?usp=sharing

The notebook:
1. Downloads and audits the data (SHA-256 exact-duplicate removal)
2. Builds the frozen stratified + grouped splits (seed 2026)
3. Trains E1 and E2 under identical settings (AdamW, cosine schedule, 5 epochs, batch 64)
4. Evaluates clean test performance and brightness stress test (factors 0.50 / 0.75 / 1.00 / 1.25 / 1.50)
5. Produces learning curves, confusion matrices, error analysis and a simple inference demo

---

## Key Results (single seed 2026)

| Metric | E1 (no brightness) | E2 (brightness 0.65–1.35) | Δ |
|--------|--------------------|---------------------------|---|
| Clean test macro-F1 | 0.9928 | 0.9932 | +0.0004 |
| Avg. macro-F1 at factors 0.50 & 1.50 | 0.7819 | 0.9784 | **+0.1965** |

Success criterion from Checkpoint 1 (+0.03 extreme-brightness macro-F1 with ≤ 0.02 clean loss) is met in this run.

---

## Limitations (honest)

- Single training seed (second paired seed planned for the final report). Results vary between runs: an earlier run on a split that differed by a few images gave +0.1462, so the size of the gain is not a precise number
- The split of this run differs from Checkpoint 1 by one image in total (11 607 / 2 901 / 3 639 instead of 11 606 / 2 903 / 3 639)
- Brightness changes are synthetic multiplicative factors, not real field lighting
- Possible same-leaf leakage not detectable by SHA-256 (near-duplicate / perceptual-hash check pending)
- Gamma stress tests and per-class robustness under brightness not yet evaluated

---

## Citation / Upstream Data

PlantVillage colour images (tomato subset) via Hugging Face:  
https://huggingface.co/datasets/mohanty/PlantVillage

Please respect the upstream license terms before any redistribution of the images.

---

## Team Contributions (Checkpoint 2)

- **Ahmed Mahmoud Bahgat Mohamed Abdelmoula** — Data pipeline, SHA-256 audit, training & evaluation of E1/E2, brightness stress tests, error analysis, inference demo, numerical verification.
- **Mahamadou Massaman Traore** — GitHub repository, report structure and text, pipeline / architecture / learning-curve figures, training-time verification.

ChatGPT was used as an assistance tool to understand and debug selected code sections; every suggestion was independently reviewed and adapted by the team members listed above.

---

## License / Reuse

Code and experiment artefacts in this repository may be used for academic purposes with attribution. Image data remain under the original PlantVillage / Hugging Face terms.
