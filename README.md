A machine learning project developed to identify potentially fraudulent financial transactions using transaction behaviour, account characteristics and historical spending patterns.

**Methodology:** 
1) Data preprocessing and missing-value handling
2) Feature engineering based on transaction frequency, spending patterns, account age and behavioural risk indicators
3) Ensemble modelling combining Logistic Regression and Gradient Boosting
4) Fraud probability prediction on unseen transaction data

**Repository Contents:**
1) ruby&jy_prediction_notebook.ipynb (Feature engineering and prediction pipeline)
2) model.pkl (retrained ensemble model)
3) fraud_model.pkl (Additional saved model artifact)
4) predictions.csv (Generated fraud probability predictions)

**Technologies Used**: Python, Pandas, NumPy, Joblib, Jupyter Notebook

**Usage:**
Install the required dependencies and place test.csv and model.pkl in the notebook directory and run all cells to generate predictions.csv.

**Output:**
Each transaction receives a fraud probability between 0 and 1, with higher values indicating a greater predicted likelihood of fraudulent activity.
