# Underwater Waste Classification Using Hybrid CNN–Vision Transformer

## Overview

This repository presents an underwater waste classification approach using a hybrid Convolutional Neural Network (CNN) and Vision Transformer (ViT) architecture. The model is designed to capture both local visual features and global contextual representations, enabling robust classification under challenging underwater conditions.

The implementation focuses on experimental evaluation and visual analysis of classification performance in real-world marine environments.

---

## Methodology

The proposed approach combines a CNN-based feature extractor with a Vision Transformer encoder to leverage the complementary strengths of both architectures. The CNN module captures fine-grained local patterns, while the transformer module models long-range dependencies through self-attention mechanisms.

Key characteristics:
- Architecture: Hybrid CNN–Vision Transformer
- CNN backbone: Lightweight convolutional network
- Transformer: Vision Transformer (ViT) encoder
- Task: Multi-class underwater waste classification
- Framework: PyTorch

---

## Dataset

This project uses a **private underwater waste image dataset** collected by the author.

The dataset contains **348 images** acquired in marine environments around **Makassar, Indonesia**, representing various types of underwater waste under real-world conditions.

Due to privacy and data ownership considerations, the dataset is not publicly released. Please refer to the `data/README.md` file for additional dataset information.

---

## Implementation Notes

- The implementation is provided as a single Jupyter Notebook focusing on the main experimental workflow.
- The notebook includes data preprocessing, model construction, training, evaluation, and visualization.
- This repository is intended for research demonstration and experimental analysis rather than production deployment.

Main notebook:
