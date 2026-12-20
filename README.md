# Heart Disease Analysis

A Python project focused on exploratory data analysis (EDA), data cleaning, categorical encoding, and feature scaling using a heart disease dataset.

## Project contents

```text
heart-disease-analysis/
├── Heart.ipynb
├── heart.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset

- File: `heart.csv`
- Shape: 918 rows × 12 columns
- Target column: `HeartDisease`
- The notebook reads the dataset using the relative path `pd.read_csv("heart.csv")`.

## Work covered

- Inspected the dataset structure, summary statistics, duplicates, and missing values.
- Visualized the target distribution and distributions of selected numerical features.
- Replaced zero values in `Cholesterol` and `RestingBP` with the mean of their respective non-zero values.
- Explored relationships between patient attributes and `HeartDisease` using count plots, box plots, violin plots, and a correlation heatmap.
- Applied one-hot encoding with `pandas.get_dummies()`.
- Standardized numerical features using scikit-learn's `StandardScaler`.

## Requirements

- Python 3.9+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the project

1. Download or clone this repository.
2. Open a terminal in the project directory.
3. Install the dependencies.
4. Launch Jupyter:

```bash
jupyter notebook
```

5. Open `Heart.ipynb` and run the cells from top to bottom.

**Important:** Keep `Heart.ipynb` and `heart.csv` in the same directory. The notebook uses a relative file path, so moving the CSV elsewhere will cause a `FileNotFoundError` unless you update the path in the notebook.

## Scope note

This repository contains EDA and preprocessing. The notebook does **not** currently train, evaluate, or compare a machine-learning classification model, so the project description should not claim model performance or prediction results.
