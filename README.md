# Building-Footprint-Extraction
# Building Footprint Extraction using Deep Learning

A deep learning project for automatic building footprint extraction from satellite imagery using a custom Residual U-Net style segmentation model built with TensorFlow/Keras.

This project processes satellite images, generates segmentation masks, trains a semantic segmentation model, and predicts building footprints from unseen aerial imagery.

---

# 📌 Project Overview

Building footprint extraction is an important Computer Vision + Remote Sensing task used in:

* Smart City Planning
* Property Tax Estimation
* Urban Development Analysis
* Disaster Management
* GIS Mapping
* Land Use Monitoring
* Infrastructure Planning

The model learns to identify building regions from satellite images and generates binary masks representing building footprints.

---

# 🚀 Features

* Satellite image preprocessing
* Building mask generation from annotations
* Deep learning based semantic segmentation
* Residual U-Net architecture
* Building footprint prediction
* Heatmap visualization
* Connected component analysis
* IoU and F1 score evaluation
* Noise removal using morphology operations
* Prediction on unseen satellite images

---

# 🧠 Tech Stack

## Languages & Libraries

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn

## Deep Learning Concepts

* Semantic Segmentation
* Residual Networks
* Encoder-Decoder Architecture
* Dice Loss
* Binary Cross Entropy
* Image Processing

---

# 📂 Project Structure

```bash
building_tax_project/
│
├── images/
│   ├── train/
│   ├── val/
│   └── test/
│
├── masks/
│   ├── train/
│   ├── val/
│   └── test/
│
├── best_resnet34.h5
├── Building_footprint_extraction.ipynb
└── README.md
```

---

# 🔄 Workflow

## 1️⃣ Dataset Preparation

* Satellite images are resized to `256x256`
* Dataset is divided into:

  * Training Set
  * Validation Set
  * Testing Set

---

## 2️⃣ Annotation to Mask Conversion

LabelMe polygon annotations are converted into binary masks using OpenCV.

Each building polygon is filled to create segmentation masks.

---

## 3️⃣ Model Architecture

The project uses a custom Residual U-Net inspired architecture:

### Encoder

* Residual Blocks
* Feature Extraction
* Downsampling

### Decoder

* Upsampling Layers
* Skip Connections
* Feature Reconstruction

### Output

* Binary segmentation mask
* Sigmoid activation

---

# 🏗️ Model Training

## Loss Function

Combination of:

* Binary Cross Entropy Loss
* Dice Loss

This improves segmentation quality for small building regions.

## Optimizer

* Adam Optimizer

## Callbacks

* EarlyStopping
* ReduceLROnPlateau
* ModelCheckpoint

---

# 📊 Evaluation Metrics

The model is evaluated using:

* Accuracy
* IoU (Jaccard Score)
* F1 Score
* Confusion Matrix

---

# 🔍 Prediction Pipeline

The trained model:

1. Reads satellite image
2. Resizes image
3. Generates segmentation mask
4. Applies thresholding
5. Cleans noise using morphology operations
6. Detects individual building components
7. Produces final building footprint output

---

# 🖼️ Output Visualizations

The notebook generates:

* Original Satellite Image
* Ground Truth Mask
* Predicted Mask
* Prediction Heatmap
* Building Component Visualization

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/ananya09092004/building-footprint-extraction.git
cd building-footprint-extraction
```

## Install Dependencies

```bash
pip install tensorflow opencv-python numpy matplotlib scikit-learn
```

---

# ▶️ Run Project

Open the notebook:

```bash
jupyter notebook Building_footprint_extraction.ipynb
```

or use Google Colab.

---

# 📈 Future Improvements

* Deploy as Web Application
* Real-time Satellite Analysis
* Multi-class Segmentation
* Building Height Estimation
* GIS Integration
* Transformer-based Segmentation Models
* Cloud Deployment
* Automated Tax Estimation System

---

# 💡 Learning Outcomes

This project demonstrates:

* End-to-end Deep Learning pipeline
* Semantic Segmentation
* Remote Sensing Image Analysis
* Dataset preprocessing
* Model training & evaluation
* Practical Computer Vision implementation

---

# 👩‍💻 Author

Ananya Jindal

Deep Learning | Computer Vision | AI Projects
---

