# Investigating Audio–Text Fusion for Multi-Label Music Context Understanding

Undergraduate Course Project | CSE425 | BRAC University

## Overview

This project explores how text and audio can be used separately and together 
to understand musical attributes. It compares BERT-based text representations, 
spectrogram-based CNNs, and graph-based audio representations, and investigates 
two fusion methods: concatenation and cross-attention.

The main goal is to understand how different representations and fusion 
methods affect prediction performance and generalization.

## Research Questions

- How well can textual descriptions capture different musical attributes?
- How effective are graph-based audio representations compared to spectrograms?
- Does combining text and audio improve prediction performance?
- What factors may limit the effectiveness of multimodal fusion?

## Datasets

| Dataset | Application |
|---|---|
| MusicCaps | Music attribute prediction using text and audio |
| GTZAN | Music genre classification using CNN and GNN |

## Experimental Methodology

### Experiment 1: Text-Based Attribute Prediction

- Processed music captions and their associated attribute labels.
- Fine-tuned BERT for multi-label classification.
- Evaluated overall and individual label prediction performance.

### Experiment 2: Audio Representation Learning

- Extracted mel-spectrogram and chroma-based audio features.
- Constructed graphs to represent relationships between audio segments.
- Compared CNN and GraphSAGE for music genre classification.

### Experiment 3: Multimodal Fusion

Compared four model variants:

- BERT-only (text)
- GraphSAGE-only (audio)
- Concatenation of text and audio features
- Cross-attention-based fusion

Evaluated the models using Macro-F1, Micro-F1 and macro-averaged 
average precision (Macro AP).

## Results and Observations

### Experiment 1: Text-Based Attribute Prediction

- Mean per-label F1 score: 0.232
- Median per-label F1 score: 0.000

![Per-label F1 scores](results/figures/Task1/task1_f1_score.png)

The model performed well on some musical attributes but struggled 
to identify many others. This may be related to label imbalance, 
ambiguity in descriptions, or limitations in the learned representations.

### Experiment 2: CNN vs GNN

| Model | Accuracy | F1 Score |
|---|---:|---:|
| CNN | 0.607 | 0.582 |
| GraphSAGE | 0.527 | 0.525 |

![CNN vs GNN](results/figures/Task2/task2_model_eval.png)

The CNN outperformed the GNN in both accuracy and F1 score. 
The chosen graph representation may have lost important acoustic 
information needed for genre classification.

### Experiment 3: Multimodal Fusion and Ablation Study

| Architecture | Macro-F1 | Micro-F1 | Macro AP |
|---|---:|---:|---:|
| BERT-only | 0.225 | 0.248 | 0.299 |
| GNN-only | 0.082 | 0.100 | 0.050 |
| Concatenation | 0.087 | 0.091 | 0.131 |
| Cross-attention | 0.081 | 0.085 | 0.162 |

![Fusion ablation study](results/figures/Task3/task3_ablation.png)

BERT alone performed better than both multimodal models, showing 
that combining additional information does not always improve 
prediction performance.

Cross-attention achieved higher average precision than concatenation 
but lower F1 scores. Further experiments are needed to understand 
why the fusion methods underperformed.

### Model Generalization

![Training and validation curves](results/figures/Task3/task3_train-val.png)

The gap between training and validation losses suggests overfitting 
in the BERT-based and multimodal models. The GNN-only model showed 
relatively limited improvement during training.

## Key Findings

- Adding more modalities does not necessarily improve model performance.
- More complex fusion methods do not always produce better results.
- The choice of features and representations may affect the usefulness 
  of information from each modality.
- Prediction performance varies considerably across musical attributes.

## Limitations

- Limited audio availability restricted the size of the multimodal dataset.
- Chroma features mainly capture harmonic information and may miss other 
  acoustic characteristics.
- Long audio segments limit the structural detail captured by the graphs.
- The cross-attention mechanism may not effectively preserve information 
  from both modalities.
- Label imbalance and overfitting may affect generalization.
- Results are not accompanied by performance estimates across multiple 
  independent runs.

## Future Research Directions

- Explore different audio features and graph construction methods.
- Investigate alternative methods for combining text and audio.
- Examine how models behave when information from either modality is 
  noisy, incomplete or unavailable.
- Investigate why models struggle to predict certain attributes.
- Explore how multimodal models handle conflicting information 
  from different sources.

## Repository Structure

    ├── data/
    │   └── processed/graphs/   # Sample audio graphs
    ├── notebooks/             # Experimental notebooks and demo
    ├── src/                   # Models and supporting code
    ├── results/figures/        # Experimental results and figures
    ├── report/report.pdf      # Original project report
    ├── requirements.txt       # Dependencies
    └── README.md

## Experimental Notebooks

| Notebook | Purpose |
|---|---|
| [Task 1](notebooks/Task1.ipynb) | Text-based attribute prediction |
| [Task 2](notebooks/Task2.ipynb) | Audio representation learning |
| [Task 3](notebooks/Task3.ipynb) | Multimodal fusion and ablation study |
| [Demo](notebooks/demo.ipynb) | Model pipeline demonstration |

## Reproducibility

The experiments were conducted using Google Colab with data files 
uploaded from a local device.

### Dependencies

- Python
- PyTorch and PyTorch Geometric
- Hugging Face Transformers
- Librosa
- Scikit-learn
- NumPy and Pandas
- Matplotlib and Seaborn

Install the listed dependencies using:

    pip install -r requirements.txt

### Data Availability

The complete raw audio dataset is not included in this repository.
Twenty preprocessed audio graphs are provided for demonstration.

To reproduce the full experiments, obtain the original datasets, 
configure the data paths, and run the corresponding preprocessing 
and training notebooks.

## Academic Report

[Original Project Report (PDF)](report/report.pdf)
