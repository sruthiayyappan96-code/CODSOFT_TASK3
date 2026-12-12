# 📉 CODSOFT Task 3: Customer Churn Prediction

Machine learning project completed as part of my **CODSOFT Machine Learning Internship**.

## 🎯 Objective
Predict whether a bank customer will **leave (churn)** or **stay**, using customer demographics and account behaviour, so the business can act before losing the customer.

## 📊 Dataset
- `Churn_Modelling.csv` (Kaggle), 10,000 customers
- Features: CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary
- Target: `Exited` (1 = churned, 0 = stayed)
- About 20% of customers churned (imbalanced data)

## 🧠 Approach
1. Explore the data with count plots, histograms, box plots and a correlation heatmap
2. Drop ID columns (`RowNumber`, `CustomerId`, `Surname`)
3. Convert `Gender` and `Geography` to numbers (one-hot encoding)
4. Split 80% training and 20% test (stratified)
5. Scale the features for Logistic Regression
6. Train three models, using class weights to handle the imbalance
7. Compare them with accuracy, precision, recall, F1-score, ROC-AUC, confusion matrices and ROC curves
8. Check feature importance

## 🤖 Models Used
| Model | Accuracy | Recall (Churn) | F1 (Churn) | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | ~0.71 | ~0.70 | ~0.50 | ~0.78 |
| Random Forest | ~0.81 | ~0.74 | ~0.61 | ~0.86 |
| Gradient Boosting | ~0.80 | ~0.76 | ~0.61 | ~0.87 |

*(Update these numbers with the results from your own notebook.)*

## 🔍 Key Findings
- Age and Number of Products are the strongest drivers of churn
- Customers in Germany and inactive members churn more
- Tree-based models (Random Forest, Gradient Boosting) clearly beat Logistic Regression

## 🛠️ Tools & Libraries
Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter Notebook

## 📁 Files
```
CODSOFT_TASK3/
├── Customer Churn Prediction.ipynb
├── Churn_Modelling.csv
└── README.md
```

## ▶️ How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```
Open `Customer Churn Prediction.ipynb` and choose **Kernel → Restart & Run All**.

## 👤 Author
**Sruthi**
GitHub: [sruthiayyappan96-code](https://github.com/sruthiayyappan96-code)
