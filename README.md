
# RetailPulse | Predictive Customer Intelligence

An end-to-end data science project for retail customer behaviour analysis, customer inactivity prediction and data-driven retention strategies.

## Project Overview

RetailPulse uses real-world e-commerce transaction data to identify customers at risk of becoming inactive within the next 60 days.

The project combines exploratory data analysis, RFM feature engineering, supervised machine learning and temporal model evaluation.

## Dataset

- Source: [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online-retail)
- Original records: 541,909
- Cleaned records: 392,692
- Unique customers: 4,338
- Total orders: 18,532
- Period: December 2010 – December 2011
- License: CC BY 4.0

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Data Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Anomaly Investigation
5. RFM Feature Engineering
6. Temporal Train-Test Splitting
7. Machine Learning
8. Model Evaluation
9. Customer Risk Segmentation

## Key Business Findings

| Metric | Result |
|---|---:|
| Gross recorded purchase value | £8,887,208.89 |
| Net recorded sales | £8,278,519.42 |
| Average gross order value | £479.56 |
| Unique customers | 4,338 |
| Total orders | 18,532 |

Two unusually large cancelled purchases were investigated, revealing an overstatement of £245,653.20 in the initial purchase-value analysis.

## Machine Learning Methodology

Customer-level features were generated using RFM analysis:

- Recency: Time since the last purchase
- Frequency: Number of distinct orders
- Monetary: Historical purchase value

A 90-day observation window and a 60-day prediction window were used to construct customer profiles and inactivity labels.

The models were trained on 1,959 customer profiles and evaluated on 1,923 customer profiles from a later period.

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 62.71% | 63.65% |
| Precision | 55.85% | 56.60% |
| Recall | 72.81% | 74.47% |
| F1 Score | 0.6321 | 0.6432 |
| ROC-AUC | 0.6899 | 0.7039 |
| Average Precision | 0.6025 | 0.6084 |

The training-majority baseline achieved 43.99% test accuracy.

Random Forest achieved slightly stronger performance across all six evaluation metrics.

## Customer Risk Segmentation

| Risk Level | Customers | Observed Inactivity Rate |
|---|---:|---:|
| Low | 357 | 12.89% |
| Medium | 769 | 41.74% |
| High | 797 | 60.10% |

High-risk customers exhibited approximately 4.66 times the observed inactivity rate of low-risk customers.

## Business Applications

- Targeted customer retention campaigns
- High-value customer prioritisation
- Customer purchasing behaviour analysis
- Sales trend analysis
- Data-driven marketing decisions

## How to Run

1. Download RetailPulse.ipynb.
2. Download the dataset from the UCI repository.
3. Open the notebook in Google Colab.
4. Upload the extracted Excel dataset.
5. Update the dataset file path.
6. Run the notebook cells sequentially.

## Limitations

- Churn represents 60-day inactivity, not permanent customer loss.
- Transactions with missing customer identifiers were excluded.
- RFM features do not fully account for returned purchases.
- Risk thresholds are manually defined.
- Probability calibration has not been verified.
- Further independent temporal validation is required.

## Future Scope

- Advanced behavioural feature engineering
- Hyperparameter optimisation
- SQL-based business analytics
- Interactive Streamlit dashboard
- Model deployment and monitoring

## Author

**Neha Sandhra L Rajan**

Integrated MSc Data Science  
Amrita Vishwa Vidyapeetham

GitHub: [nehasandhra0702](https://github.com/nehasandhra0702)
