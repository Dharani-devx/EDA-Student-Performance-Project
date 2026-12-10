Exploratory Data Analysis (EDA) Project
Student Performance Analysis using Python (pandas, matplotlib, seaborn, scipy)

Overview
This project performs Exploratory Data Analysis on a synthetic dataset of 500 students. The dataset was generated with Python and contains deliberately added data issues (missing values, a duplicate record and impossible values) so that the full EDA and cleaning process could be practiced.

Questions explored
Does more study time lead to higher exam scores?
Does attendance affect exam performance?
Do departments differ in average exam score?
Are there missing, duplicate or impossible values?
Dataset
Column	Description
Student_ID	Unique student number
Department	AI&DS, CSE, ECE or IT
Study_Hours	Daily study hours
Attendance	Attendance percentage
Assignment_Score	Assignment marks
Exam_Score	Final exam marks (0-100)
Steps performed
Data structure: checked shape, data types, info() and describe()
Data issues detected:
10 missing values in Attendance and 8 in Assignment_Score
1 duplicate record
1 impossible Exam_Score (greater than 100)
1 impossible Study_Hours value (greater than 12 per day)
Outlier detection: IQR method
Data cleaning:
removed the duplicate
treated impossible values as missing
filled missing values with the column median
Visualization: department count, exam score histogram, boxplot, scatter plot and correlation heatmap
Hypothesis testing: Pearson correlation and one-way ANOVA
Key findings
Study hours and exam score have a strong positive correlation (r = 0.82, p < 0.001).
Attendance has a weak positive correlation with exam score (r = 0.26, p < 0.001).
Average exam scores do not differ significantly across departments (ANOVA p = 0.2112).
After cleaning: 500 students, average exam score 64.33, average study hours 5.48, average attendance 74.05.
Tools and libraries
Python 3
pandas, numpy
matplotlib, seaborn
scipy
Project files
TASK_2_EDA.ipynb - code with output
student_eda_cleaned.csv - cleaned dataset
task2_output.png - output screenshots
Output
Output

Note
The dataset is synthetic and was created for learning purposes, so the relationships found reflect how the data was generated and not real student behaviour.

Author
Dharani Ramalingam
