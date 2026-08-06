# insurance-charges-analysis
Medical Insurance Charges Analysis With Machine Learning

Project Overview

This project analyzes a medical insurance dataset to understand the factors that influence insurance charges. The analysis focuses on data cleaning, exploratory data analysis, feature engineering, preprocessing, and feature selection.

The project prepares the dataset for building a machine-learning regression model that can predict medical insurance charges.

Business Problem

Medical insurance charges can vary depending on factors such as:

Age
Body mass index
Smoking status
Number of children
Gender
Residential region

The objective of this project is to study these factors and prepare the data for predicting insurance costs.

Dataset

The dataset contains the following columns:

Column	Description
age	Age of the insured person
sex	Gender of the insured person
bmi	Body mass index
children	Number of dependent children
smoker	Whether the person smokes
region	Residential region
charges	Medical insurance charges
Project Workflow

The project follows these steps:

Importing the required Python libraries
Loading and understanding the dataset
Checking data types and dataset structure
Identifying missing values and duplicate records
Analyzing numerical and categorical variables
Visualizing insurance charge distributions
Studying correlations between numerical features
Encoding categorical variables
Performing feature engineering
Scaling numerical variables
Selecting statistically relevant features
Preparing the dataset for regression modeling
Exploratory Data Analysis

The exploratory analysis examines the distribution and relationship of important variables such as age, BMI, smoking status, and medical charges.

Insurance Charges Distribution




The charges variable is right-skewed, which means a smaller group of customers has significantly higher insurance costs.

Smoker Distribution




Smoking status is an important categorical variable because smokers may have higher medical risks and insurance charges.

Correlation Heatmap




The correlation heatmap helps identify relationships between numerical variables in the dataset.

Feature Engineering

Additional features were created from the existing variables to make the dataset more useful for machine-learning analysis.

The project also includes:

Categorical variable encoding
Numerical feature scaling
Data-type conversion
Statistical feature selection


Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
SciPy



How to Run the Project
Clone the repository:
git clone https://github.com/daishik10/insurance-charges-analysis.git
Open the project folder:
cd insurance-charges-analysis
Install the required libraries:
pip install -r requirements.txt
Open Jupyter Notebook:
jupyter notebook
Open:
notebooks/insurance_charges_analysis.ipynb
Current Project Status

The current version includes exploratory data analysis, preprocessing, feature engineering, and feature selection.

The next stage is to train and compare regression models such as:

Linear Regression
Random Forest Regressor
Gradient Boosting Regressor

The models can be evaluated using:

Mean Absolute Error
Root Mean Squared Error
R² score
Cross-validation
Key Skills Demonstrated
Data cleaning
Exploratory data analysis
Data visualization
Feature engineering
Categorical encoding
Feature scaling
Statistical feature selection
Regression-problem preparation
Author

Daishik Kothari

Master’s in Business Analytics
Data Analyst | Power BI | SQL | Python | Machine Learning
