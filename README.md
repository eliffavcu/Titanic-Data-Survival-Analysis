# Titanic Survival Prediction - Decision Tree Analysis

This project aims to predict the survival probability of Titanic passengers using a **Decision Tree** classification model. It includes data cleaning, exploratory data analysis, and model evaluation.

## 🚀 Project Overview

The analysis is conducted through Jupyter Notebooks and covers the following machine learning lifecycle:
1. **Data Preparation:** Handling missing values (Age, Embarked), feature selection, and encoding categorical variables (Sex, Embarked).
2. **Exploratory Data Analysis (EDA):** Visualizing survival rates across different demographics and passenger classes.
3. **Model Building:** Implementing a `DecisionTreeClassifier` using `scikit-learn`.
4. **Visualization:** Plotting the decision tree to understand the decision-making process.
5. **Evaluation:** Assessing performance using Accuracy, Precision, Recall, and F1-Score.

## 📊 Dataset

The project uses the classic `titanic.csv` dataset, which includes:
- **Survived:** Target variable (0 = No, 1 = Yes)
- **Pclass:** Ticket class (1, 2, 3)
- **Sex / Age:** Demographic data
- **SibSp / Parch:** Family relations on board
- **Fare:** Passenger fare
- **Embarked:** Port of embarkation

## 🛠️ Requirements

To run this project, you need **Python 3.x** and the following libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

You can run the analysis by opening the Jupyter Notebook files (`.ipynb`) in JupyterLab, VS Code, or any other notebook environment.

## 📂 Project Structure

- `titanic_survival_analysis.ipynb`: The main notebook containing the step-by-step analysis.
- `titanic.csv`: The dataset used for the project.
- `.gitignore`: Standard Python and Jupyter ignore patterns.
- `.gitattributes`: Configuration for GitHub language detection.

---
*Project by Elif Avcu*
