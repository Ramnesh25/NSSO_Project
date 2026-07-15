# 📊 NSSO Project: India’s Import and Export Analysis & Forecasting (Python)

## Overview

This repository contains the Python implementation of my internship project on **India's Import and Export Analysis and Forecasting**. The project focuses on analyzing India's merchandise trade trends over multiple financial years and forecasting future trade values using time series analysis.

The project was completed as part of my internship work and demonstrates data cleaning, exploratory data analysis, visualization, and forecasting using Python.

---

## Objectives

* Analyze India's merchandise import and export trends.
* Study the growth of imports and exports across financial years.
* Compare trade performance over time.
* Examine trade balance trends.
* Forecast the next financial year's import and export values using the ARIMA time series model.
* Generate visualizations for better interpretation of trade patterns.

---

## Dataset

* **Source:** Ministry of Commerce & Industry, Government of India
* **Trade Data:** Merchandise Trade
* **Unit:** US$ Million
* **Period Covered:** Financial Years (1991–92 onwards)

The dataset includes:

* Financial Year
* Imports (US$ Million)
* Exports (US$ Million)
* Trade Balance
* Growth Rates (where applicable)

---

## Methodology

The workflow followed in this project includes:

1. Data Import
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Trend Visualization
5. Time Series Forecasting using ARIMA
6. Model Evaluation
7. Forecasting the Next Financial Year

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Statsmodels
* Scikit-learn

---

## Forecasting Model

The project uses the **ARIMA (AutoRegressive Integrated Moving Average)** model for forecasting future trade values.

Steps followed:

* Train-Test Split
* ARIMA Model Selection
* Model Fitting
* Forecast Generation
* Performance Evaluation using MAE and RMSE

---

## Visualizations

The repository includes visualizations such as:

* Import Trend
* Export Trend
* Trade Balance Trend
* Actual vs Forecast Comparison
* Forecast for the Next Financial Year

---

## Repository Structure

```
NSSO-Project/
│
├── Data/
│   └── Trade_at_glance.xlsx
│
├── Python/
│   └── Import_Export_ARIMA.ipynb
│
├── Images/
│   ├── Import_Trend.png
│   ├── Export_Trend.png
│   └── Forecast.png
│
└── README.md
```

---

## How to Run

1. Clone this repository.

```bash
git clone https://github.com/yourusername/NSSO-Project.git
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn openpyxl
```

3. Open the Jupyter Notebook.

```bash
jupyter notebook
```

4. Run the notebook step by step to reproduce the analysis and forecast.

---

## Results

The analysis provides:

* Historical import and export trends.
* Trade balance analysis.
* Forecasted value for the next financial year using the ARIMA model.
* Model evaluation metrics including MAE and RMSE.

---

## Future Scope

Possible extensions of this project include:

* Commodity-wise trade forecasting (HS 2-Digit Codes)
* Country-wise import and export analysis
* Interactive dashboards using Tableau or Power BI
* Comparison of multiple forecasting models such as SARIMA, Prophet, and LSTM

---

## Acknowledgements

* Ministry of Commerce & Industry, Government of India
* Directorate General of Commercial Intelligence and Statistics (DGCI&S)
* National Statistical Office (NSO), Ministry of Statistics and Programme Implementation (MoSPI)

---

## Author

**Rishabh Singh**

M.Sc. Statistics
University of Lucknow

**Skills:** Python | Statistics | SQL | Excel | Tableau | Time Series Analysis | Data Analytics

---

## License

This repository is intended for educational and academic purposes. The original trade data belongs to the respective Government of India authorities.
