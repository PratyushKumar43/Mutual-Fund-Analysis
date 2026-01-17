# Mutual Fund Analysis

A comprehensive data analysis project for identifying high-performing mutual fund schemes with optimal risk-return balance.

## Overview

This project analyzes over 2,500 mutual fund schemes to identify the top 30 funds based on returns, risk metrics, and expense ratios. The analysis combines Python-based data processing with interactive Power BI visualizations.

## Features

- **Data Processing**: Automated cleaning, normalization, and scoring of 2,500+ mutual fund schemes
- **Smart Filtering**: Custom algorithm to identify top-performing funds based on multiple criteria
- **Interactive Dashboard**: Power BI dashboard with dynamic filters and comprehensive KPIs
- **Risk Assessment**: Analysis of fund performance across different risk levels and categories

## Technology Stack

- **Python**: Data analysis and processing (Pandas, Scikit-learn)
- **Excel**: Data validation and intermediate storage
- **Power BI**: Interactive visualization and reporting

## Analysis Methodology

### 1. Data Preparation
- Removed irrelevant columns and handled missing values
- Standardized numeric formats for consistency
- Applied statistical analysis (mean, median, standard deviation)

### 2. Data Normalization
- Utilized MinMaxScaler for feature scaling
- Normalized returns and expense ratios for fair comparison

### 3. Scoring Algorithm
Funds are evaluated based on:
- 3-year return performance
- Expense ratio efficiency
- Fund age and stability
- Consistent positive 1-year returns

### 4. Results
The analysis outputs the top 30 mutual funds optimized for high returns and low risk.

## Dashboard Highlights

The Power BI dashboard provides:

- **Dynamic Filters**: Fund type, category, AMC name, risk level, and ratings
- **Investment Analysis**: Total AUM breakdown by fund type
- **SIP vs Lumpsum**: Comparative analysis of investment strategies
- **Expense Ratios**: Cost comparison across categories
- **Performance Metrics**: 3-year returns and fund manager performance
- **Key Insights**: Auto-generated insights with visual indicators

## Key Insights

| Metric | Finding |
|--------|---------|
| **Leading Fund Type** | Equity Funds (₹1.35M Cr AUM) |
| **Lowest Expense Ratio** | Index Funds (0.26%) |
| **Average SIP** | ₹528.50/month |
| **Top 3-Year Returns** | Equity: 37.84%, Hybrid: 14.25% |

## Project Structure

```
Mutual-Fund-Analysis/
├── Mutual Fund Analysis.ipynb    # Python analysis notebook
├── README.md                       # Project documentation
└── index.md                        # Additional documentation
```

## Getting Started

### Prerequisites
- Python 3.x with Pandas and Scikit-learn
- Power BI Desktop (for viewing dashboard)
- Excel (for data files)

### Installation

1. Clone the repository
2. Install required Python packages:
   ```
   pip install pandas scikit-learn numpy
   ```
3. Open the Jupyter notebook to explore the analysis
4. View the Power BI dashboard for interactive insights

## Usage

Run the Jupyter notebook to:
- Load and clean the mutual fund dataset
- Apply the scoring algorithm
- Generate filtered results of top-performing funds
- Export data for visualization

## License

This project is available for educational and analytical purposes.

## Disclaimer

This analysis is for informational purposes only and does not constitute financial advice. Always consult with a qualified financial advisor before making investment decisions.
