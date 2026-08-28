# Car Market Analysis

## Project Overview

This project analyzes the CarDekho used-car dataset to identify important market trends and pricing patterns. The analysis examines factors such as manufacturing year, selling price, present price, kilometers driven, fuel type, seller type, transmission, and previous owners.

The project uses data analysis, visualization, and machine learning techniques to understand the factors influencing used-car selling prices and provide data-driven insights for buying, selling, and pricing decisions.

## Objectives

- Analyze the CarDekho used-car dataset.
- Understand relationships between vehicle attributes and selling price.
- Identify important factors affecting used-car prices.
- Visualize market trends and pricing patterns.
- Build a Random Forest Regression model for selling-price prediction.
- Evaluate model performance using MAE, RMSE, and R².

## End Users

- **Car Buyers** – Compare cars and identify reasonable prices.
- **Car Sellers** – Estimate competitive selling prices.
- **Car Dealers** – Understand demand and pricing trends.
- **Used-Car Businesses** – Support inventory and pricing decisions.
- **Data Analysts/Business Teams** – Derive insights from automobile market data.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

The project guidelines specify Python, Pandas, Matplotlib, Seaborn, and NumPy. Scikit-learn is used for the Random Forest Regression model, while Joblib is used to save the trained model.

## Dataset

The project uses the CarDekho used-car dataset.

The dataset contains information related to:

- Car name
- Manufacturing year
- Selling price
- Present price
- Kilometers driven
- Fuel type
- Seller type
- Transmission
- Previous owners

After removing duplicate records, the analyzed dataset contains **299 records** and **9 features**.

## Project Workflow

1. Load the CarDekho dataset.
2. Inspect the dataset structure and data types.
3. Check for missing and duplicate records.
4. Remove duplicate records.
5. Perform exploratory data analysis.
6. Analyze numerical and categorical features.
7. Generate data visualizations.
8. Encode categorical features.
9. Split the data into training and testing sets.
10. Train the Random Forest Regression model.
11. Evaluate model performance.
12. Analyze prediction errors.
13. Analyze feature importance.
14. Save the trained model as a `.pkl` file.

## Exploratory Data Analysis

The analysis includes:

- Dataset structure and information
- Numerical feature analysis
- Categorical feature analysis
- Selling-price distribution
- Selling price by fuel type
- Selling price by transmission type
- Correlation analysis
- Prediction-error analysis
- Feature importance analysis

## Model

### Random Forest Regression

A Random Forest Regression model is used to predict the selling price of used cars based on the available vehicle features.

The trained model is saved as:

`car_market_random_forest_model.pkl`

## Model Evaluation

The model is evaluated using:

- **Mean Absolute Error (MAE)**
- **Root Mean Squared Error (RMSE)**
- **R² Score**

The final model achieved the following results on the test data:

- **MAE:** 1.3682
- **RMSE:** 3.3563
- **R² Score:** 0.5629

These metrics are used to assess the prediction accuracy and overall performance of the Random Forest Regression model.

## Key Results and Insights

- **Present Price** has the strongest numerical relationship with **Selling Price**.
- The correlation between Present Price and Selling Price is approximately **0.88**.
- **Petrol** is the most common fuel type.
- **Dealer** is the most common seller type.
- **Manual** is the most common transmission type.
- **Present Price** is the most important predictive feature in the Random Forest model.
- The Random Forest model was successfully trained and validated.

## Project Outputs

The project produces:

- Dataset analysis results
- Exploratory data analysis
- Data visualizations
- Correlation analysis
- Prediction-error analysis
- Random Forest model evaluation
- Feature importance analysis
- Trained machine learning model

## Project Files

```text
Car_Market_Analysis/
├── Car_Market_Analysis.ipynb
├── car_market_random_forest_model.pkl
├── requirements.txt
├── README.md
└── DIY_PPT_Template.pptx