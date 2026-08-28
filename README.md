# Customer Churn Prediction

## Overview
This project aims to identify key drivers of customer churn and build a predictive model to accurately classify customers likely to churn in the near future. By leveraging machine learning techniques, the model helps businesses proactively identify at-risk customers and implement targeted retention strategies.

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

- **Train-Test Split:** [Add your split ratio, e.g., 80-20]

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
| **Precision** | [Add your precision score] |
| **F1-Score** | [Add your F1-score] |
| **ROC-AUC** | [Add your ROC-AUC score] |
| **Accuracy** | [Add your accuracy score] |

### Key Findings
- [Add major insight 1]
- [Add major insight 2]
- [Add major insight 3]
- Identified high-risk customer segments for targeted interventions

---

## Business Impact
- **Identified at-risk customers** – The model achieves 88.8% recall, successfully identifying 88.8% of customers likely to churn
- **Improved retention efforts** – Enables proactive customer engagement for high-risk segments
- **Cost savings** – Reduces acquisition costs by focusing on retention of existing customers
- **Data-driven decisions** – Provides actionable insights for customer retention strategies

---

## Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/prabha0311/Customer-churn-prediction.git
   cd Customer-churn-prediction
   ```

2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

### Running the Model

1. **Data Preparation:**
   - Place your dataset in the `data/` directory
   - Update the file path in the notebook if needed

2. **Training the Model:**
   ```bash
   jupyter notebook
   ```
   Open the notebooks in the following order:
   - `01_data_cleaning.ipynb` – Clean and prepare data
   - `02_eda.ipynb` – Explore data patterns
   - `03_feature_engineering.ipynb` – Create and select features
   - `04_model_training.ipynb` – Train and evaluate models

3. **Making Predictions:**
   ```python
   from pickle import load
   model = load(open('models/churn_model.pkl', 'rb'))
   predictions = model.predict(new_data)
   ```

---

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
```

---

## Model Files
- `models/churn_model.pkl` – Trained classification model
- `models/scaler.pkl` – Feature scaler for preprocessing
- `models/feature_selector.pkl` – Selected features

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

## License
[Add your license type, e.g., MIT, GPL, Apache 2.0, or "No License"]

---

## Contributing
Contributions are welcome! Please feel free to fork this repository and submit pull requests.

---

## Acknowledgments
- Thank you to the data science community for inspiration and resources
- [Add any other acknowledgments]

---

**Last Updated:** August 2026
