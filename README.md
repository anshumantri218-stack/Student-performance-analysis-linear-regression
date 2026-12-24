# Student-performance-analysis-linear-regression
readme_content = """# Student Performance Prediction

This repository contains a Machine Learning project that predicts a student's **Performance Index** based on various academic and lifestyle factors. 

Using **Scikit-Learn**, we built an end-to-end pipeline to preprocess the features and train a **Linear Regression** model, achieving an **$R^2$ score of ~0.989**.

## Dataset Overview
The dataset (`Student_Performance.csv`) includes 10,000 student records with the following columns:
- **Hours Studied**: The number of hours spent studying by each student.
- **Previous Scores**: The score obtained by the student in previous exams.
- **Extracurricular Activities**: Whether the student participates in extracurricular activities (Yes/No).
- **Sleep Hours**: The number of hours of sleep the student gets per day.
- **Sample Question Papers Practiced**: The number of sample papers the student practiced.
- **Performance Index**: The target variable representing the overall performance index of the student.

## Project Pipeline
1. **Data Loading & Exploration**: Read and inspect the student dataset using `pandas`.
2. **Feature & Target Split**: Separated features ($X$) and target ($y$, `Performance Index`).
3. **Data Splitting**: Split data into training (80%) and testing (20%) sets.
4. **Preprocessing Pipeline**:
   - Used a `ColumnTransformer` with `OneHotEncoder(drop='if_binary')` to encode the categorical feature `Extracurricular Activities`.
   - Passed numeric features through without transformations.
5. **Model Training**: Fitted a `LinearRegression` model using a unified Scikit-Learn `Pipeline`.
6. **Evaluation**: Evaluated performance with a regression plot and the Coefficient of Determination ($R^2$ score).

## Key Results
- **Model Accuracy ($R^2$ Score)**: **0.989** (The model accounts for approximately 98.9% of the variance in the target variable).
- **Actual vs. Predicted Plot**:
  The model shows a strong, linear correlation between predicted values and ground-truth values.

## How to Run
Ensure you have the following dependencies installed:
```bash
pip install pandas scikit-learn seaborn matplotlib
```
Run the Jupyter / Colab notebook to train and evaluate the model.
"""

# Write the contents to README.md
with open('README.md', 'w') as f:
    f.write(readme_content)

print("README.md file successfully created in your workspace!")
