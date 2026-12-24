# Bank Customer Churn Prediction

In this project, I try to predict whether a bank customer will leave, using machine learning.

## Data
The file `customer_data.csv` has 10,000 customers, with details such as age, country, balance, number of products and whether they left.

## What I did
1. Explored the data with charts
2. Created a few new features, such as balance per product
3. Split the data into 80% training and 20% testing
4. Compared Logistic Regression, Random Forest, Gradient Boosting, AdaBoost and SVC using 5-fold cross-validation
5. Tested the best one on the test data

## Some charts
![Correlation heatmap](images/correlation_heatmap.png)
![Tenure distribution](images/tenure_distribution.png)
![Churn rate by products](images/churn_rate_by_products.png)

## Results
Gradient Boosting did best, with a mean ROC-AUC of 0.862 in cross-validation.

| Test metric | Score |
|---|---|
| ROC-AUC | 0.869 |
| Accuracy | 86.45% |
| Precision | 0.770 |
| Recall | 0.477 |
| F1-score | 0.589 |

![Model comparison](images/model_comparison.png)
![Confusion matrix](images/confusion_matrix.png)

## What I noticed
- Age and number of products mattered most to the model.
- Accuracy looks high, but only about 20% of customers left.
- The model finds less than half of the customers who left.

## What I could improve
I could change the probability threshold to catch more of them, and use SHAP to explain individual predictions.

## How to run
    pip install -r requirements.txt
    jupyter notebook Customer-Churn-Prediction.ipynb
