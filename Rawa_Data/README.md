# Loan Prediction Dataset

## Overview

The `Rawa_Data` directory contains the dataset used in the Loan Prediction project. This dataset includes applicant-related information such as demographic details, income, education, credit history, loan amount, and property location.

The dataset serves as the primary source of data for analyzing loan application patterns and developing a Machine Learning model to predict loan approval status.

## Dataset Information

| Attribute | Details |
|---|---|
| Dataset Name | Loan Prediction Dataset |
| File Name | `Loan.csv` |
| File Format | CSV (Comma-Separated Values) |
| Data Type | Structured Data |
| Target Variable | `Loan_Status` |
| Problem Type | Binary Classification |

## Dataset Features

The dataset consists of the following attributes:

| Feature | Description |
|---|---|
| `Loan_ID` | Unique identifier assigned to each loan application. |
| `Gender` | Gender of the loan applicant. |
| `Married` | Marital status of the applicant. |
| `Dependents` | Number of dependents of the applicant. |
| `Education` | Education qualification of the applicant. |
| `Self_Employed` | Indicates whether the applicant is self-employed. |
| `ApplicantIncome` | Income of the primary applicant. |
| `CoapplicantIncome` | Income of the co-applicant. |
| `LoanAmount` | Amount of loan requested by the applicant. |
| `Loan_Amount_Term` | Loan repayment duration in months. |
| `Credit_History` | Credit history status of the applicant. |
| `Property_Area` | Location category of the applicant's property. |
| `Loan_Status` | Indicates whether the loan application was approved or rejected. |

## Target Variable

The target feature for this project is `Loan_Status`, which represents the final decision on a loan application.

| Value | Meaning |
|---|---|
| `Y` | Loan Approved |
| `N` | Loan Rejected |

The target variable is used to develop a supervised Machine Learning classification model.

## Data Preprocessing

Before using the dataset for model development, the following preprocessing activities may be performed:

- **Missing Value Treatment:** Identify and handle missing or null values.
- **Duplicate Check:** Check for duplicate records.
- **Categorical Encoding:** Convert categorical features into numerical representations.
- **Outlier Detection:** Identify and handle potential outliers in numerical features.
- **Feature Preparation:** Separate independent variables and the target variable.
- **Data Validation:** Verify data consistency and suitability for model training.

## Dataset Purpose

The dataset is intended to support the following objectives:

- Perform Exploratory Data Analysis (EDA).
- Understand the factors influencing loan approval decisions.
- Analyze relationships between applicant characteristics and loan status.
- Identify relevant features for predictive modeling.
- Develop a Machine Learning model for loan approval prediction.

## Dataset Usage

The dataset is loaded into the Python environment using the Pandas library.

```python
import pandas as pd

# Load the dataset
df = pd.read_csv("../Rawa_Data/Loan.csv")

# Display the first five records
df.head()
```

The loaded data is then used for data exploration, visualization, preprocessing, and Machine Learning model development.

## Directory Structure

```text
Rawa_Data/
│
├── Loan.csv
└── README.md
```

## Conclusion

The Loan Prediction Dataset provides the foundation for this project by offering relevant applicant information and historical loan approval outcomes. It enables data analysis and the development of a classification model to predict loan application status.

This dataset is an essential component of the overall Loan Prediction project.
