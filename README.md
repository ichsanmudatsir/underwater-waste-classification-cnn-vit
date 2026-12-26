# Underwater Waste Classification Using Hybrid CNN–Vision Transformer

## Overview

This repository presents an underwater waste classification approach using a hybrid Convolutional Neural Network (CNN) and Vision Transformer (ViT) architecture. The model is designed to capture both local visual features and global contextual representations, enabling robust classification under challenging underwater conditions.

The implementation focuses on experimental evaluation and visual analysis of classification performance in real-world marine environments.

---

## Methodology

The proposed approach combines a CNN-based feature extractor with a Vision Transformer encoder to leverage the complementary strengths of both architectures. The CNN module captures fine-grained local patterns, while the transformer module models long-range dependencies through self-attention mechanisms.

Key characteristics:
- Architecture: Hybrid CNN–Vision Transformer
- CNN backbone: ResNet-18 (pretrained)
- Transformer: ViT-Base, patch size 16, 224 × 224 input (pretrained)
- Task: Two-class underwater waste classification (Plastic, NonPlastic)
- Framework: PyTorch

---

## Dataset

This project uses a **private underwater waste image dataset** collected by the author.

The dataset contains **348 images** acquired in marine environments around **Makassar, Indonesia**, representing various types of underwater waste under real-world conditions.

Due to privacy and data ownership considerations, the dataset is not publicly released.

---

## Implementation Notes

- The implementation is provided as a single Jupyter Notebook focusing on the main experimental workflow.
- The notebook includes data preprocessing, model construction, training, evaluation, and visualization.
- This repository is intended for research demonstration and experimental analysis rather than production deployment.

Main notebook:
[`notebooks/kode.ipynb`](notebooks/kode.ipynb)

![Example of an annotated underwater image](results/result.png)

**Note on the last test cell.** The 50.00% printed there is not a measure of the model. That cell used folder names as class labels, and the two folders contained the same images, so any model would score 50%. The model is being tested again on images that were not used in training.

---

## How to Run

1. Install the dependencies: `pip install -r requirements.txt`
2. Prepare images with Pascal VOC annotations in `train` and `valid` folders, and update the dataset paths in the notebook.
3. Run the notebook. A GPU is recommended.

---

## Associated Paper

Imran Djafar, Indrabayu, and Syafruddin Syarif, "Development of A Deep Learning Hybrid Model for Classification of Plastic Waste Objects in the Coastal Environment," *ICADEIS 2025*. https://doi.org/10.1109/ICADEIS65852.2025.10933237

My role in this project was research assistant (code). I am not an author of the paper.

---

## Contact

**A. Ichsan Mudatsir Lukman**: [LinkedIn](https://www.linkedin.com/in/ichsan-mudatsir-0a2302284) · [ORCID](https://orcid.org/0009-0002-9658-6634) · [GitHub](https://github.com/ichsanmudatsir)
