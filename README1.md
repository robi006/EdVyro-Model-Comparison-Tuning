# Customer Churn Prediction – Model Comparison and Tuning

## Project Overview
This project focuses on predicting customer churn using Machine Learning classification algorithms. Three different models are trained and compared to identify the most suitable model for customer retention prediction.

## Dataset
- Dataset: PageLeaf Subscription Dataset
- Records: 800 customer records
- Features: 13 columns
- Target Variable: `churned`

## Machine Learning Models
The following models were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Data Preprocessing
- Handled missing numerical values using median imputation.
- Handled missing categorical values using most frequent imputation.
- Applied StandardScaler.
- Used OneHotEncoder for categorical variables.
- Split the dataset into 80% training and 20% testing data.

## Model Evaluation
The models were compared using 5-Fold Cross-Validation.

Evaluation metrics:
- Precision
- Recall
- F1 Score
- ROC-AUC

## Hyperparameter Tuning
GridSearchCV was applied to Random Forest using 5-Fold Cross-Validation.

Parameters tested:
- n_estimators: 100, 200
- max_depth: 5, 10, None
- min_samples_split: 2, 5

A total of 12 parameter combinations were tested.

## Final Evaluation
The tuned Random Forest model was evaluated using the test dataset.

A confusion matrix and classification report were generated to analyse the prediction performance.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Conclusion
This project compares three Machine Learning algorithms for customer churn prediction. Cross-validation and hyperparameter tuning were used to evaluate and improve model performance. The results can help identify customers who are likely to leave and support customer retention strategies.
