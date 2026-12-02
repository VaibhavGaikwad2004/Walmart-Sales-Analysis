# Walmart Sales Analysis & 12-Week Sales Forecasting

## Project Overview

This project focuses on analyzing Walmart's historical weekly sales data across 45 stores to identify sales trends, understand the impact of economic factors, evaluate store performance, and forecast sales for the next 12 weeks.

The project uses Exploratory Data Analysis (EDA), statistical analysis, data visualization, and the Holt-Winters Exponential Smoothing forecasting method.

## Business Objectives

- Analyze historical weekly sales patterns.
- Identify seasonal trends and holiday-related sales patterns.
- Study the relationship between sales and economic factors such as unemployment, temperature, and CPI.
- Identify the highest- and lowest-performing stores.
- Build store-wise sales forecasting models for the next 12 weeks.
- Compare forecasting performance against a naive baseline.

## Dataset Description

The dataset contains 6,435 records covering 45 Walmart stores.

| Column | Description |
|---|---|
| Store | Store identification number |
| Date | Weekly sales date |
| Weekly_Sales | Total weekly sales |
| Holiday_Flag | Indicates whether the week includes a holiday |
| Temperature | Temperature in the region |
| Fuel_Price | Fuel price |
| CPI | Consumer Price Index |
| Unemployment | Regional unemployment rate |

**Dataset period:** February 2010 – October 2012

**Dataset size:** 6,435 rows × 8 columns

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Understanding and Cleaning

- Inspected dataset dimensions, data types, and statistical summaries.
- Converted the Date column into a proper datetime format.
- Checked for missing values and duplicate records.
- Performed data validation and prepared the dataset for analysis.

### 2. Exploratory Data Analysis (EDA)

- Analyzed weekly sales distributions.
- Examined store-wise sales performance.
- Investigated monthly sales trends.
- Studied correlations between weekly sales and economic variables.
- Analyzed outliers using the Interquartile Range (IQR) method.

Potentially genuine seasonal and holiday-related sales peaks were retained rather than automatically removed as outliers.

### 3. Business Analysis

Investigated the relationship between weekly sales and:
- Unemployment
- Temperature
- Consumer Price Index (CPI)

Also identified top- and bottom-performing stores based on cumulative historical sales.

### 4. Sales Forecasting

Implemented the Holt-Winters Exponential Smoothing model with:

- Additive trend
- Additive seasonality
- Seasonal period of 52 weeks
- Forecast horizon of 12 weeks

Models were trained separately for each of the 45 stores.

### 5. Model Evaluation

Used a chronological train-test split, reserving the final 12 observations per store for testing.

Compared Holt-Winters performance against a naive baseline that repeats the last training observation across the forecast horizon.

Evaluation metrics:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Key Business Insights

### 1. Seasonal Sales Trends

Monthly average sales analysis showed:

- December recorded the highest average weekly sales: approximately $1.28 million.
- November recorded approximately $1.15 million.
- January recorded the lowest average weekly sales: approximately $0.92 million.

This suggests stronger sales activity during the November–December holiday shopping period.

### 2. Unemployment Impact

The overall correlation between unemployment and weekly sales was approximately **-0.1062**, indicating a very weak negative relationship.

Store-wise analysis identified:
- Store 38: -0.7853
- Store 44: -0.7801

These stores showed the strongest negative correlations.

### 3. Temperature Impact

The overall correlation between temperature and weekly sales was approximately **-0.0638**, indicating a very weak negative relationship.

Store-wise analysis:
- Strongest negative correlation: Store 10 (-0.4326)
- Strongest positive correlation: Store 26 (+0.2117)

### 4. CPI Impact

The overall correlation between CPI and weekly sales was approximately **-0.0726**, indicating a very weak negative relationship.

Store-wise analysis:
- Strongest negative correlation: Store 36 (-0.9151)
- Strongest positive correlation: Store 38 (+0.8128)

### 5. Top-Performing Stores

| Rank | Store | Total Historical Sales |
|---|---:|---:|
| 1 | 20 | $301.40 million |
| 2 | 4 | $299.54 million |
| 3 | 14 | $289.00 million |
| 4 | 13 | $286.52 million |
| 5 | 2 | $275.38 million |

### 6. Lowest-Performing Store

- Highest-performing store: Store 20
- Lowest-performing store: Store 33
- Difference in cumulative historical sales: approximately $264.24 million.

These figures represent cumulative sales over the available dataset period and are not adjusted for store size or market conditions.

## Forecasting Results

Generated 12-week forecasts for all 45 stores.

| Metric | Result |
|---|---:|
| Number of stores | 45 |
| Forecast horizon | 12 weeks |
| Total predictions | 540 |
| Average MAE | 39,118.15 |
| Average RMSE | 48,081.90 |

### Model Comparison

| Model | Average MAE | Average RMSE |
|---|---:|---:|
| Naive Baseline | 59,239.97 | 70,664.18 |
| Holt-Winters | 39,118.15 | 48,081.90 |

Holt-Winters achieved approximately:

- **33.97% reduction in MAE**
- **31.94% reduction in RMSE**

Compared with the naive baseline, Holt-Winters provided better forecasting performance on the selected test period.

## Forecast Output

The final forecast dataset contains 540 predictions:

- 45 unique stores.
- 12 weekly forecasts per store.
- No missing values.
- No duplicate forecast records.

Output file: `Walmart_12_Week_Sales_Forecast.csv`

## Project Limitations

- The dataset covers approximately 2.75 years, limiting the amount of historical annual seasonal information available.
- Holt-Winters uses historical sales patterns and does not incorporate future economic or holiday variables.
- Correlation does not establish causation.
- Model performance was compared against a naive baseline; other forecasting methods may perform differently.
- Forecasts represent estimates, not actual future sales.

## Future Improvements

- Compare Holt-Winters with SARIMA and other forecasting methods.
- Explore machine learning models such as Random Forest and XGBoost.
- Incorporate holiday and economic variables into forecasting.
- Perform more extensive hyperparameter tuning.
- Develop an interactive sales analysis dashboard using Power BI.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/VaibhavGaikwad2004/Walmart-Sales-Analysis.git
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn jupyter
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the analysis

Open the project notebook and execute the cells sequentially.

Ensure the dataset is available at the path specified in the notebook.

## Conclusion

This project demonstrates an end-to-end data analysis and forecasting workflow, from data cleaning and exploratory analysis to store-wise time-series forecasting and model evaluation.

The analysis identifies seasonal sales patterns, differences in store performance, and varying relationships between sales and economic indicators. The Holt-Winters model outperformed the naive baseline in the evaluation, providing a useful starting point for weekly retail sales forecasting.
