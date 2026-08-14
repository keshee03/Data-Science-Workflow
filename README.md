# Data-Science-Workflow

# Student Performance — Data Science Workflow

## 📌 Overview

This project implements a complete **Data Science workflow** using the UCI Student Performance dataset. The objective is to understand how different academic and behavioral attributes are related to students' final academic performance.

The project covers the complete pipeline from **data loading and cleaning to exploratory data analysis, visualization, machine learning, mathematical modeling, and abnormal-data detection**.

## 🎯 Objectives

* Load and understand a structured student performance dataset.
* Clean and validate the dataset.
* Perform Exploratory Data Analysis (EDA).
* Identify important patterns and relationships in the data.
* Visualize relationships between attributes and final grades.
* Apply Multiple Linear Regression to model student performance.
* Evaluate the regression model using MAE, RMSE and R².
* Identify potential abnormal observations using the IQR method.
* Derive the mathematical relationship between input attributes and final grade.

## 📊 Dataset

The project uses the **Student Performance dataset** from the UCI Machine Learning Repository.

The dataset contains student demographic, social, school-related and academic information.

### Important Attributes

| Attribute   | Description                       |
| ----------- | --------------------------------- |
| `studytime` | Weekly study time category        |
| `failures`  | Number of previous class failures |
| `absences`  | Number of school absences         |
| `G1`        | First-period grade                |
| `G2`        | Second-period grade               |
| `G3`        | Final grade / target variable     |

The target variable for the machine-learning model is:

**`G3` — Final Student Grade**

## 🔄 Data Science Workflow

```text
Dataset
   ↓
Data Loading
   ↓
Data Understanding
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Data Visualization
   ↓
Correlation Analysis
   ↓
Observation Extraction
   ↓
Multiple Linear Regression
   ↓
Model Evaluation
   ↓
Mathematical Relationship
   ↓
Outlier Detection
   ↓
Conclusion
```

## 🧹 Data Cleaning

The dataset was examined for:

* Missing values
* Duplicate records
* Invalid values
* Incorrect target ranges
* Numerical attribute consistency

The final grade `G3` was validated against its expected range of 0–20.

Potential duplicate records were also checked and removed where applicable.

## 🔎 Exploratory Data Analysis

EDA was performed to investigate the relationship between student attributes and final academic performance.

### Visualizations

The project includes:

* Final grade distribution
* Study time vs final grade
* Absences vs final grade
* Previous failures vs final grade
* Correlation heatmap
* G1 vs G3 regression plot
* G2 vs G3 regression plot
* Actual vs predicted grades
* Absence outlier boxplot

## 📈 Correlation Analysis

A correlation matrix was generated to measure the linear relationship between numerical attributes.

The analysis focuses particularly on the relationship between:

```text
studytime → G3
failures  → G3
absences  → G3
G1        → G3
G2        → G3
```

Previous-period grades `G1` and `G2` are particularly important predictors of `G3`, as they represent earlier assessments of the same students.

## 🤖 Machine Learning

### Multiple Linear Regression

Multiple Linear Regression was used to mathematically model the relationship between student attributes and final grade.

### Input Features

```text
studytime
failures
absences
G1
G2
```

### Target

```text
G3
```

The regression model follows the mathematical form:

[
G3 =
\beta_0 +
\beta_1(studytime) +
\beta_2(failures) +
\beta_3(absences) +
\beta_4(G1) +
\beta_5(G2)
]

where the coefficients are learned from the training data.

## 📏 Model Evaluation

The model is evaluated using:

### Mean Absolute Error

[
MAE =
\frac{1}{n}
\sum_{i=1}^{n}|y_i-\hat{y_i}|
]

### Root Mean Squared Error

[
RMSE =
\sqrt{
\frac{1}{n}
\sum_{i=1}^{n}(y_i-\hat{y_i})^2
}
]

### R² Score

[
R^2 =
1-\frac{SS_{res}}{SS_{tot}}
]

These metrics measure the accuracy and explanatory power of the regression model.
## 📊 Model Results

| Metric | Score |
|---|---:|
| MAE | 0.7462407529568896 |
| RMSE | 1.154735828663424 |
| R² Score | 0.863263569485066 |

## 📊 Mathematical Equation

G3 = -0.518 + (0.114 × studytime) + (-0.154 × failures) + (0.025 × absences) + (0.181 × G1) + (0.873 × G2)

     
## 🚨 Abnormal Data Detection

The **Interquartile Range (IQR)** method is used to detect potential outliers.

[
IQR = Q3-Q1
]

The standard outlier boundaries are:

[
Lower\ Bound = Q1-1.5(IQR)
]

[
Upper\ Bound = Q3+1.5(IQR)
]

The analysis particularly investigates unusual values in the `absences` attribute.

Potential outliers are not automatically removed because an unusually high number of absences can represent a legitimate student observation rather than a data-entry error.

## 💡 Key Findings

The EDA demonstrates that student performance is associated with multiple academic and behavioral attributes.

Key relationships investigated include:

* Previous academic grades and final performance
* Study time and final performance
* Previous failures and final performance
* Absences and final performance

The regression model provides a mathematical representation of these relationships and allows final grades to be estimated from the selected attributes.

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **UCI Machine Learning Repository**
* **Jupyter Notebook / Google Colab**

## 📁 Project Structure

## 📁 Project Structure

```text
Data-Science-Workflow/
│
├── Assignment 1.pdf
├── Data_Science_Workflow.ipynb
├── README.md
├── actual_vs_predicted.png
├── correlation_heatmap.png
├── g1_vs_g3.png
├── g2_vs_g3.png
└── student+performance.zip
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/student-performance-data-science-workflow.git
```

### 2. Navigate to the project

```bash
cd student-performance-data-science-workflow
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn ucimlrepo
```

### 4. Run the notebook

Open:

```text
Assignment_1.ipynb
```

in Jupyter Notebook, JupyterLab, Google Colab, or VS Code.

## 📚 Dataset Source

UCI Machine Learning Repository — Student Performance Dataset.

## 🔎 Exploratory Data Analysis
### Correlation Heatmap

![Correlation Heatmap](correlation_heatmap.png)

### G1 vs Final Grade

![G1 vs G3](g1_vs_g3.png)

### G2 vs Final Grade

![G2 vs G3](g2_vs_g3.png)

### Actual vs Predicted Grades

![Actual vs Predicted](actual_vs_predicted.png)

## 👩‍💻 Author

**Keshee Jain**

B.Tech — Computer Engineering

Thapar Institute of Engineering & Technology
