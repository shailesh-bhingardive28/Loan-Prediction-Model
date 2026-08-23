# Loan Approval Prediction using Machine Learning

## Project Overview

This project uses Machine Learning to predict whether a loan application is likely to be approved or rejected based on applicant information.

The project includes data collection, data preprocessing, exploratory data analysis, data visualization, model training, and model evaluation.

## Objective

The main objective of this project is to build a Machine Learning classification model that can predict loan approval status using applicant-related information such as income, education, credit history, loan amount, and property area.

## Dataset

The dataset contains **614 records and 13 columns** before preprocessing.

### Features

* Loan_ID
* Gender
* Married
* Dependents
* Education
* Self_Employed
* ApplicantIncome
* CoapplicantIncome
* LoanAmount
* Loan_Amount_Term
* Credit_History
* Property_Area
* Loan_Status

`Loan_Status` is the target variable.

* `Y` → Loan Approved
* `N` → Loan Rejected

The dataset contains missing values, which are handled during preprocessing.

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Data Preprocessing

The following preprocessing steps are performed:

1. Load the dataset using Pandas.
2. Check the shape and statistical information of the dataset.
3. Identify missing values.
4. Remove rows containing missing values.
5. Convert `Loan_Status` from categorical values (`Y`, `N`) to numerical values (`1`, `0`).
6. Convert `Dependents` value `3+` into `4`.
7. Prepare the data for Machine Learning.

After removing missing values, the dataset contains **480 rows**.

## Exploratory Data Analysis

The project includes data visualizations to understand relationships between different features and loan approval status.

### Visualizations

* Education vs Loan Status
* Loan Status Distribution
* Credit History vs Loan Status
* Property Area vs Loan Status
* Applicant Income Distribution
* Applicant Income vs Loan Amount
* Correlation Heatmap

For example, the project uses a count plot to analyze Education against Loan Status.

## Machine Learning Model

### Support Vector Machine (SVM)

The project uses a **Support Vector Machine (SVM)** classification model for predicting loan approval.

Scikit-learn's SVM implementation is used for model training.

## Model Evaluation

The model is evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report
* Precision
* Recall
* F1-Score

### Model Accuracy

The final accuracy is calculated on the test dataset using the `accuracy_score` metric.

> **Model Accuracy: Add your actual accuracy here after running the model.**

For example:

```text
Model Accuracy: 83.33%
```

The accuracy should be updated with the actual result produced by the notebook.

## Confusion Matrix

A confusion matrix is used to understand the model's correct and incorrect predictions.

It helps identify:

* True Positive
* True Negative
* False Positive
* False Negative

## Project Structure

```text
Loan-Prediction-Model/
│
├── Loan_Prediction_Model.ipynb
├── dataset.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Loan-Prediction-Model.git
```

### 2. Open the project folder

```bash
cd Loan-Prediction-Model
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Open the Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```text
Loan_Prediction_Model.ipynb
```

### 5. Run the notebook

Run the cells in order to perform data preprocessing, visualization, model training, and evaluation.

## Requirements

The required Python libraries are listed in `requirements.txt`.

```text
numpy
pandas
seaborn
matplotlib
scikit-learn
```

## Future Improvements

The project can be further improved by:

* Comparing multiple Machine Learning algorithms.
* Performing hyperparameter tuning.
* Using better missing-value imputation techniques.
* Adding more evaluation metrics.
* Improving feature engineering.
* Deploying the model as a web application.
* Creating an interactive loan prediction interface.

## Author

**Shailesh Bhingardive**

GitHub: `https://github.com/shailesh-bhingardive28/Loan-Prediction-Model.git`

LinkedIn: `www.linkedin.com/in/shailesh-bhingardive-4869a9225`

---

⭐ If you found this project useful, consider giving the repository a star.
