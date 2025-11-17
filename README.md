# Students_performance_analysis_using_numpy
Student Grades Analysis
This project contains a Python script that generates random grades for 5 students and performs basic statistical calculations using NumPy.
The script creates a 5×5 matrix where each row represents a student and each column represents a subject. Grades are randomly generated between 80 and 99.

Features


Generates grades for 5 students across 5 subjects


Calculates the average grade of each subject


Calculates the average grade of each student


Finds the highest grade in each subject


Finds the lowest grade for each student



Code Used
import numpy as np
grades=np.random.randint(80,100,size=(5,5))
print("Generate grades of 5 student randomly!\n",grades)
avg_sub=np.mean(grades,axis=0)
print("Average of Subject is :",avg_sub)
avg_stu=np.mean(grades,axis=1)
print("Average of Student is :",avg_stu)
max_sub=np.max(grades,axis=0)
print("Max of Subject : ",max_sub)
min_sub=np.min(grades,axis=1)
print("Min grades of each student : ",min_sub)


Requirements
Install NumPy before running the script:
pip install numpy


How to Run


Clone the repository


Open the project folder


Run the script using:


python filename.py


Output
The program will display:


Randomly generated grades


Average per subject


Average per student


Maximum grade in each subject


Minimum grade for each student



Feel free to modify or expand the script as needed.
