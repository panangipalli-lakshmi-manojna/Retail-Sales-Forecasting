# Retail Sales Forecasting using Machine Learning

## Project Overview
Built a machine learning model to forecast weekly retail sales using historical Walmart data to support inventory planning and business decisions.

## Project Structure
Retail-Sales-Forecasting/
├── data/ # Dataset files
├── notebooks/ # Jupyter notebooks
│ ├── 01_data_cleaning.ipynb
│ ├── 02_eda.ipynb
│ └── 03_modeling.ipynb
├── results/ # Output visualizations and results
├── README.md # Project documentation
└── requirements.txt # Python dependencies

text

## Key Findings
1. **Random Forest outperformed Linear Regression** with 15% lower RMSE
2. **Holiday weeks increase sales** by approximately $182,000 on average
3. **Store performance varies significantly** across three categories (Low/Medium/High)
4. **Economic indicators** (CPI, Unemployment) show moderate correlation with sales

## Technologies Used
- Python 3.13
- pandas, numpy (Data manipulation)
- matplotlib, seaborn (Visualization)
- scikit-learn (Machine Learning)

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Run notebooks in order: 01 → 02 → 03
3. View results in the `results/` folder