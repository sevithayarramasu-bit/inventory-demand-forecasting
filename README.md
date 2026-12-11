# Inventory Demand Forecasting Using Machine Learning

## About the Project

This project focuses on analyzing historical sales data and predicting product demand using machine learning techniques. It explores sales patterns across multiple stores and items to understand how factors such as dates, weekdays, weekends, and holidays relate to sales.

The goal is to build a machine learning model that can help estimate product demand and support better inventory planning.

## Dataset

The dataset contains **913,000 records** with the following columns:

- `date` – Date of the recorded sales
- `store` – Store identifier
- `item` – Product identifier
- `sales` – Number of units sold

The dataset covers 10 stores and 50 different items, with sales records from 2013 to 2017.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Holidays

## Project Workflow

1. **Data Loading:** Imported and explored the sales dataset using Pandas.
2. **Data Preprocessing:** Extracted year, month, and day from the date column.
3. **Feature Engineering:** Created weekday, weekend, holiday, and cyclical month features.
4. **Exploratory Data Analysis:** Studied sales trends using charts, distributions, moving averages, and correlation analysis.
5. **Data Preparation:** Separated the input features and target variable and split the data into training and validation sets.
6. **Feature Scaling:** Applied StandardScaler to normalize the input features.
7. **Model Building:** Trained and compared different machine learning models.
8. **Model Evaluation:** Evaluated model performance using Mean Absolute Error (MAE).

## Machine Learning Models

The following models were implemented:

- Linear Regression
- Lasso Regression
- Ridge Regression
- XGBoost Regressor

## Model Results

The models were evaluated using Mean Absolute Error (MAE).

| Model | Validation MAE |
|---|---:|
| Linear Regression | 20.97 |
| Lasso Regression | 21.07 |
| Ridge Regression | 20.97 |
| XGBoost Regressor | **6.92** |

XGBoost achieved the lowest validation error among the models tested.

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/inventory-demand-forecasting.git
   ```

2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost holidays jupyter
   ```

3. Make sure the dataset file `train.csv` is available in the same directory as the notebook.

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Run the notebook cells to explore the data, train the models, and evaluate their performance.

## Project Status

Completed initial implementation and model comparison.

## Author

**Sevitha Yarramasu**
