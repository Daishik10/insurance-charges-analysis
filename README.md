# Medical Insurance Charges Analysis with Machine Learning

## Project Overview

This project analyzes a medical insurance dataset to understand the factors that influence insurance charges.

The analysis focuses on:

* Data cleaning
* Exploratory data analysis
* Data visualization
* Feature engineering
* Data preprocessing
* Feature scaling
* Statistical feature selection

The dataset is prepared for building a machine-learning regression model that can predict medical insurance charges.

---

## Business Problem

Medical insurance charges can vary significantly depending on personal, demographic, and lifestyle-related factors.

Some of the main factors examined in this project include:

* Age
* Body mass index
* Smoking status
* Number of children
* Gender
* Residential region

The main objective is to study how these variables relate to medical insurance costs and prepare the data for predictive modeling.

---

## Dataset

The dataset contains information about medical insurance customers and their associated insurance charges.

| Column     | Description                              |
| ---------- | ---------------------------------------- |
| `age`      | Age of the insured person                |
| `sex`      | Gender of the insured person             |
| `bmi`      | Body mass index                          |
| `children` | Number of dependent children             |
| `smoker`   | Indicates whether the person smokes      |
| `region`   | Residential region of the insured person |
| `charges`  | Medical insurance charges                |

---

## Project Workflow

The project follows the steps below:

1. Import the required Python libraries.
2. Load and inspect the dataset.
3. Review the dataset structure and data types.
4. Check for missing values.
5. Identify and remove duplicate records.
6. Analyze numerical and categorical variables.
7. Visualize the distribution of medical insurance charges.
8. Study correlations between numerical features.
9. Encode categorical variables.
10. Perform feature engineering.
11. Scale numerical variables.
12. Select statistically relevant features.
13. Prepare the final dataset for regression modeling.

---

## Exploratory Data Analysis

Exploratory data analysis was performed to understand the distribution and relationships of important variables such as age, BMI, smoking status, and insurance charges.

---

## Feature Engineering

Feature engineering was performed to make the dataset more useful for machine-learning analysis.

The preprocessing process includes:

* Encoding categorical variables
* Scaling numerical features
* Converting data types where necessary
* Creating additional useful variables
* Selecting statistically relevant features

These steps help convert the raw dataset into a structured format that can be used by regression models.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SciPy
* Jupyter Notebook

---

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/daishik10/insurance-charges-analysis.git
```

### 2. Open the project directory

```bash
cd insurance-charges-analysis
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

```text
notebooks/insurance_charges_analysis.ipynb
```

---

## Current Project Status

The current version of the project includes:

* Data cleaning
* Exploratory data analysis
* Data visualization
* Feature engineering
* Categorical encoding
* Numerical feature scaling
* Statistical feature selection
* Preparation for regression modeling

The next stage of the project is to train and compare machine-learning regression models.

Potential models include:

* Linear Regression
* Random Forest Regressor
* Gradient Boosting Regressor

The models can be evaluated using:

* Mean Absolute Error
* Root Mean Squared Error
* R² score
* Cross-validation

---

## Key Skills Demonstrated

* Data cleaning
* Exploratory data analysis
* Data visualization
* Feature engineering
* Categorical encoding
* Feature scaling
* Statistical feature selection
* Regression-problem preparation
* Python-based data analysis
* Jupyter Notebook documentation

---

## Future Improvements

Future versions of this project may include:

* Training multiple regression models
* Comparing model performance
* Hyperparameter tuning
* Cross-validation
* Actual versus predicted charge visualization
* Residual analysis
* Feature-importance analysis
* Model deployment using Streamlit or Flask

---

## Author

**Daishik Kothari**

Master’s in Business Analytics

Data Analyst | Power BI | SQL | Python | Machine Learning
