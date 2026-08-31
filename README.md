# Customer Churn Prediction

## Overview
The problem is to identify the key drivers of Customer Churn and to build a predictive model that can accurately classify customers who are likely to churn in the near future. Early identification of such customers can help in timely intervention and retention strategies. 


In this project we aim to achieve the following:
To build a model that effectively captures customers who are likely to churn.
Increase the Tenure of customers and reduce churn.
Identify segments of customers with low value and upscale them using marketing services.
Build various models and identify the best model that is robust and encapsulates high number of customers who churn.


## Table of Contents
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Methodology](#methodology)
- [Results](#results)
- [Business Impact](#business-impact)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)

---

## Dataset
- **Size:** 11,260 customer records
- **Features:** Customer demographics, account information, service usage patterns
- **Target Variable:** Churn (binary: churned or retained)
- **Data Source:** [Customer Churn Data.xlsx](https://github.com/user-attachments/files/31556279/Customer.Churn.Data.xlsx)

- **Train-Test Split:**  80-20

---

## Tools & Technologies
- **Python** – Programming language
- **Pandas** – Data manipulation and cleaning
- **Scikit-learn** – Machine learning models and preprocessing
- **SQL** – Data querying and extraction
- **Tableau** – Data visualization and reporting
- **Jupyter Notebook** – Code development and documentation

---

## Methodology

### 1. Data Cleaning
- Handled missing values
- Removed duplicates
- Standardized data formats
- Addressed outliers

### 2. Exploratory Data Analysis (EDA)
- Analyzed feature distributions
- Identified correlations between features and churn
- Discovered key drivers of customer churn
- Generated visualizations for insights

### 3. Feature Engineering
- Created new features from existing data
- Selected most relevant features for modeling
- Scaled features for model compatibility
- Handled categorical variables

### 4. Classification Modeling
- Tested multiple algorithms (Logistic Regression, Random Forest, Gradient Boosting, etc.)
- Performed hyperparameter tuning
- Used cross-validation to validate model performance
- Selected the best performing model

### 5. K-means Clustering
- Segmented customers into clusters
- Identified high-risk customer segments
- Enabled targeted retention strategies

---

## Results

### Model Performance
| Metric | Score |
|--------|-------|
| **Recall** | 88.8% |
| **Precision** |95%|
| **F1-Score** |89%|
| **ROC-AUC** | 90%|
| **Accuracy** |96% |

### Key Findings
Tenure serves to be the most important factor.
Complaints regarding services and less interaction results in Churn.
Customer retention differs with Account Segments.
Churn Patterns differs with Martial status of customers. 
Identified high-risk customer segments for targeted interventions

---

## Business Impact
- **Identified at-risk customers** – The model achieves 88.8% recall, successfully identifying 88.8% of customers likely to churn
- **Improved retention efforts** – Enables proactive customer engagement for high-risk segments
- **Cost savings** – Reduces acquisition costs by focusing on retention of existing customers
- **Data-driven decisions** – Provides actionable insights for customer retention strategies




## Project Structure
```
Customer-churn-prediction/
│
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
│
├── data/
│   ├── raw/                          # Raw, unprocessed data
│   │   └── customer_churn.csv
│   └── processed/                    # Cleaned data
│       └── churn_processed.csv
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb       # Data cleaning steps
│   ├── 02_eda.ipynb                 # Exploratory analysis
│   ├── 03_feature_engineering.ipynb # Feature creation
│   └── 04_model_training.ipynb      # Model training & evaluation
│
├── src/                             # Reusable Python scripts
│   ├── data_cleaning.py
│   ├── feature_engineering.py
│   └── model.py
│
├── models/
│   └── churn_model.pkl             # Trained model file
│
├── visualizations/                 # Charts and plots
│   ├── churn_distribution.png
│   └── feature_importance.png
│
└── reports/
    └── model_report.pdf            # Final analysis report

---

## Results & Visualizations
- Feature importance plots showing key churn drivers
- Confusion matrix for model evaluation
- ROC curve showing model discrimination ability
- Customer segment visualization from k-means clustering

---

## Author
**prabha0311**
- GitHub: [@prabha0311](https://github.com/prabha0311)
- Email: prabe.prabha@gmail.com

---

**Last Updated:** August 2026
