# Adult Income Prediction using Machine Learning

## Project Overview
This project builds an end-to-end machine learning pipeline to predict whether a person earns more than $50K per year based on demographic and employment information using the Adult Income dataset.

The project demonstrates the complete ML workflow:
data cleaning → feature engineering → encoding → training → evaluation → model comparison.

---

## Data Preprocessing

Performed in `data_cleaning.ipynb`:

- Handled missing values  
- Dropped irrelevant features  
- Encoded categorical variables  
- Label encoded the target variable (`income`)  
- Feature scaling  
- Train-test split  
- Saved processed datasets using Joblib  

---

## Model Training & Evaluation

Models trained in `model_training.ipynb`:

Model | Accuracy  
------|---------
Logistic Regression | 82.85%  
Random Forest | 86.70%  

Random Forest achieved the best performance.

---

## Libraries Used
 
- Pandas  
- Scikit-learn  
- Joblib  

---

### Run the notebooks in order:

1. data_cleaning.ipynb  
2. model_training.ipynb  

---

## Key Learning Outcomes

- Real-world data preprocessing  
- Handling categorical features  
- Building ML pipelines  
- Model comparison and evaluation  
- Saving and reusing processed data  

---

## Future Improvements

- Hyperparameter tuning  
- Feature importance visualization  
- Deploy model as a web application  
