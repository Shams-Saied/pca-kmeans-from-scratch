# PCA and K-Means Clustering From Scratch

Implementation of **Principal Component Analysis (PCA)** and **K-Means Clustering** from scratch using NumPy, with experiments on the Breast Cancer Wisconsin Diagnostic Dataset.

## Overview

This project explores unsupervised learning techniques through the implementation of:

- K-Means Clustering from scratch
- Principal Component Analysis (PCA) from scratch
- Elbow Method for selecting the number of clusters
- Dimensionality Reduction and its impact on clustering performance
- Visualization and analysis of clustering results

The objective is to identify inherent structures within the dataset without using class labels during training.

---

## Dataset

### Breast Cancer Wisconsin (Diagnostic)

The dataset contains features extracted from digitized images of fine needle aspirates (FNA) of breast masses.

**Target Classes (used only for evaluation):**

- Malignant (M)
- Benign (B)

### Dataset Statistics

- Samples: 569
- Features: 30 numerical features
- Binary diagnosis labels

Dataset source:

https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data

---

# Project Structure

```text
.
├── kmeans.py
├── pca.py
├── data/
│   └── data.csv
├── figures/
│   ├── elbow_original.png
│   ├── elbow_pca.png
│   └── clustering_visualization.png
├── README.md
└── requirements.txt
```

---

# Part 1 — K-Means Clustering

## Data Preprocessing

- Removed ID column
- Removed empty columns
- Saved diagnosis labels separately
- Standardized all features using Z-score normalization

[
X_{scaled} = \frac{X - \mu}{\sigma}
]

---

## K-Means Implementation

Implemented entirely using NumPy.

### Features

- Random centroid initialization
- Euclidean distance calculation
- Cluster assignment
- Centroid updates
- Convergence checking
- SSE computation

### Algorithm Workflow

1. Initialize centroids randomly.
2. Assign each sample to the nearest centroid.
3. Update centroids using cluster means.
4. Repeat until convergence.
5. Calculate Sum of Squared Errors (SSE).

---

## Elbow Method

To determine the optimal number of clusters, K-Means was executed for:

```text
k = 2 → 20
```

The elbow curve was generated using SSE values.

### Estimated Best k

```text
k = 20
```

(Estimated automatically using second-derivative analysis.)

---

## K-Means Objective Function

[
SSE = \sum_{i=1}^{n}
||x_i - c_{label(i)}||^2
]

where:

- (x_i) is a data point
- (c\_{label(i)}) is the assigned centroid

---

# Part 2 — Principal Component Analysis

## PCA Implementation

Implemented from scratch using NumPy.

### Steps

1. Standardize features
2. Compute covariance matrix
3. Calculate eigenvalues and eigenvectors
4. Sort components by explained variance
5. Select top principal components
6. Project data onto reduced-dimensional space

### Covariance Matrix

[
C = \frac{1}{n-1}X^TX
]

### Eigenvalue Decomposition

[
Cv = \lambda v
]

where:

- (v) = eigenvector
- (\lambda) = eigenvalue

---

# PCA Experiments

The following numbers of principal components were tested:

```text
5
10
15
20
25
30
```

For each PCA representation:

1. Transform dataset
2. Apply K-Means
3. Compute SSE
4. Generate Elbow Curve
5. Determine best k

---

## Results

| Principal Components | Estimated Best k |
| -------------------- | ---------------- |
| 5                    | 15               |
| 10                   | 14               |
| 15                   | 13               |
| 20                   | 15               |
| 25                   | 16               |
| 30                   | 11               |

---

# Comparison: Original Features vs PCA

## Observations

### Original Feature Space

- Higher dimensionality
- Larger computational cost
- More complex cluster structure

### PCA Feature Space

- Reduced dimensionality
- Faster clustering
- Lower memory requirements
- Better visualization capabilities

### Impact on Clustering

Applying PCA preserved most of the important variance while reducing feature redundancy.

The optimal number of clusters varied depending on the number of retained principal components, demonstrating that dimensionality reduction influences cluster structure and separability.

---

# Visualization

The project includes:

### Elbow Curves

- Original feature space
- PCA-transformed feature spaces

### PCA Projection

Visualization of samples in reduced-dimensional space:

- PCA Component 1
- PCA Component 2

Compared against the original diagnosis labels for qualitative evaluation.

---

# Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib

Optional validation:

- Scikit-learn

---

# Installation

```bash
git clone https://github.com/your-username/pca-kmeans-from-scratch.git

cd pca-kmeans-from-scratch

pip install -r requirements.txt
```

---

# Running the Project

### K-Means Experiment

```bash
python kmeans.py
```

### PCA + K-Means Experiment

```bash
python pca.py
```

---

# Key Learning Outcomes

This project provides practical experience with:

- Unsupervised Learning
- Clustering Analysis
- Dimensionality Reduction
- Eigenvalue Decomposition
- Covariance Analysis
- Feature Compression
- Elbow Method
- NumPy-Based Machine Learning Implementations

---

# Course Information

**Alexandria University**
Faculty of Engineering

**Introduction to Machine Learning**

Assignment 4 — PCA and K-Means Clustering

Instructor: Dr. Marwan Torki

Teaching Assistant: Eng. Youssef El-Ebiary

---

# License

This repository is intended for educational and academic purposes.
