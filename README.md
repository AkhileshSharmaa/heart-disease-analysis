# Heart Disease Analysis

This project focuses on exploring and preprocessing a heart disease dataset using Python. It covers statistical analysis, data cleaning, visualization, and feature transformation to prepare the dataset for further analysis and machine learning workflows.

The analysis examines different patient attributes and their relationship with the `HeartDisease` target variable, using statistical summaries and visualizations to identify patterns in the data.

## Key Operations

- **Data Inspection:** Examined dataset dimensions, column names, data types, descriptive statistics, duplicate records, and missing values.
- **Data Distribution:** Analyzed the distribution of heart disease cases and numerical features such as Age, RestingBP, Cholesterol, and MaxHR.
- **Data Cleaning:** Identified zero values in Cholesterol and RestingBP and replaced them with the mean calculated from their non-zero values.
- **Exploratory Data Analysis:** Used count plots, box plots, violin plots, and correlation heatmaps to examine relationships between patient attributes and heart disease.
- **Categorical Encoding:** Applied One-Hot Encoding using Pandas `get_dummies()` to convert categorical variables into numerical features.
- **Feature Scaling:** Used Scikit-learn's `StandardScaler` to standardize numerical features, including Age, RestingBP, Cholesterol, MaxHR, and Oldpeak.

## Technologies & Libraries

- **Python** — data analysis and preprocessing.
- **Pandas** — data manipulation, filtering, and cleaning.
- **NumPy** — numerical operations.
- **Matplotlib** — data visualization.
- **Seaborn** — statistical visualization.
- **Scikit-learn** — categorical preprocessing and feature scaling.

## Dataset Information

- **Dataset:** `heart.csv`
- **Records:** 918
- **Columns:** 12
- **Target Variable:** `HeartDisease`

The target variable represents the heart disease classification in the dataset.

## Project Structure

```text
heart-disease-analysis/
│
├── Heart.ipynb
├── heart.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### Requirements

- Python 3.9+
- Jupyter Notebook

### Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Heart-Disease-Analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

### Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Heart.ipynb` and execute the cells from top to bottom.

**Note:** Keep `Heart.ipynb` and `heart.csv` in the same directory because the notebook uses a relative file path to load the dataset.

## Project Scope

This project covers exploratory data analysis and data preprocessing. The resulting dataset includes encoded categorical variables and standardized numerical features, providing a prepared foundation for subsequent machine learning tasks.

Model training and prediction are not included in the current implementation.
