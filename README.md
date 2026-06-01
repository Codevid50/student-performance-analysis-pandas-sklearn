# Student Performance Analysis with Pandas & Scikit-Learn

## Overview

This project explores the Student Performance Dataset using Python, Pandas, Seaborn, Matplotlib, and Scikit-Learn.

The goal is to analyze factors affecting student performance and build a machine learning model to predict final grades (`G3`).

---

## Project Objectives

* Perform exploratory data analysis (EDA)
* Identify factors affecting student grades
* Visualize relationships between features and performance
* Build a Linear Regression model
* Evaluate model performance using multiple metrics
* Investigate prediction errors and unusual patterns in the data

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Dataset Information

The dataset contains demographic, social, and academic information about students.

Some important features:

| Feature   | Description                   |
| --------- | ----------------------------- |
| G1        | First period grade            |
| G2        | Second period grade           |
| G3        | Final grade                   |
| failures  | Number of past class failures |
| studytime | Weekly study time             |
| absences  | Number of absences            |
| goout     | Going out with friends        |
| Medu      | Mother's education            |
| Fedu      | Father's education            |

---

## Project Workflow

### 1. Data Inspection

Performed:

* Dataset overview
* Shape analysis
* Data type inspection
* Statistical summaries
* Missing value checks

---

### 2. Data Preprocessing

Converted categorical values into numerical format:

```python
stu_data['sex_num'] = stu_data['sex'].map({
    'F': 0,
    'M': 1
})
```

---

### 3. Exploratory Data Analysis

Analyzed the relationship between final grades (`G3`) and:

* Study Time
* Past Failures
* Going Out
* Absences
* Parent Education
* Sex
* School
* Internet Access
* Higher Education Aspirations

Methods used:

* GroupBy Analysis
* Correlation Analysis
* Scatter Plots
* Box Plots
* Histograms

---

### 4. Correlation Analysis

Generated:

* Correlation Matrix
* Heatmap Visualization

Strongest correlations with final grade (`G3`):

| Feature  | Correlation |
| -------- | ----------: |
| G2       |        0.90 |
| G1       |        0.80 |
| Medu     |        0.22 |
| Failures |       -0.36 |

---

### 5. Machine Learning Model

Model Used:

```python
LinearRegression()
```

Features:

```python
['failures', 'G1', 'G2']
```

Target:

```python
G3
```

Data Split:

```python
70% Training
30% Testing
```

---

## Model Results

### R² Score

```text
0.82
```

The model explains approximately 82% of the variation in final grades.

### Mean Absolute Error (MAE)

```text
1.27
```

On average, predictions are off by about 1.27 marks.

### Mean Squared Error (MSE)

```text
4.47
```

### Root Mean Squared Error (RMSE)

```text
2.11
```

---

## Feature Importance

| Feature  | Coefficient |
| -------- | ----------: |
| failures |      -0.370 |
| G1       |       0.149 |
| G2       |       0.978 |

### Interpretation

* G2 is the strongest predictor of final grade.
* More past failures decrease predicted performance.
* G1 contributes positively but has less influence than G2.

---

## Interesting Findings

During error analysis, several students had:

```text
G1 = 10
G2 = 9
G3 = 0
```

Despite having reasonable grades, their final grade was zero.

Further investigation showed:

* 38 students had G3 = 0
* All had absences = 0
* Many had non-zero G1 and G2 scores

This suggests that some students may have:

* Dropped out
* Missed final examinations
* Had special circumstances not represented in the dataset

These cases contributed heavily to the model's largest prediction errors.

---

## Key Conclusions

* Previous grades (G1 and G2) are the strongest indicators of future performance.
* Past failures negatively impact final grades.
* Study time shows a small positive relationship with performance.
* Going out with friends shows a slight negative relationship.
* Parent education has a moderate positive influence.
* Linear Regression can predict student grades with good accuracy using only three features.
* Data investigation is as important as model training.

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Correlation Analysis
* Feature Selection
* Linear Regression
* Model Evaluation
* Error Analysis
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Scikit-Learn

---

## Future Improvements

* Try additional regression models
* Add more features
* Handle special cases where G3 = 0
* Perform feature engineering
* Compare multiple machine learning algorithms
* Build an interactive dashboard

---

## Author

Built as a hands-on learning project while studying:

* Pandas
* Data Analysis
* Scikit-Learn
* Machine Learning Fundamentals
