# Rock Paper Scissors Image Classification

A Deep Learning course project comparing three different approaches for hand gesture classification using Convolutional Neural Networks and Transfer Learning.

## Project Overview

The objective of this project is to classify images into three categories: Rock, Paper, and Scissors, and investigate the generalization performance of different deep learning approaches.

## Dataset

The Rock Paper Scissors dataset contains 2,892 RGB images.

| Dataset Split | Images |
|---|---:|
| Training | 2,016 |
| Validation | 504 |
| Test | 372 |
| Total | 2,892 |

Images are resized to 128 × 128 pixels before training. The dataset is downloaded automatically within the notebook.

## Implemented Models

### 1. Baseline CNN
- Three convolutional layers
- Max Pooling
- Global Average Pooling
- Dropout
- Softmax classification

### 2. CNN with Data Augmentation
- Random Horizontal Flip
- Random Rotation
- Random Zoom
- Random Contrast

### 3. MobileNetV2
- ImageNet pretrained weights
- Transfer Learning
- Feature Extraction
- Fine-tuning

## Experimental Results

| Model | Accuracy | Precision | Recall | F1-score | Test Loss |
|---|---:|---:|---:|---:|---:|
| Baseline CNN | 73.92% | 0.8110 | 0.7392 | 0.7015 | 1.2208 |
| CNN + Augmentation | 69.35% | 0.8403 | 0.6935 | 0.6957 | 0.9689 |
| MobileNetV2 + Fine-tuning | **99.19%** | **0.9921** | **0.9919** | **0.9919** | **0.0200** |

MobileNetV2 achieved the highest performance, correctly classifying 369 out of 372 test images.

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- JupyterLab

## Repository Structure

```text
DLA-project/
├── notebooks/
├── results/
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/suudenas cetin/DLA-project.git
cd DLA-project
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

Open the notebook in the `notebooks` directory.

Alternatively, the notebook can be opened directly in Google Colab. GPU acceleration is recommended for model training.

Saved notebook outputs can be examined without retraining the models. Retraining may produce slightly different results.

## Limitations

- Limited dataset diversity
- No independent real-world evaluation
- Experiments were not repeated across multiple random seeds
- The test dataset was examined during earlier development
