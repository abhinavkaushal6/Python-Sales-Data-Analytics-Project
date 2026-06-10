# Python Sales Data Analytics Project

An end-to-end retail analytics and forecasting project built using **Python, MySQL, SQL, pandas, seaborn, matplotlib, and Prophet**.

This project demonstrates how a large denormalized retail transaction dataset can be transformed into a normalized relational database, analyzed through business intelligence techniques, and used for time-series sales forecasting.

## Project Overview

The project follows a complete analytics workflow:

1. Data ingestion from a retail superstore-style CSV dataset
2. Database normalization into a **five-table Third Normal Form (3NF)** schema
3. Data extraction and aggregation using **MySQL + SQL JOIN queries**
4. Business intelligence analysis using **pandas, seaborn, and matplotlib**
5. Sales forecasting using **Facebook/Meta Prophet**
6. Model evaluation and iterative improvement using **MAE, RMSE, and MAPE**

## Problem Statement

Retail businesses often store transactional data in flat files with repeated customer, product, and location information. This creates:

- Redundancy
- Poor query efficiency
- Limited analytical usability
- Difficulty in generating predictive insights

This project addresses these issues by designing a normalized database structure and building an analytical pipeline that supports both descriptive and predictive business decision-making.

## Objectives

- Normalize a denormalized retail dataset into a 3NF relational database
- Establish Python-to-MySQL connectivity securely using `.env`
- Perform SQL-based business analysis across categories, regions, and customer segments
- Build business intelligence visualizations for trend and performance analysis
- Develop a baseline monthly sales forecasting model using Prophet
- Improve forecast accuracy through feature and parameter tuning
- Generate category-level forecasts and business recommendations

## Dataset

The project uses a retail superstore-style dataset stored in `projectstore.csv`.

### Dataset characteristics
- Approx. **209,874 transaction records**
- **21 columns**
- Time period: **2014 to 2018**
- Covers:
  - Product categories: Technology, Furniture, Office Supplies
  - Customer segments: Consumer, Corporate, Home Office
  - Regions: West, East, Central, South

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Database | MySQL 8.x | Normalized relational storage |
| Connectivity | pymysql, python-dotenv | Secure DB access |
| Data Processing | pandas, numpy | Cleaning, transformation, analysis |
| Visualization | matplotlib, seaborn | BI charts and dashboards |
| Forecasting | Prophet | Time-series forecasting |
| Evaluation | scikit-learn | MAE, RMSE, MAPE |
| Environment | Jupyter Notebook | Development and experimentation |

## Database Design

The flat retail dataset was normalized into a **five-table relational schema** in Third Normal Form.

Typical entities include:
- Customer
- Location
- Product
- Order
- OrderItem

This design improves:
- Data integrity
- Query efficiency
- Scalability of analysis
- Maintainability of the data pipeline

## Project Workflow

### 1. Data Ingestion and Normalization
- Load the CSV using pandas
- Split the denormalized table into entity-wise DataFrames
- Push normalized tables into MySQL

### 2. Secure Database Connection
- Use `pymysql` for connection
- Load credentials from `.env`
- Keep `.env` excluded through `.gitignore`

### 3. SQL Querying and Aggregation
- Use JOINs and grouped aggregations
- Generate category, region, segment, and monthly summaries

### 4. Business Intelligence Analysis
- Heatmaps for regional and segment performance
- Time-series plots for monthly sales and profit
- Comparative analysis of categories and sub-categories

### 5. Forecasting
- Build baseline monthly sales forecasting model using Prophet
- Forecast category-wise sales trends
- Evaluate on train-test split

### 6. Model Improvement
- Apply log transformation
- Tune seasonality settings
- Adjust changepoint prior scale
- Re-evaluate with error metrics

## Key Findings

### Business Insights
- **Technology** emerged as the strongest profit-driving category
- **Furniture** showed significant margin erosion despite high sales
- The **West** region contributed the highest share of total sales
- The **Consumer** segment generated the highest sales volume
- Clear **Q4 seasonality** was observed across the dataset

### Forecasting Insights
- Baseline Prophet model MAPE: **40.61**
- Improved Prophet model MAPE: **20.96**
- Significant accuracy improvement achieved through:
  - log transformation
  - explicit yearly seasonality
  - changepoint sensitivity tuning

## Reproducibility

This project was designed to be reproducible in a Jupyter Notebook environment with documented Python package versions and a clearly defined database workflow.

## Future Improvements

Possible extensions of this project include:

- Sub-category level forecasting
- Inclusion of external regressors like promotions or macroeconomic indicators
- Cloud deployment using AWS RDS / EC2 / S3
- Interactive dashboards with Streamlit or Plotly Dash
- Customer lifetime value and churn analysis
- Market basket analysis for cross-sell recommendations

## Author

**Abhinav Kaushal**  
MCA Dissertation Project  
Guru Nanak Institute of Management

## License

This repository is intended for academic and portfolio purposes. Add a license if you want others to reuse the code.
