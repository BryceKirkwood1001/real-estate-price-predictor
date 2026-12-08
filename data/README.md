# Dataset

This directory contains the data used for the Real Estate Price Predictor project.

## Source

**Dataset:** [House Prices — Advanced Regression Techniques (Kaggle)](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

The dataset contains historical residential property sales from Ames, Iowa, including property characteristics and sale prices.

## Setup

The dataset is not included in this repository and must be downloaded separately.

1. Download the dataset from the Kaggle link above.
2. Extract the downloaded ZIP file.
3. Place `train.csv` in this directory.

The resulting directory should look like:

```text
data/
├── README.md
└── train.csv
```

The project's Jupyter Notebooks use `train.csv` for exploratory data analysis and model training.

## Notes

- `SalePrice` is the target variable used for prediction.
- The dataset contains 1,460 labeled training examples.
- The CSV file is excluded from Git tracking.