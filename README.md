# Loan Prediction Model

## Project Overview

The Loan Prediction Model is a Machine Learning-based project that predicts whether a loan application is likely to be approved or rejected based on the applicant's personal, financial, and credit-related information.

When a person applies for a loan, banks and financial institutions evaluate several factors, such as income, employment status, credit history, education, marital status, and property area before making a lending decision.

This project uses these applicant details as input and applies a trained Machine Learning model to predict the loan approval status.

The main purpose of this project is to demonstrate how Machine Learning can be used to support and automate the loan prediction process.

## How Does the Project Work?

The project follows a sequence of steps to generate loan approval predictions:

1. **Data Collection:** Loads the loan application dataset containing applicant details and previous loan approval records.
2. **Data Preprocessing:** Handles missing values and prepares the dataset for Machine Learning.
3. **Feature Encoding:** Converts categorical information into numerical values so the model can process it.
4. **Data Splitting:** Divides the dataset into training and testing sets.
5. **Model Training:** Trains a Support Vector Machine (SVM) classifier using historical loan application data.
6. **Model Evaluation:** Evaluates the trained model using training and testing accuracy.
7. **Loan Prediction:** Takes applicant information as input and predicts whether the loan is likely to be approved or rejected.

## Key Features

- Predicts loan approval status based on applicant information.
- Analyzes financial and personal details of applicants.
- Uses historical loan application data for model training.
- Performs data cleaning and preprocessing.
- Applies a Support Vector Machine classification algorithm.
- Provides predictions for new loan applications.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset Description

The project uses a loan application dataset containing information about applicants and their previous loan decisions.

| Feature | Description |
|---|---|
| Loan_ID | Unique loan application ID |
| Gender | Applicant's gender |
| Married | Marital status |
| Dependents | Number of dependents |
| Education | Education qualification |
| Self_Employed | Employment status |
| ApplicantIncome | Applicant's income |
| CoapplicantIncome | Co-applicant's income |
| LoanAmount | Requested loan amount |
| Loan_Amount_Term | Loan repayment duration |
| Credit_History | Credit history information |
| Property_Area | Applicant's property area |
| Loan_Status | Previous loan approval status |

**Target Variable:** Loan_Status

## Machine Learning Algorithm

**Support Vector Machine (SVM)**

The project uses the Support Vector Classifier (SVC) with a linear kernel to perform binary classification.

The model predicts two possible outcomes:

- **1:** Loan Approved
- **0:** Loan Rejected

## Model Performance

The model was evaluated using training and testing datasets.

| Evaluation | Accuracy |
|---|---:|
| Training Accuracy | 79.86% |
| Testing Accuracy | 83.33% |

## Project Structure

    Loan-Prediction-Model/
    |
    |-- Loan.csv
    |-- Loan_Prediction_Model.ipynb
    |-- README.md

## Installation

Install the required Python libraries:

    pip install pandas numpy matplotlib seaborn scikit-learn

## How to Run the Project

1. Download the project files.
2. Install the required Python libraries.
3. Place the Loan.csv dataset in the project directory.
4. Open the Jupyter Notebook.
5. Run all the cells sequentially.
6. Train the Machine Learning model.
7. Use the predictive system to generate loan approval predictions.

## Applications

- Understanding the loan approval prediction process.
- Analyzing applicant financial information.
- Demonstrating Machine Learning classification techniques.
- Supporting preliminary loan eligibility assessment.

## Future Improvements

- Improve prediction performance through hyperparameter tuning.
- Apply feature scaling and advanced data preprocessing.
- Evaluate the model using precision, recall, F1-score, and confusion matrix.
- Compare SVM with other Machine Learning algorithms.
- Develop an interactive web application using Streamlit or Flask.

## Conclusion

The Loan Prediction Model demonstrates how Machine Learning can be applied to predict loan approval outcomes using applicant information.

By using the Support Vector Machine algorithm, the project achieved 83.33% testing accuracy. It provides a practical understanding of data preprocessing, model training, classification, and prediction.

This project is developed for educational purposes and demonstrates a basic approach to loan approval prediction. Its predictions should not be treated as actual financial or lending decisions.

## Author

**Astha Pal**

Project Name: Loan Prediction Model

Domain: Machine Learning

Programming Language: Python
