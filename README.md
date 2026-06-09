# MRI-brain-tumor-analysis

# Brain Tumor Analysis of MRI Images using Hybrid SiLU + GELU CNN

A deep learning-based brain tumor classification system that utilizes a custom Convolutional Neural Network (CNN) architecture with a **Hybrid SiLU + GELU Activation Function** for multiclass MRI image classification.

The model is designed to classify MRI scans into:

* Glioma
* Meningioma
* Pituitary Tumor
* No Tumor

The project combines advanced MRI preprocessing techniques with a custom activation strategy to improve feature extraction, gradient flow, and classification performance.

---

## Research Overview

Brain tumors remain one of the leading causes of neurological mortality worldwide. Early and accurate detection is critical for improving patient outcomes.

This project proposes a CNN architecture that replaces conventional ReLU activations with a hybrid combination of:

* SiLU (Swish)
* GELU (Gaussian Error Linear Unit)

The hybrid activation enables:

* Smoother gradient propagation
* Better nonlinear feature extraction
* Improved representational learning
* Enhanced classification performance

The model was trained and evaluated on approximately **7,000 MRI images** obtained from the Brain Tumor MRI Dataset by Masoud Nickparvar.

---

## Features

### MRI Preprocessing Pipeline

* Noise Reduction
* Contrast Enhancement (CLAHE)
* Intensity Normalization
* Image Resizing
* Data Augmentation

### Deep Learning Pipeline

* CNN-Based Feature Extraction
* Hybrid SiLU + GELU Activation
* Batch Normalization
* Max Pooling
* Global Average Pooling
* Dropout Regularization
* Softmax Classification

### Multiclass Classification

* No Tumor
* Glioma
* Meningioma
* Pituitary Tumor

### Performance Evaluation

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Loss Curves
* Benchmark Comparisons

---

## Dataset

### Brain Tumor MRI Dataset

Source:

https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

Dataset Statistics:

| Class      | Images |
| ---------- | ------ |
| No Tumor   | 2205   |
| Glioma     | 1626   |
| Meningioma | 1708   |
| Pituitary  | 1483   |

Total Images: **7022**

Dataset Split:

| Dataset    | Percentage |
| ---------- | ---------- |
| Training   | 70%        |
| Validation | 15%        |
| Testing    | 15%        |

---

## Proposed Architecture

```text
Input MRI Image
        │
        ▼
Preprocessing Pipeline
        │
        ▼
Conv Block 1 (32 Filters)
SiLU + GELU
        │
        ▼
Conv Block 2 (64 Filters)
SiLU + GELU
        │
        ▼
Conv Block 3 (128 Filters)
SiLU + GELU
        │
        ▼
Conv Block 4 (256 Filters)
SiLU + GELU
        │
        ▼
Global Average Pooling
        │
        ▼
Dense Layer (128 Units)
        │
        ▼
Dropout
        │
        ▼
Softmax Output
```

---

## Hybrid SiLU + GELU Activation

The proposed activation combines:

```text
Hybrid(x) = 0.5 × SiLU(x) + 0.5 × GELU(x)
```

Advantages:

* Better gradient flow
* Reduced dead neuron problem
* Smoother optimization
* Improved feature representation
* Enhanced MRI pattern recognition

---

## Results

### Classification Performance

| Class      | Precision | Recall | F1 Score |
| ---------- | --------- | ------ | -------- |
| No Tumor   | 0.9689    | 1.0000 | 0.9842   |
| Glioma     | 0.9384    | 0.9133 | 0.9257   |
| Meningioma | 0.9225    | 0.8562 | 0.8881   |
| Pituitary  | 0.9464    | 1.0000 | 0.9724   |

### Improvements

Compared to the baseline ReLU-based CNN:

* Accuracy improved by 1.86%
* Macro F1 improved by 2.86%

---

## System Workflow

```text
Dataset Collection
        │
        ▼
MRI Preprocessing
        │
        ▼
Data Augmentation
        │
        ▼
CNN Feature Extraction
        │
        ▼
Hybrid SiLU + GELU Activation
        │
        ▼
Classification
        │
        ▼
Performance Evaluation
```

---

## Technology Stack

### Machine Learning

* TensorFlow
* Keras
* NumPy
* Pandas
* OpenCV
* Scikit-Learn

### Deep Learning

* CNN
* SiLU Activation
* GELU Activation

### Visualization

* Matplotlib
* Seaborn

### Dataset

* Kaggle Brain Tumor MRI Dataset

---

## Project Structure

```text
Brain-Tumor-Analysis
│
├── dataset/
│
├── preprocessing/
│
├── models/
│
├── training/
│
├── evaluation/
│
├── results/
│
├── notebooks/
│
├── requirements.txt
│
└── README.md
```

---

## Future Improvements

* 3D CNN Architecture
* Grad-CAM Explainability
* Attention-Based Networks
* Multimodal MRI Fusion
* Uncertainty-Aware Predictions
* Clinical Decision Support Integration

---

## Acknowledgement

This work is based on the research paper:

**Brain Tumour Analysis of MRI Images with a CNN Architecture using Hybrid SiLU + GELU Activation Function**.

### Main Contributor

* Sarvagnya Akamanchi — https://github.com/sarvagnya-12

### Authors

* Shobana T. S.
* Rashmi K. B.
* Sarvagnya Akamanchi
* Shobhit Pandey
* Prateeksha Bhat
* Shlok Naik Charan

---


