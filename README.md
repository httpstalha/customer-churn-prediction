# 📉 Customer Churn Prediction

A machine learning project to predict whether a telecom customer will churn (leave the service) based on their usage patterns and account information.

---

## 📌 Project Overview

Customer churn is a major problem for telecom companies. This project uses the **Telco Customer Churn dataset** from Kaggle to build classification models that can predict churn before it happens — helping businesses retain customers proactively.

---

## 📂 Dataset

- **Source:** [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Rows:** 7,043 customers
- **Columns:** 21 features
- **Target:** `Churn` (Yes / No)

### Key Features:
| Feature | Description |
|--------|-------------|
| `tenure` | Number of months the customer has stayed |
| `MonthlyCharges` | Monthly billing amount |
| `Contract` | Type of contract (Month-to-month, One year, Two year) |
| `InternetService` | Type of internet service |
| `PaymentMethod` | Payment method used |
| `Churn` | Whether the customer churned (Target) |

---

## 🛠️ Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## 🤖 Models Used

| Model | Accuracy |
|-------|----------|
| Logistic Regression | - |
| Random Forest | - |
| Decision Tree | **72.6%** |

---

## 📊 Project Workflow

1. **Data Loading** — Loaded dataset using KaggleHub
2. **Data Understanding** — Checked shape, dtypes, columns
3. **Exploratory Data Analysis (EDA)** — Visualized patterns and distributions
4. **Data Preprocessing** — Handled missing values, encoded categorical features
5. **Model Training** — Trained multiple classification models
6. **Evaluation** — Compared model accuracies

---

## 🚀 How to Run

1. Open the notebook in Google Colab
2. Make sure Kaggle API is set up
3. Run all cells sequentially

```bash
# Clone this repo
git clone https://github.com/httpstalha/customer-churn-prediction.git
```

---

## 👤 Author

**M Talha Mazhar**  
GitHub: [@httpstalha](https://github.com/httpstalha)
