# Telecom Customer Churn Prediction & Retention Strategy

A machine learning project focused on predicting customer churn and developing a data-driven retention strategy for a telecommunications company.

## Project Overview

Customer churn is a major challenge for telecommunications companies. Identifying customers who are likely to leave allows businesses to take preventive action and improve customer retention.

This project analyzes a dataset of **100,000 customers** from Company A to identify churn patterns, build predictive models, and propose a targeted retention campaign.

The objective is not only to predict which customers may leave, but also to identify which customers should be prioritized for retention offers.

## Business Objective

The project addresses the following question:

**Which customers are most likely to leave in the next 30–60 days, and which customers are worth targeting with a retention offer?**

The analysis aims to:
- Identify the main factors associated with customer churn.
- Explore customer behavior, handset age, and tenure patterns.
- Build and compare machine learning classification models.
- Rank customers according to their predicted churn risk.
- Propose a practical retention strategy.

## Dataset

The project uses the GCI World 2026 September Company A dataset, consisting of two files:

- `Client.csv`
- `Record.csv`

The dataset contains 100,000 customers and approximately 100 variables.

**Note:** The original CSV files are not included in this repository because of file-size limitations. The notebook requires access to these files to reproduce the analysis. Please ensure you have authorized access to the dataset.

## Methodology

### 1. Data Cleaning and Preparation
- Corrected 133 impossible negative handset-age values.
- Handled missing demographic and customer information.
- Preserved missing values as informative categories where appropriate.
- Removed the customer ID from predictive features.
- Prepared the data for model training and evaluation.

### 2. Exploratory Data Analysis (EDA)

The analysis explored relationships between churn and:
- Handset age.
- Customer tenure.
- Handset upgrades.
- Changes in customer usage.
- Missing customer information.

Key observations included:
- Churn increased significantly when handset age reached approximately 300 days.
- A major churn spike appeared around months 11–13 of customer tenure.
- Customers experiencing declining usage showed warning signs before leaving.
- Long-tenure customers with upgraded handsets had lower observed churn rates. This is an association, not proof of causation.

### 3. Feature Engineering

Additional features were created to capture customer behavior and improve model performance, including:
- Handset age-to-tenure ratio.
- Handset upgrade indicator.
- Tenure groups.
- Missing-information indicators.

### 4. Machine Learning Models

Three classification models were trained and compared:

| Model | ROC-AUC | Accuracy |
|---|---:|---:|
| Logistic Regression | 0.660 | 61.7% |
| Random Forest | 0.672 | 62.0% |
| Gradient Boosting (HistGradientBoosting) | **0.690** | **63.3%** |

Gradient Boosting achieved the best ROC-AUC score and was selected as the final model.

Additional test-set metrics:
- Precision: 62.6%
- Recall: 64.5%
- F1-score: 0.636

The evaluation used an 80/20 train-test split, with 20,000 customers in the test set.

## Key Results

The final model identified a high-risk customer segment:

- **78.8%** of customers in the highest-risk 10% actually churned.
- This segment represented approximately 1.59 times the churn rate of a random 10% of customers.
- Targeting this group reached 15.9% of all customers who churned, using 10% of customer contacts.

These results demonstrate how predictive modeling can help prioritize retention efforts.

## Business Recommendation

The proposed strategy is to:

1. Score customers monthly using the churn prediction model.
2. Rank customers by predicted churn risk multiplied by monthly revenue.
3. Target the highest-priority 10% with relevant retention offers.
4. Test the strategy through an A/B pilot before scaling.

Under the financial assumptions presented in the project, the proposed campaign estimates a net benefit of **$10,100 per 10,000 customers per campaign**.

This is a scenario-based estimate, not a measured business outcome. A pilot is required to validate the actual savings and customer response.

## Repository Contents

- `SarahNadaChadli.ipynb` — Jupyter Notebook containing data preparation, exploratory analysis, feature engineering, model training, and evaluation.
- `Telecom_Churn_Retention_Proposal.pdf` — Project presentation summarizing the findings, model results, and business recommendations.
- `data/` — Dataset instructions. Original CSV files are not included because of file-size limitations.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Future Improvements

- Validate the retention strategy through an A/B test.
- Incorporate billing and customer complaint information.
- Improve predictive performance through additional feature engineering and model tuning.
- Retrain the model regularly as customer behavior changes.

## Author

**Sarah Nada Chadli**

GCI World 2026 September — Final Assignment

---

*This project demonstrates the application of data analysis and machine learning to a real-world business problem, connecting predictive insights with actionable customer retention recommendations.*
