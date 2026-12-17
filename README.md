# Bank Customer Churn Prediction Using Machine Learning

## 📌 Project Overview

Customer churn is a major challenge for businesses, particularly in the banking industry. When customers discontinue their relationship with a bank, it can affect customer retention, revenue, and long-term business growth.

This project investigates customer churn patterns and develops machine learning models to predict whether a bank customer is likely to leave.

Using Python and machine learning techniques, the project explores customer demographics, account characteristics, and behavioural patterns to identify factors associated with churn.

The primary goal is to compare different classification algorithms, evaluate their predictive performance, and understand which customer characteristics contribute to churn prediction.

## 🎯 Research Objectives

- Analyse customer characteristics associated with bank churn.
- Explore relationships between demographic and account-related variables and customer churn.
- Identify important features associated with customer churn.
- Develop machine learning models for churn prediction.
- Compare classification algorithms using appropriate evaluation metrics.
- Investigate how predictive modelling can support customer retention strategies.

## ❓ Research Questions

1. Which customer characteristics are associated with a higher likelihood of churn?
2. How do customer tenure, age, account balance, and product usage relate to churn?
3. Which machine learning algorithm performs best for this classification problem?
4. Which features contribute most to churn predictions?
5. How can predictive analytics help banks identify customers who may be at risk of leaving?

## 📂 Dataset

The project uses a bank customer dataset containing demographic, account-related, and customer-status information.

The dataset includes variables such as:

- Credit Score
- Age
- Tenure
- Account Balance
- Number of Products
- Estimated Salary
- Geography
- Gender
- Credit Card Status
- Active Membership Status
- Customer Churn Status

The target variable represents whether a customer has churned.

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## 🔬 Project Methodology

### 1. Data Collection and Inspection
- Load the dataset.
- Examine the structure and dimensions.
- Check data types, missing values, and duplicate records.

### 2. Exploratory Data Analysis (EDA)
- Analyse customer demographics.
- Examine churn distribution.
- Investigate relationships between tenure, age, product usage, and churn.
- Visualise patterns using statistical charts.

### 3. Data Preprocessing
- Handle missing values where necessary.
- Encode categorical variables.
- Scale numerical features where required.
- Separate input features and target variable.
- Split the data into training and testing sets using stratification.

### 4. Machine Learning Model Development

The following classification algorithms are evaluated:

- Logistic Regression
- Random Forest
- Gradient Boosting
- AdaBoost
- Support Vector Classifier (SVC)

### 5. Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Cross-validation

The evaluation considers the class distribution and the importance of identifying customers who are likely to churn.

### 6. Feature Importance

Feature importance analysis is used to investigate which customer characteristics contribute to model predictions.

### 7. Prediction

The selected trained model is saved using Joblib and used to demonstrate churn prediction for new customer records.

## 📊 Exploratory Data Analysis

The project includes visualisations to investigate customer behaviour and churn patterns.

### Correlation Heatmap

![Correlation Heatmap](correlation_heatmap.png.png)

### Customer Tenure Distribution

![Customer Tenure Distribution](Tenure%20destribution.png.png)

### Churn Rate by Number of Products

![Churn Rate by Number of Products](churn_rate_vs_number_of_products.png.png)

## 📈 Model Comparison

The project compares five classification algorithms to identify the most suitable model for customer churn prediction.

**Add your actual results after running the complete notebook.**

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | Add result | Add result | Add result | Add result | Add result |
| Random Forest | Add result | Add result | Add result | Add result | Add result |
| Gradient Boosting | Add result | Add result | Add result | Add result | Add result |
| AdaBoost | Add result | Add result | Add result | Add result | Add result |
| Support Vector Classifier | Add result | Add result | Add result | Add result | Add result |

### Model Comparison Visualisation

![Model Comparison](Model%20comparison.png.png)

### Confusion Matrix

![Confusion Matrix](Confusion%20matrix.png.png)

## 🔬 Research Contribution

This project explores the application of supervised machine learning techniques to customer churn prediction.

The main contribution is the comparative evaluation of multiple classification algorithms to understand their effectiveness in identifying customers at risk of leaving a banking service.

The analysis also investigates customer characteristics and predictive features that may support better understanding of churn behaviour.

As a future research direction, Explainable AI techniques such as SHAP can be incorporated to improve model interpretability and understand individual customer-level predictions.

## 🔍 Key Findings

Complete this section using the actual results from your analysis.

- **Churn patterns:** Describe the customer characteristics associated with churn.
- **Customer behaviour:** Explain the relationships you observed between tenure, age, product usage, and churn.
- **Model performance:** Identify the best-performing model based on your chosen evaluation metric.
- **Important features:** Explain which features were most influential in your final model.
- **Business interpretation:** Discuss how these findings could help banks improve customer retention.

## ⚠️ Limitations

- Model performance depends on the quality and representativeness of the available dataset.
- Historical customer information may not capture all reasons for customer churn.
- Feature importance indicates predictive associations, not necessarily causal relationships.
- Predictions should be validated before being used in real banking decisions.

## 🚀 Future Improvements

- Hyperparameter optimisation and further model comparison.
- Explainable AI using SHAP.
- Customer churn-risk segmentation.
- Probability threshold optimisation.
- Evaluation on additional customer datasets.
- Deployment of the selected model using Streamlit.

## 📁 Repository Structure

```text
Customer-Churn-Prediction/
│
├── Customer-Churn-Prediction.ipynb
├── customer_data.csv
├── requirements.txt
├── README.md
│
├── Confusion matrix.png.png
├── Model comparison.png.png
├── Tenure destribution.png.png
├── churn_rate_vs_number_of_products.png.png
└── correlation_heatmap.png.png
```

## ▶️ How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Mehnaz14/Customer-Churn-Prediction.git
```

2. Navigate to the project folder:

```bash
cd Customer-Churn-Prediction
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Customer-Churn-Prediction.ipynb` and run the cells.

## 📚 Learning Outcomes

Through this project, I explored:

- Exploratory Data Analysis
- Statistical analysis and data visualisation
- Data preprocessing and feature engineering
- Supervised machine learning
- Classification model comparison
- Model evaluation and interpretation
- Predictive analytics for customer behaviour

## 👩‍💻 Author

**Mehnaz Yeasmin**

B.Tech in Computer Science and Engineering

GitHub: [Mehnaz14](https://github.com/Mehnaz14)

---

*This project is part of my learning journey in Data Science, with an academic interest in predictive modelling, customer analytics, and machine learning.*
