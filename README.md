# Machine Learning Project Collection

### (Using Machine Learning)

*Machine Learning – Project Based Learning (PBL)*

A Machine Learning project collection focused on solving four real-world classification problems using Python and Machine Learning algorithms. The projects cover healthcare, smart agriculture, customer retention, and e-commerce logistics.

---

## Academic Information

| ***Field*** | ***Details*** |
| :--- | :--- |
| University | Brainware University |
| Course | BCA (MAWT) |
| Student Name | Sayantan Saha |
| Student Code | BWU/BCM/24/013 |
| Subject | Machine Learning |
| Project Type | Project Based Learning (PBL) |
| Project Topic | Machine Learning-Based Prediction System |

---

## Project Overview

This project consists of four independent Machine Learning applications developed using Python and Scikit-learn.

Each project follows a structured Machine Learning workflow involving dataset acquisition, data exploration, preprocessing, model training, prediction, and performance evaluation.

The collection includes the following prediction systems:

1. **Diabetes Disease Risk Prediction**
2. **Irrigation Need Prediction**
3. **Customer Churn Risk Prediction**
4. **Delivery Delay Prediction**

The primary objective is to understand how Machine Learning algorithms can analyze structured datasets, identify patterns, and generate predictions for different real-world problems.

---

## Objectives

- Understand practical applications of Machine Learning.
- Analyze and explore different datasets.
- Perform data cleaning and preprocessing.
- Handle missing and invalid values.
- Apply feature engineering and feature encoding.
- Train multiple Machine Learning classification algorithms.
- Evaluate model performance using different evaluation metrics.
- Visualize model performance and important features.
- Develop interactive prediction interfaces.
- Generate predictions using trained Machine Learning models.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- KaggleHub
- Jupyter Notebook / Kaggle Notebook
- IPyWidgets
- IPython
- Joblib

---

## 1. Diabetes Disease Risk Prediction

### Project Overview

A Machine Learning project focused on predicting the likelihood of diabetes using patient health parameters and multiple classification algorithms.

The system analyzes patient medical information and predicts the diabetes outcome based on the trained model.

### Dataset

*Pima Indians Diabetes Database*

Source: [Kaggle – Pima Indians Diabetes Database](https://www.kaggle.com/datasets/sandipkolay/pimadb)

The dataset contains 768 patient records and 9 columns, including 8 input features and one target variable (`Outcome`).

### Dataset Features

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age
- Outcome (Target Variable)

### Data Preprocessing

- Removal of duplicate records.
- Handling invalid zero measurement values.
- Median-based missing-value imputation.
- Feature scaling using StandardScaler.
- Stratified training and testing split (80:20).

### Machine Learning Algorithms

**1. Logistic Regression**

- Maximum iterations: 1000
- StandardScaler for feature scaling.
- Median-based missing-value imputation.

**2. Random Forest Classifier**

- 200 decision trees.
- Balanced class weights.
- Random state: 42.

**3. Decision Tree Classifier**

- Balanced class weights.
- Random state: 42.

### Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Classification Report
- Confusion Matrix
- ROC Curve

The best-performing model is selected based on ROC-AUC score.

### Interactive Prediction System

The project includes an interactive prediction interface using IPyWidgets.

Users can enter patient health information and obtain a model-generated diabetes prediction with an estimated probability.

### Model Saving

The selected model pipeline is saved using Joblib.

*Saved Model:* `diabetes_prediction_model.pkl`

---

## 2. Irrigation Need Prediction

### Project Overview

A Machine Learning project focused on predicting irrigation requirements using agricultural data.

The system analyzes input features and predicts whether irrigation is required based on the `Irrigation_Need` target variable.

### Dataset

The notebook searches the Kaggle input directory for:

- `train.csv`
- `test.csv` (optional)

*Target Variable:* `Irrigation_Need`

### Data Preprocessing

- Dataset loading and exploration.
- Separation of input features and target variable.
- Removal of the `id` column when present.
- Identification of numerical and categorical features.
- Stratified training and validation split (80:20).
- Categorical feature encoding using OrdinalEncoder.
- Handling previously unseen categorical values.

### Machine Learning Algorithm

**Histogram-Based Gradient Boosting Classifier**

- Maximum iterations: 250
- Learning rate: 0.08
- Balanced class weights.
- Random state: 42.

### Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report

### Interactive Prediction System

The project includes an interactive IPyWidgets interface.

Users can enter agricultural feature values and obtain a prediction regarding irrigation requirements.

### Submission File

When a test dataset is available, the notebook generates:

*Generated File:* `submission.csv`

---

## 3. Customer Churn Risk Prediction

### Project Overview

Customer churn refers to customers discontinuing or unsubscribing from a service.

This Machine Learning project predicts the likelihood of customer churn by analyzing customer information, subscription details, and service-related parameters.

The system also provides basic retention suggestions based on customer information.

### Dataset

*Telco Customer Churn Dataset*

Source: [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The dataset is downloaded using KaggleHub. A synthetic fallback dataset is generated if the download is unavailable.

### Data Preprocessing

- Dataset loading and exploration.
- Separation of numerical and categorical features.
- Median imputation for numerical features.
- StandardScaler for numerical feature scaling.
- Most-frequent imputation for categorical features.
- OneHotEncoder for categorical feature encoding.
- Training and testing data preparation.

### Machine Learning Algorithm

**Random Forest Classifier**

- Number of estimators: 200
- Maximum depth: 10
- Balanced class weights.
- Random state: 42.

### Model Evaluation

The model is evaluated using:

- Classification Report
- ROC-AUC Score
- PR-AUC Score
- Confusion Matrix
- Feature Importance

The project also visualizes the eight most important features.

### Interactive Churn Prediction System

The interactive interface allows users to enter customer information, including:

- Tenure
- Monthly Charges
- Total Charges
- Contract Type
- Internet Service
- Tech Support
- Online Security
- Paperless Billing
- Payment Method

The system calculates the estimated churn probability and displays a risk status based on the selected threshold.

### Retention Suggestions

The system provides rule-based suggestions to help identify possible customer retention actions.

---

## 4. Delivery Delay Prediction

### Project Overview

This Machine Learning project focuses on predicting whether an e-commerce order is likely to arrive late.

The system analyzes shipment information, customer details, and product-related parameters to estimate delivery delay risk.

### Dataset

*E-Commerce Shipping Data*

Source: [Kaggle – E-Commerce Shipping Data](https://www.kaggle.com/datasets/prachi13/e-commerce-shipping-data)

The dataset is downloaded using KaggleHub. A synthetic fallback dataset is generated if the download is unavailable.

### Dataset Features

- Warehouse Block
- Mode of Shipment
- Customer Care Calls
- Customer Rating
- Cost of the Product
- Prior Purchases
- Product Importance
- Gender
- Discount Offered
- Weight in Grams

*Target Variable:* `Reached.on.Time_Y.N`

The target variable represents whether the delivery reached on time or was delayed.

### Data Preprocessing

- Removal of duplicate records.
- Removal of ID column when present.
- Numerical and categorical feature identification.
- Stratified training and testing split (80:20).
- Median imputation for numerical features.
- StandardScaler for numerical feature scaling.
- Most-frequent imputation for categorical features.
- OneHotEncoder for categorical feature encoding.

### Machine Learning Algorithm

**Random Forest Classifier**

- Number of estimators: 200
- Maximum depth: 12
- Balanced class weights.
- Random state: 42.

### Model Evaluation

The model is evaluated using:

- Classification Report
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- PR-AUC Score
- Confusion Matrix

### Interactive Delivery Prediction System

The interactive interface allows users to enter shipment and product information.

The system calculates the estimated delivery delay probability and displays whether the order crosses the selected delay-risk threshold.

---

## Machine Learning Algorithms Summary

| ***Project*** | ***Algorithm*** |
| :--- | :--- |
| Diabetes Prediction | Logistic Regression, Random Forest, Decision Tree |
| Irrigation Prediction | Histogram-Based Gradient Boosting |
| Customer Churn Prediction | Random Forest Classifier |
| Delivery Delay Prediction | Random Forest Classifier |

---

## Model Evaluation Metrics

The projects use different evaluation metrics to analyze classification performance.

| ***Metric*** | ***Purpose*** |
| :--- | :--- |
| Accuracy | Measures the proportion of correct predictions. |
| Precision | Measures the correctness of positive predictions. |
| Recall | Measures how many actual positive cases are identified. |
| F1-Score | Balances Precision and Recall. |
| ROC-AUC | Measures the ability to distinguish between classes. |
| PR-AUC | Evaluates the Precision-Recall trade-off. |
| Confusion Matrix | Displays correct and incorrect predictions. |
| Feature Importance | Identifies influential input features in supported models. |

### Model Performance

The notebook does not contain saved evaluation outputs for all four projects. Therefore, numerical performance scores are not included here.

The actual evaluation results can be generated by executing the notebook.

---

## Project Workflow

1. Dataset acquisition and loading.
2. Data exploration and visualization.
3. Data cleaning and preprocessing.
4. Handling missing and invalid values.
5. Feature selection and preparation.
6. Numerical feature scaling.
7. Categorical feature encoding.
8. Training and testing or validation split.
9. Machine Learning model training.
10. Model prediction.
11. Performance evaluation.
12. Confusion matrix and visualization.
13. Interactive prediction using IPyWidgets.
14. Saving trained models or prediction files where implemented.

---

## How to Run

1. Clone or download this repository.
2. Open `pbl-ml.ipynb` using Kaggle Notebook, Google Colab, or Jupyter Notebook.
3. Install the required dependencies.
4. Attach the required Kaggle datasets or configure KaggleHub access.
5. Execute the notebook cells sequentially.
6. Review the model evaluation results and visualizations.
7. Use the interactive prediction interfaces in a compatible Jupyter environment.

### Install Required Dependencies

```bash
pip install numpy pandas scikit-learn matplotlib seaborn kagglehub ipywidgets joblib
```

### Dataset Requirements

- Diabetes Prediction: Pima Indians Diabetes Dataset.
- Irrigation Prediction: `train.csv` and optionally `test.csv`.
- Customer Churn Prediction: Telco Customer Churn Dataset.
- Delivery Delay Prediction: E-Commerce Shipping Dataset.

---

## Repository Contents

```text
PBL-Machine-Learning/
│
├── pbl-ml.ipynb
│
└── README.md
```

---

## Important Notes

- All four projects are independent Machine Learning experiments contained in one notebook.
- The interactive prediction interfaces require a compatible Jupyter environment.
- Customer Churn and Delivery Delay workflows use synthetic fallback data when KaggleHub downloads fail. Results from fallback data should not be presented as results from the original datasets.
- The irrigation project requires the appropriate CSV files in the notebook input directory.
- Diabetes predictions are for educational purposes and do not replace professional medical diagnosis.
- Predictions generated by the other projects are also educational demonstrations and should not be treated as guaranteed real-world decisions.

---

**Developed by:** Sayantan Saha  
**Student Code:** BWU/BCM/24/013  
**Course:** BCA (MAWT)  
**University:** Brainware University  

*Machine Learning – Project Based Learning (PBL)*
