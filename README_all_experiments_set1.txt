# CLAI PRACTICAL EXAM - ALL 10 EXPERIMENTS
# Karnavati University | UIT | Even Semester Apr 2026
# ======================================================

## QUICK SETUP
pip install pandas numpy matplotlib seaborn scikit-learn scipy

## EXPERIMENT FILES & DATASETS
----------------------------------------------------------------------

EXP 1 | exp1_spam_email_exploration.py
  Task    : Data Exploration & Profiling
  Dataset : SMS Spam Collection Dataset
  Kaggle  : https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset
  File    : spam.csv
  Columns : v1 (label: spam/ham), v2 (text message)

----------------------------------------------------------------------

EXP 2 | exp2_telco_churn_preprocessing.py
  Task    : Preprocessing & Feature Scaling
  Dataset : Telco Customer Churn
  Kaggle  : https://www.kaggle.com/datasets/blastchar/telco-customer-churn
  File    : WA_Fn-UseC_-Telco-Customer-Churn.csv

----------------------------------------------------------------------

EXP 3 | exp3_student_linear_regression.py
  Task    : Linear Regression
  Dataset : Students Performance in Exams
  Kaggle  : https://www.kaggle.com/datasets/spscientist/students-performance-in-exams
  File    : StudentsPerformance.csv
  Target  : avg_score (auto-computed from math/reading/writing scores)

----------------------------------------------------------------------

EXP 4 | exp4_credit_risk_knn_dt.py
  Task    : k-NN & Decision Tree Classification
  Dataset : Credit Risk Dataset
  Kaggle  : https://www.kaggle.com/datasets/laotse/credit-risk-dataset
  File    : credit_risk_dataset.csv
  Target  : loan_status (0=no default, 1=default)

----------------------------------------------------------------------

EXP 5 | exp5_salary_kmeans.py
  Task    : k-Means Clustering
  Dataset : Data Science Job Salaries
  Kaggle  : https://www.kaggle.com/datasets/ruchi798/data-science-job-salaries
  File    : ds_salaries.csv

----------------------------------------------------------------------

EXP 6 | exp6_stroke_hierarchical.py
  Task    : Hierarchical Clustering + Dendrogram
  Dataset : Stroke Prediction Dataset
  Kaggle  : https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset
  File    : healthcare-dataset-stroke-data.csv

----------------------------------------------------------------------

EXP 7 | exp7_demand_mlp.py
  Task    : MLP Classification (Neural Network)
  Dataset : Store Item Demand Forecasting
  Kaggle  : https://www.kaggle.com/competitions/demand-forecasting-kernels-only
  File    : train.csv
  Note    : demand is auto-binned into Low/Medium/High classes

----------------------------------------------------------------------

EXP 8 | exp8_breast_cancer_optimization.py
  Task    : Optimizer Comparison & Regularization
  Dataset : Breast Cancer Wisconsin (Diagnostic)
  Kaggle  : https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data
  File    : data.csv
  Fallback: Uses sklearn.datasets.load_breast_cancer() if CSV not found

----------------------------------------------------------------------

EXP 9 | exp9_diabetes_hyperparameter.py
  Task    : Hyperparameter Tuning (GridSearch + RandomSearch)
  Dataset : Pima Indians Diabetes Database
  Kaggle  : https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
  File    : diabetes.csv
  Target  : Outcome (0=no diabetes, 1=diabetes)

----------------------------------------------------------------------

EXP 10 | exp10_credit_fraud_ensemble.py
  Task    : Ensemble Methods (RF, AdaBoost, GBM, Bagging, Voting)
  Dataset : Credit Card Fraud Detection
  Kaggle  : https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
  File    : creditcard.csv
  Note    : Auto-samples for speed if dataset > 50,000 rows

----------------------------------------------------------------------

## HOW TO RUN
1. Download the dataset CSV from Kaggle link above
2. Place the CSV in the same folder as the Python file
3. Run: python exp1_spam_email_exploration.py

## NOTES
- All codes handle missing values automatically
- All codes save plots as PNG files
- Codes work with ANY similar dataset - column names are auto-detected
- sklearn built-in datasets used as fallback for Exp 8
- Each code prints step-by-step output in terminal
