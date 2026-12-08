# Real Estate Price Prediction Using Machine Learning

A machine learning project exploring how residential property characteristics can be used to predict home sale prices.

Using the Ames Housing dataset, I trained and evaluated several regression algorithms, experimented with feature selection and hyperparameter tuning, and investigated the factors affecting prediction accuracy.

## Project Overview

The goal of this project was to gain practical experience with the machine learning development process by solving a real-world regression problem.

The project explores three main questions:

1. How accurately can property characteristics predict residential sale prices?
2. How do different regression algorithms compare?
3. How does adding features and adjusting model complexity affect prediction performance?

## Dataset

**Source:** [Ames Housing — Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

The dataset contains 1,460 training examples of residential property sales in Ames, Iowa, with information about property size, quality, construction, location, and other characteristics.

**Target:** `SalePrice`

The final feature set includes:

- `GrLivArea` — Above-ground living area
- `OverallQual` — Overall material and finish quality
- `1stFlrSF` — First-floor square footage
- `YearBuilt` — Construction year
- `GarageCars` — Garage capacity
- `TotalBsmtSF` — Basement square footage
- `FullBath` — Number of full bathrooms
- `Neighborhood` — Neighborhood classification

## Methods

### Exploratory Data Analysis

I used Pandas and Matplotlib to investigate the dataset, including:

- Sale price distributions and descriptive statistics
- Missing values and feature data types
- Correlations between numerical features and sale prices
- Relationships between property characteristics and selling prices

### Model Training

Three regression algorithms were compared:

- **Decision Tree Regressor:** Explored tree depth, underfitting, and overfitting.
- **Linear Regression:** Established a simple linear modeling approach.
- **Random Forest Regressor:** Combined multiple decision trees to improve predictive performance.

A median-price baseline was also used to evaluate whether the trained models provided meaningful improvements.

Categorical neighborhood information was incorporated using one-hot encoding, with preprocessing managed through scikit-learn pipelines.

### Model Optimization

I experimented with additional features and used five-fold cross-validation to evaluate random forest hyperparameters, including maximum tree depth and minimum samples per leaf.

## Results

The following results were obtained using an 80/20 training/validation split.

| Model | Validation MAE |
|---|---:|
| Median baseline | $54,318.65 |
| Decision tree (depth 8) | $24,594.26 |
| Linear regression | $24,375.10 |
| Random forest (5 features) | $21,335.64 |
| Random forest (7 features) | $19,802.25 |
| Random forest (7 numerical + Neighborhood) | **$18,715.18** |

The expanded random forest achieved approximately a **65.5% reduction in validation MAE** compared with the median baseline.

These scores represent exploratory validation performance, not independent final test results.

### Error Analysis

The random forest generally performed better on homes in more common price ranges.

For properties selling below $150,000, mean absolute error was approximately $14,153. For properties selling above $350,000, it increased to approximately $52,326.

This suggests that the model may have greater difficulty predicting expensive or unusual properties.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
real-estate-price-predictor/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   └── 02_model_training.ipynb
├── data/
│   └── README.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Running the Project

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Download `train.csv` from the Ames Housing Kaggle competition. (see /data/README.md)
5. Place the CSV in the `data/` directory.
6. Open the notebooks in Jupyter or VS Code and run the cells in order.

## Limitations and Future Improvements

This project uses historical property sales from Ames, Iowa, and is intended as an educational exploration of machine learning rather than a production-ready property valuation system.

Because the validation data influenced model development, reported results should not be interpreted as an unbiased estimate of real-world performance.

Potential improvements include using an independent test dataset, incorporating more property characteristics, exploring additional regression algorithms, and training on more recent local housing market data.

## Conclusion

This project provided experience with exploratory data analysis, preprocessing, regression, model evaluation, feature engineering, cross-validation, and error analysis.

The most important finding was that a model's usefulness depends not only on the algorithm but also on the information available to it and how carefully its predictions are evaluated.