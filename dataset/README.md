# BreakHis Dataset

This project uses the **BreaKHis (Breast Cancer Histopathological Database)** for training and evaluating the CNN model.

## Dataset Information

- **Dataset Name:** BreaKHis (Breast Cancer Histopathological Database)
- **Total Images:** 7,909
- **Classes:**
  - Benign
  - Malignant
- **Magnification Levels:**
  - 40X
  - 100X
  - 200X
  - 400X

## Download the Dataset

Download the dataset from either of the following sources:

### Kaggle
https://www.kaggle.com/datasets/ambarish/breakhis

### Official Website
https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/

## How to Use

1. Download the dataset from one of the links above.
2. Extract the downloaded archive.
3. Place the extracted folder inside the `dataset` directory.

The project structure should look like this:

```text
dataset/
└── BreaKHis_v1/
    └── histology_slides/
        └── breast/
            ├── benign/
            └── malignant/
```

If your notebook uses a different dataset location, update the dataset path in `breast_cancer.ipynb` accordingly.

> **Note:** The dataset is **not included** in this repository because it is approximately **4 GB**, which exceeds GitHub's recommended repository size.