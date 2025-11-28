# Multi-Product Sales Forecasting Analysis

## Project Overview
Data analysis portfolio project analyzing multi-product sales data to uncover trends, patterns, and generate forecasts.

**Dataset Source:** [OpenDataBay - Multi-Product Sales](https://www.opendatabay.com/data/consumer/e728abfe-2b94-4ec6-8270-9838c21f1da0)

## Dataset Description
- **Records:** 4,600 daily records
- **Date Range:** June 2010 onwards (~12 years)
- **Products:** 4 products (P1, P2, P3, P4)
- **Features:**
  - `Date`: Transaction date
  - `Q-P1` to `Q-P4`: Quantity sold per product
  - `S-P1` to `S-P4`: Sales revenue per product

## Project Structure
```
Multi-Product-Sales-Forecasting/
├── data/
│   ├── raw/                    # Original dataset
│   │   └── statsfinal.csv
│   └── processed/              # Cleaned data
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda_visualization.ipynb
│   ├── 04_statistical_analysis.ipynb
│   └── 05_forecasting.ipynb
├── src/                        # Python scripts (optional)
├── reports/
│   ├── figures/                # Saved visualizations
│   └── exports/                # Exported reports
├── docs/                       # Documentation
└── README.md
```

## Analysis Workflow
1. **Data Exploration** - Understand dataset structure and basic statistics
2. **Data Cleaning** - Handle missing values, convert types, feature engineering
3. **EDA & Visualization** - Trends, comparisons, patterns, correlations
4. **Statistical Analysis** - Hypothesis testing, time series decomposition
5. **Forecasting** - Build and evaluate prediction models (optional)

## Technologies Used
- Python 3.12
- Pandas, NumPy
- Matplotlib, Seaborn
- Scipy, Statsmodels
- Scikit-learn (optional)

## Getting Started
1. Clone this repository
2. Create virtual environment:
   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate  # macOS/Linux
   # .venv\Scripts\activate   # Windows
   ```
3. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
4. Open notebooks in order (01 → 05)
5. Run each cell and complete the sections

## License
This project is for educational purposes.
