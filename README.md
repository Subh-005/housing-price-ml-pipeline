# Bengaluru House Price Prediction 🏡

## Project Overview
This project is an end-to-end machine learning pipeline designed to predict real estate prices in Bengaluru, India. By cleaning raw data, engineering new features, and removing outliers, this project builds a robust Linear Regression model to estimate property values based on square footage, location, and the number of bedrooms (BHK).

## Dataset
The dataset used is the **Bengaluru House Price Data** (available on Kaggle). It contains information on various properties across the city, including their area type, location, size, and price.

## Tech Stack Used
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib
* **Environment:** Jupyter Notebook

## Key Steps & Methodology
1. **Data Cleaning:** Handled missing values (e.g., filling empty bathrooms with the median) and dropped columns that had too much missing data to be useful.
2. **Feature Engineering:** Cleaned messy text data to extract integer values for bedrooms (BHK) and created a `price_per_sqft` metric to help identify extreme outliers.
3. **Outlier Removal:** Applied domain knowledge and statistical filtering to remove properties with unrealistic square footage per room or illogical pricing anomalies.
4. **Model Training:** Utilized a Scikit-Learn Pipeline with One-Hot Encoding and a StandardScaler to train a Linear Regression model, achieving an $R^2$ score of approximately 82%.

## How to Run This Project
1. Clone this repository to your local machine.
2. Ensure you have Jupyter Notebook installed, along with `pandas`, `numpy`, and `scikit-learn`.
3. Keep the `Bengaluru_House_Data.csv` file in the same directory as the notebook.
4. Run all cells in the `.ipynb` file to view the data cleaning process and model evaluation.

