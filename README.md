# Alzheimer's Disease Stages Detection

[![CI](https://github.com/TheGalaxyHunter/Alzheimers-Disease-Stages-Detection/actions/workflows/ci.yml/badge.svg)](https://github.com/TheGalaxyHunter/Alzheimers-Disease-Stages-Detection/actions/workflows/ci.yml)

> CNN-SVM hybrid model for classifying Alzheimer's disease stages from brain MRI scans.

An early and accurate diagnosis of Alzheimer's disease (AD) and its stages is crucial for patient treatment and care, allowing patients to take precautionary actions before irreversible brain damage develops. This project uses structural brain Magnetic Resonance Imaging (MRI) with a deep learning pipeline to detect and classify AD stages.

## Overview

This project implements a two-stage deep learning architecture:

1. **Base Model (CNN-SVM):** A hybrid CNN-SVM model trained on binary classification (AD positive vs. negative) using the `Dataset_AD` dataset.
2. **Final Model (Stacked CNN-SVM):** A second CNN-SVM model trained in parallel with the frozen base model, then concatenated and passed through a softmax output layer. This overcomes the classification bottleneck and enables multi-class stage detection on the `Dataset_AD_stages` dataset.

## Architecture

### Base Model (Binary Classification)

The base CNN-SVM model detects whether a patient has Alzheimer's disease.

![Base Model Architecture](README/media/image19.png)

<details>
<summary>Model summary</summary>

![Base Model Summary](README/media/image1.png)
</details>

### Final Model (Stage Classification)

The final model stacks a new CNN-SVM branch alongside the frozen base model for 4-class stage classification.

![Final Model Architecture](README/media/image6.png)

![Final Model Architecture Detail](README/media/image15.png)

The `feature1 Sequential` layer shares the same architecture as the base model (without the softmax output layer).

<details>
<summary>Model summary</summary>

![Final Model Summary](README/media/image13.png)
</details>

## Dataset

Two MRI image datasets are used in this project:

### Dataset_AD (Binary Classification)

| Class    | Images |
|----------|--------|
| Positive | 5,932  |
| Negative | 5,760  |

![Binary Dataset Distribution](README/media/image21.png)

### Dataset_AD_stages (4-Class Classification)

**Train set:**

| Stage               | Images |
|---------------------|--------|
| Very Mild Demented  | 4,032  |
| Mild Demented       | 1,613  |
| Moderate Demented   | 116    |
| Non Demented        | 5,760  |

**Test set:**

| Stage               | Images |
|---------------------|--------|
| Very Mild Demented  | 448    |
| Mild Demented       | 179    |
| Moderate Demented   | 12     |
| Non Demented        | 640    |

![Stages Dataset Distribution](README/media/image20.png)

## Results

### Base Model

**Training curves:**

![Base Model Accuracy](README/media/image9.png)
![Base Model Loss](README/media/image4.png)

**Confusion matrix:**

![Base Model Confusion Matrix](README/media/image11.png)

> 0: Negative, 1: Positive

**Classification report:**

![Base Model Classification Report](README/media/image12.png)

### Final Model

**Training curves:**

![Final Model Accuracy](README/media/image5.png)
![Final Model Loss](README/media/image18.png)

**Confusion matrix:**

![Final Model Confusion Matrix](README/media/image14.png)

> 0: Mild Demented, 1: Moderate Demented, 2: Non Demented, 3: Very Mild Demented

**Classification report:**

![Final Model Classification Report](README/media/image2.png)

## Quick Start

```bash
# Install uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Clone and set up
git clone https://github.com/TheGalaxyHunter/Alzheimers-Disease-Stages-Detection.git
cd Alzheimers-Disease-Stages-Detection
uv sync

# Launch Jupyter
uv run jupyter notebook
```

Open the notebooks in `model/` to explore the training pipeline:

- `CNN-SVM_base-model.ipynb`: Binary AD detection (base model)
- `CNN-SVM_main-model.ipynb`: 4-class stage classification (final model)

## Project Structure

```
.
├── model/
│   ├── CNN-SVM_base-model.ipynb    # Base model notebook (binary classification)
│   ├── CNN-SVM_main-model.ipynb    # Final model notebook (stage classification)
│   ├── base_model_arch.png         # Base model architecture visualization
│   ├── final_model_arch.png        # Final model architecture visualization
│   └── *.png                       # Training curves, sample images
├── dataset/                        # Binary classification dataset (pos/neg)
├── dataset_stages/                 # 4-class stage classification dataset
│   ├── train/
│   └── test/
├── saved_model/
│   ├── base_model.h5               # Trained base model weights
│   └── final_model.h5              # Trained final model weights
├── README/media/                   # Documentation images
├── net2vis-1/                      # Network visualization exports
├── pyproject.toml                  # Project metadata and dependencies
└── uv.lock                         # Locked dependency versions
```

## Tech Stack

- **Deep Learning:** TensorFlow, Keras
- **Machine Learning:** scikit-learn (SVM classifier)
- **Visualization:** Matplotlib, Seaborn, visualkeras
- **Image Processing:** Pillow
- **Environment:** Jupyter, uv

## License

[MIT](LICENSE)
