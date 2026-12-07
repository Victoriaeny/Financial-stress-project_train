FINANCIAL STRESS PROJECT

About the Project

This project uses machine learning to predict whether a customer is likely to experience financial stress within the next 30 days. It explores customer financial data to identify patterns that may indicate possible financial difficulties.

Project Objective

The main goal is to build a model that can identify customers who may experience liquidity stress, helping financial institutions recognise potential risks early.

Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

Project Process

The project follows these main steps:

1. Data Understanding: Exploring the dataset, its structure, columns and data types.
2. Data Cleaning: Checking for missing values and preparing the data for analysis.
3. Exploratory Data Analysis (EDA): Examining customer financial patterns, distributions and relationships between variables.
4. Feature Engineering: Creating additional features, including average daily balance across six months, and applying log transformations to selected variables.
5. Model Building: Training Logistic Regression and Random Forest models.
6. Model Evaluation: Comparing model performance using precision, recall, F1-score, ROC-AUC and confusion matrices.
7. Threshold Tuning: Adjusting the Logistic Regression classification threshold to improve the detection of financial stress.

Machine Learning Models

* Logistic Regression
* Random Forest Classifier

Model Results

Logistic Regression achieved the best overall performance during the initial model comparison.

Its performance at a 0.45 classification threshold was:

Metric	Score
Precision	0.318
Recall	0.582
F1-score	0.412
ROC-AUC	0.748

The results show that the model can identify customers experiencing financial stress, although there is still room for improvement.

Conclusion

This project demonstrates how machine learning can be applied to customer financial data to identify possible signs of financial stress. It also provides an opportunity to understand how predictive models can support early identification of financial risks.

Project Status

The model development and evaluation stages are in progress. Final testing and prediction generation are the next steps.
