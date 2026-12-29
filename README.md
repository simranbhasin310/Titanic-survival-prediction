<div align="center">

# 🚢 Titanic Survival Prediction

### Machine Learning Project | Data Science Portfolio

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)](https://github.com/simranbhasin310/Titanic-survival-prediction)

*Using machine learning to predict passenger survival through data analysis, feature engineering, and model comparison.*

</div>

---

## Overview

This project walks through a complete data science pipeline: exploring the data, cleaning it, engineering features, training multiple models, and comparing their performance.

## Dataset

The classic [Titanic dataset](https://www.kaggle.com/c/titanic) containing passenger details such as age, sex, passenger class, fare, and survival status.

## Steps Followed

1. **Exploratory Data Analysis (EDA)** — visualized survival counts, gender distribution, passenger class distribution, and age distribution
2. **Missing Value Handling** — filled missing Age (median), Embarked (mode), and Fare (median) values; visualized missing data with a heatmap
3. **Data Cleaning** — dropped irrelevant columns (Name, Ticket, Cabin, PassengerId)
4. **Encoding** — converted categorical features (Sex, Embarked) into numeric form using Label Encoding
5. **Model Training** — trained and compared three models:
   - Logistic Regression
   - Decision Tree Classifier
   - Random Forest Classifier
6. **Evaluation** — assessed models using accuracy score, confusion matrix, and classification report
7. **Feature Importance** — identified which features (e.g. Sex, Passenger Class) most influenced survival predictions
8. **Model Saving** — saved the best-performing model using `joblib` for future use

## Tools & Libraries

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Model Saving:** Joblib
- **Environment:** Jupyter Notebook

## Model Performance

| Machine Learning Model | Accuracy |
|---|---:|
| Logistic Regression | 81.01% |
| Decision Tree | 78.21% |
| Random Forest | 82.12% |

**Best Performing Model:** Random Forest Classifier (82.12%)

Random Forest achieved the highest accuracy among the three models.

## What I Learned

This project helped me understand the full data science workflow — from raw data to a working, evaluated model — including handling missing data, encoding categorical variables, and comparing model performance.

---

## 👩‍💻 Author

<div align="center">

**Simran Bhasin**

Data Analyst | Data Science & Machine Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/simranbhasin310/) [![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github)](https://github.com/simranbhasin310) [![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Website-gold?style=for-the-badge)](https://simranbhasin310.github.io/)

</div>

---
<div align="center">

*Thank you for exploring this project!*

⭐ If you found this project valuable, consider giving the repository a star.

*Developed as part of my learning journey in Data Science & Analytics.*

</div>
