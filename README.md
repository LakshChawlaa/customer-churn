
# Customer Churn Prediction

## Project Overview
This project uses Machine Learning to predict whether a customer is likely to leave a telecom company.

## Objective
To identify customers who are likely to churn and help businesses improve customer retention.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Random Forest

## Dataset
Telco Customer Churn Dataset.

## Project Workflow
1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Model Training
7. Model Evaluation

## Machine Learning Model
Random Forest Classifier.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Project Structure
- churn_model.pkl
- customer_churn_analysis.ipynb
- Telco-Customer-Churn.csv

## How to Run
Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Open the Jupyter Notebook and run the cells.

## Author
Laksh Chawla



## Model Performance

Two Machine Learning models were trained and evaluated.

### 1. Random Forest Classifier

| Metric | Score |
|---|---:|
| Accuracy | 76.93% |
| Precision | 55.88% |
| Recall | 62.30% |
| F1 Score | 58.91% |
| ROC-AUC | 82.11% |

### 2. XGBoost Classifier

| Metric | Score |
|---|---:|
| Accuracy | 79.70% |
| Precision | 64.97% |
| Recall | 51.07% |
| F1 Score | 57.19% |
| ROC-AUC | Not available |

### Model Comparison

- Random Forest achieved higher Recall and F1 Score.
- XGBoost achieved higher Accuracy and Precision.
- Random Forest achieved a ROC-AUC score of 82.11%.

Both models were evaluated using classification metrics and a classification report.


## Model Comparison

Random Forest and XGBoost were trained and evaluated to compare their performance.

### Performance Analysis

- XGBoost achieved higher accuracy and precision.
- Random Forest achieved better recall.
- Random Forest achieved a slightly better F1-score.
- XGBoost shows a higher ROC-AUC in the comparison graph.

### Conclusion

Both models have different strengths.

Random Forest is better at identifying customers who are likely to churn because it achieved higher recall.

XGBoost achieved higher accuracy and precision.

The final model selection depends on the business objective.
## Model Comparison Visualization

![Random Forest vs XGBoost](coustomer%20churn/model_comparison.png)


## Confusion Matrix - XGBoost

The confusion matrix evaluates the performance of the XGBoost classification model.

| Metric | Value |
|---|---:|
| True Negative | 932 |
| False Positive | 103 |
| False Negative | 183 |
| True Positive | 191 |

### Observations
- Correctly identified 932 non-churning customers.
- Correctly identified 191 churning customers.
- 183 churn customers were incorrectly classified as non-churning.
- The model achieved 79.70% accuracy and 51.07% recall.



![XGBoost Confusion Matrix](coustomer%20churn/xgboost_confusion_matrix.png)




