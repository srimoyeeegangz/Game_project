 #Gamer Hunt Project – Random Forest Classifier

## Project Objective
The aim of this project is to identify **regular gamers** based on their lifestyle, entertainment, and personal preference features. We used the **Random Forest Classifier**, a supervised machine learning algorithm, to predict whether a person is a regular gamer or not.

## Dataset Description
- Total features after cleaning: 66  
- Target column: `regular_game` (0 = Not regular gamer, 1 = Regular gamer)  
- Missing values: None (all cleaned)  
- Only numeric features were used for model training  
- Source: Gamer Hunt survey dataset  

## Methodology
1. **Data Cleaning**:  
   - Removed irrelevant columns (e.g., `Unnamed`, `Timestamp`)  
   - Converted `Age`, `Height`, `Weight`, and other numeric columns to numeric types  
   - Encoded categorical features where necessary  
   - Created target column `regular_game` from `Gaming days per week` (1 if ≥3 days, else 0)  

2. **Feature Selection**:  
   - Only numeric features were selected for Random Forest model  

3. **Modeling**:  
   - Algorithm used: Random Forest Classifier  
   - Train-test split: 80%-20%  
   - Number of trees: 100  
   - Random state: 42  

## Evaluation Metrics
- **Training Accuracy**: 1.0  
- **Testing Accuracy**: 0.9565  
- **Confusion Matrix**:
[[ 9 0]
[ 1 13]]


- **Classification Report**:

       precision    recall  f1-score   support
0 0.90 1.00 0.95 9
1 1.00 0.93 0.96 14
accuracy 0.96 23
macro avg 0.95 0.96 0.96 23
weighted avg 0.96 0.96 0.96 23



## Feature Importance
- Top 10 most important features were visualized using a bar chart to understand the model better.

## Files Included
1. `Gamer_Hunt_Project.ipynb` – Jupyter notebook with code and outputs  
2. `cleaned_data_game.csv` – Cleaned dataset used for modeling  
3. `README.md` – This file  
