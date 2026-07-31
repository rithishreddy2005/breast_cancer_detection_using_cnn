# Breast Cancer Detection using CNN

## Overview

This project uses a Convolutional Neural Network (CNN) to classify breast cancer histopathology images as **Benign** or **Malignant**. The model is trained on the **BreaKHis (Breast Cancer Histopathological Database)** dataset.

## Features

- Binary classification of breast cancer images
- Image preprocessing and normalization
- CNN-based deep learning model
- Model evaluation using accuracy and loss metrics
- Prediction on new histopathology images

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn

## Dataset

This project uses the **BreaKHis** dataset.

### Download Dataset

- Kaggle: https://www.kaggle.com/datasets/ambarish/breakhis
- Official Website: https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/

### Dataset Setup

After downloading and extracting the dataset, place it inside the project as shown below:

```
Breast-Cancer-Detection-CNN/
│
├── dataset/
│   └── BreaKHis_v1/
│       └── histology_slides/
│           └── breast/
│               ├── benign/
│               └── malignant/
```

Update the dataset path in `breast_cancer.ipynb` if necessary.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Breast-Cancer-Detection-CNN.git
cd Breast-Cancer-Detection-CNN
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `breast_cancer.ipynb` and run all cells.

## Results

The CNN model classifies breast tissue images into:

- Benign
- Malignant

The notebook also displays:

- Training Accuracy
- Validation Accuracy
- Loss Curves
- Sample Predictions

## Project Structure

```
Breast-Cancer-Detection-CNN/
│
├── breast_cancer.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── dataset/
└── images/
```

## Author

**K Rithish Reddy**