# German Traffic Sign Recognition Benchmark (GTSRB)

**Author:** Priyanshu  
**Student Email:** [24f2008980@ds.study.iitm.ac.in](mailto:24f2008980@ds.study.iitm.ac.in)  

---

## 📌 Project Overview

This repository contains a comprehensive machine learning and deep learning benchmark for **German Traffic Sign Recognition**. The project explores traditional computer vision feature extraction methods paired with Support Vector Machines (SVM) alongside custom PyTorch Convolutional Neural Networks (CNNs). Additionally, it evaluates the impact of region-focused center-cropping preprocessing (SAM-inspired object isolation) on traffic sign classification accuracy across 43 distinct classes.

---

## 🚀 Key Features & Methodologies

1. **Data Preprocessing & Normalization**
   - Standardization of input images into uniform spatial dimensions ($32 \times 32$).
   - Conversion to raw pixel vector arrays for baseline modeling.

2. **Feature Extraction Techniques**
   - **Histogram of Oriented Gradients (HOG):** Extracting gradient magnitude and orientation distributions to capture geometric contours and edge distributions.

3. **Classification Algorithms & Models**
   - **Baseline Support Vector Machine (SVM):** Evaluated on raw pixel values vs. extracted HOG features.
   - **Custom PyTorch CNN Architecture:** Multi-layer convolutional neural network with ReLU activations, Max-Pooling, and dense classification heads.

4. **Region-Focused Preprocessing (SAM-like Object Cropping)**
   - Center-cropping ($80\%$ spatial crop) to reduce background noise and focus feature representations on traffic sign glyphs.
   - Dynamic PyTorch `Dataset` integration for comparative evaluation.

5. **Visual Evaluation & Qualitative Analysis**
   - Qualitative prediction visualization displaying top predicted class name, ground-truth label, confidence scores, and color-coded accuracy indicators (Green for correct, Red for misclassified).

---

## 📊 Model Architecture & Performance Comparison

| Model Architecture | Feature Representation | Preprocessing Technique | Target Evaluation |
| :--- | :--- | :--- | :--- |
| **SVM (Baseline)** | Raw Pixels ($32 \times 32 \times 3$) | Standard Resizing | Baseline Evaluation |
| **SVM + HOG** | Handcrafted HOG Vectors | Gradient Orientation & Magnitude | Feature Extraction Benchmark |
| **PyTorch CNN** | Deep Learned Representations | Standard Resizing | End-to-End Deep Learning |
| **PyTorch CNN + Crop** | Deep Learned Representations | Center-Cropping (Region-Focused) | Background Noise Reduction Study |

---

## 📁 Repository Structure

```text
├── German_Traffic_Sign_Recognition_Benchmark.ipynb  # Primary Jupyter Notebook containing pipeline code & experiments
└── README.md                                         # Project documentation & author information
```

---

## 🛠️ Installation & Setup

### Prerequisites

Ensure you have Python 3.8+ installed along with the required libraries:

```bash
pip install torch torchvision opencv-python scikit-learn matplotlib numpy
```

### Running the Notebook

Launch Jupyter Lab or Jupyter Notebook:

```bash
jupyter notebook German_Traffic_Sign_Recognition_Benchmark.ipynb
```

Execute the cells sequentially to run data loading, feature extraction, model training, evaluation, and result visualization.

---

## 📧 Contact

For any queries regarding this repository:
- **Author:** Priyanshu
- **Email:** `24f2008980@ds.study.iitm.ac.in`
