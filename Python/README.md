# Loan Prediction Model

## Project Overview
Loan Prediction Model is a Machine Learning project that predicts whether a loan application will be approved or rejected based on applicant details.

## Technologies Used
- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset
The project uses `Loan.csv`, containing applicant information such as:
- Gender
- Married
- Dependents
- Education
- Self Employed
- Applicant Income
- Coapplicant Income
- Loan Amount
- Loan Amount Term
- Credit History
- Property Area
- Loan Status

## Project Workflow
1. Import required libraries.
2. Load and understand the dataset.
3. Handle missing values.
4. Perform data preprocessing.
5. Encode categorical variables.
6. Split data into training and testing sets.
7. Train the SVM classifier.
8. Evaluate model performance.
9. Predict loan approval for new applicants.

## Machine Learning Algorithm
**Support Vector Machine (SVM)** with a linear kernel.

## Model Accuracy

| Dataset | Accuracy |
|---|---:|
| Training Accuracy | 79.86% |
| Testing Accuracy | 83.33% |

## Installation

Install the required libraries:

```bash
pip install pandas numpy seaborn matplotlib scikit-learn
```

## How to Run
1. Download or clone the project.
2. Keep `Loan.csv` in the project folder.
3. Open the Jupyter Notebook.
4. Run all cells.

## Conclusion
The Loan Prediction Model uses Machine Learning to predict loan approval based on applicant information. The SVM classifier achieved 83.33% accuracy on the test dataset.
