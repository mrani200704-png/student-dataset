Student Performance Analysis System
Overview

This project is a Student Performance Analysis System developed using Python libraries such as NumPy, Pandas, Matplotlib, and Seaborn.
It generates a synthetic dataset of student records and performs data analysis and visualization to evaluate academic performance.

The project includes:

Data generation
Data cleaning and inspection
Student grading system
Performance analysis
Data visualization
Technologies Used
Python
NumPy
Pandas
Matplotlib
Seaborn
Features
Generate random student dataset
Calculate total and average marks
Assign grades automatically
Identify top-performing students
Analyze performance by:
Department
Gender
Year
Create visualizations:
Bar chart
Pie chart
Histogram
Scatter plot
Dataset Details

The dataset contains the following columns:

Column Name	Description
Student_ID	Unique student ID
Name	Student name
Gender	Male/Female
Department	CSE / IT / ECE
Year	1st / 2nd / 3rd
Maths	Maths marks
Science	Science marks
English	English marks
Attendance	Attendance percentage
Internal_Marks	Internal assessment marks
Installation

Install the required Python libraries using pip:

pip install numpy pandas matplotlib seaborn
How to Run
Copy the Python code into a file named:
student_analysis.py
Run the file:
python student_analysis.py
Project Workflow
1. Import Libraries
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
2. Generate Dataset

Random student data is generated using NumPy.

np.random.seed(42)
n = 250
3. Create DataFrame
df = pd.DataFrame(data)
4. Data Inspection
df.head()
df.info()
df.describe()
df.isnull().sum()
5. Calculate Total and Average
df["Total"] = df["Maths"] + df["Science"] + df["English"]
df["Average"] = df["Total"] / 3
6. Grade Assignment

Grades are assigned based on average marks.

Average Marks	Grade
90 and above	A
80–89	B
70–79	C
60–69	D
Below 60	F
7. Performance Analysis
Top Students
top_students = df.sort_values(by="Total", ascending=False).head(5)
Department-wise Average
df.groupby("Department")["Average"].mean()
Gender-wise Average
df.groupby("Gender")["Average"].mean()
Year-wise Average
df.groupby("Year")["Average"].mean()
Visualizations
1. Department-wise Performance
df.groupby("Department")["Average"].mean().plot(kind="bar")
2. Gender Distribution
df["Gender"].value_counts().plot(kind="pie", autopct='%1.1f%%')
3. Average Marks Distribution
plt.hist(df["Average"])
4. Attendance vs Average Marks
plt.scatter(df["Attendance"], df["Average"])
Sample Output
Student grade classification
Department performance comparison
Attendance correlation with marks
Top 5 students list
Statistical summary of dataset
Future Improvements
<img width="750" height="589" alt="SCREENSHOT 1" src="https://github.com/user-attachments/assets/740e1761-7c79-493a-8ea2-d4c595f54fdd" />
<img width="586" height="475" alt="SCREENSHOT 2" src="https://github.com/user-attachments/assets/f93f310f-2f18-4c98-bf3c-9a093ac8acee" />
<img width="761" height="553" alt="SCREENSHOT 3" src="https://github.com/user-attachments/assets/3a8e996e-f1cb-4d95-8a20-81542ce6ec89" />




