# Retail Demand Forecasting System

An end-to-end machine learning project designed to forecast retail product demand across different stores. The system uses historical sales patterns, time-series features, and a Random Forest regression model to generate demand predictions and support data-driven inventory management.

## Project Overview

Accurate demand forecasting plays an important role in retail inventory management. This project develops a predictive system that estimates future product demand using historical retail sales data.

The model analyzes sales trends, previous demand, and rolling averages to identify patterns and generate forecasts. An interactive Streamlit dashboard is also included to make the results easier to explore and interpret.

## Key Features

- Synthetic retail sales data generation.
- Time-series feature engineering using lag variables and rolling averages.
- Demand prediction using a Random Forest Regressor.
- Model evaluation using forecasting performance metrics.
- Future demand prediction for inventory planning.
- Interactive dashboard developed with Streamlit.
- Visualization of actual vs. predicted demand and feature importance.

## Project Workflow

The project follows these major stages:

1. **Data Generation:** Create a synthetic retail dataset containing store-level and product-level sales information.
2. **Data Preprocessing:** Prepare the dataset for machine learning and organize historical demand records.
3. **Feature Engineering:** Generate lag features and rolling averages to capture historical sales patterns.
4. **Model Training:** Train a Random Forest regression model using the engineered features.
5. **Model Evaluation:** Assess forecasting performance using relevant evaluation metrics.
6. **Future Forecasting:** Generate next-day demand predictions for different store-product combinations.
7. **Visualization:** Present forecasting results through charts and an interactive Streamlit dashboard.

## Project Structure

```text
Retail-Demand-Forecasting/
│
├── generate_retail_demand_data.py
├── train_forecast_model.py
├── forecast_future.py
├── app.py
│
├── outputs/
│   ├── feature_importance.png
│   ├── forecast_plot.png
│   ├── future_forecast.csv
│   └── model_metrics.txt
│
└── README.md
```

## Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning and model evaluation |
| Matplotlib | Data visualization |
| Streamlit | Interactive dashboard development |

## Results & Outputs

The project generates the following outputs:

- **Feature Importance:** Identifies the most influential variables used by the forecasting model.
- **Forecast Visualization:** Compares actual demand with model predictions.
- **Future Demand Predictions:** Exports predicted demand into a CSV file.
- **Model Performance Report:** Stores the evaluation metrics of the trained model.

## Business Applications

The forecasting system can support retail businesses in several operational areas:

- **Inventory Optimization:** Maintain appropriate stock levels based on expected demand.
- **Stockout Reduction:** Identify products that may require replenishment.
- **Replenishment Planning:** Support better purchasing and restocking decisions.
- **Promotion Analysis:** Explore how promotional activities influence product demand.
- **Data-Driven Decisions:** Use historical sales patterns to support inventory management strategies.

## Installation & Execution

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Retail-Demand-Forecasting
```

### 2. Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib streamlit
```

### 3. Generate the Dataset

```bash
python generate_retail_demand_data.py
```

### 4. Train the Forecasting Model

```bash
python train_forecast_model.py
```

### 5. Generate Future Predictions

```bash
python forecast_future.py
```

### 6. Launch the Dashboard

```bash
python -m streamlit run app.py
```

## Future Improvements

- Experiment with advanced forecasting algorithms such as XGBoost and time-series models.
- Incorporate real-world retail sales datasets.
- Include additional variables such as holidays, seasonal trends, and pricing changes.
- Extend forecasting to multiple days or weeks.
- Improve inventory recommendations by incorporating lead times and safety stock calculations.

---

**Project Focus:** Machine Learning | Time-Series Feature Engineering | Retail Analytics | Demand Forecasting | Inventory Optimization
