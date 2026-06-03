# Mathematical-Statistical-Analysis-for-Data-Science-
A data scientist team needs to evaluate business data before applying advanced predictive  models. To support decision-making, they must use mathematical and statistical techniques to  understand patterns, relationships, and probabilities within the dataset. 

Data Science (DS) 

Module- 3 -Mathematics and Statistics for Data Science 
Assignment 1  

Project Title: Mathematical & Statistical Analysis for Data Science  

Assignment Task Overview 

Problem Statement 

A data scientist team needs to evaluate business data before applying advanced predictive 
models. To support decision-making, they must use mathematical and statistical techniques to 
understand patterns, relationships, and probabilities within the dataset. 
In this assignment, you will build a Python-based analysis solution using Linear Algebra, 
Probability, and Statistics concepts. The work must be implemented in Google Colab/ Jupyter 
Notebook, or VS Code using libraries such as NumPy, Pandas, and SciPy/Statistics. 
Predefined datasets and arrays are provided to ensure consistent evaluation. 

Tasks  
Task 1 – Linear Algebra Implementation 
Dataset: 
Linear Algebra Dataset: 
import numpy as np 
vector_a = np.array([2, 4, 6]) 
vector_b = np.array([1, 3, 5]) 
matrix_a = np.array([ 
[2, 1, 3], 
[1, 0, 2], 
[4, 1, 1] 
]) 
matrix_b = np.array([ 
[1, 2, 0], 
[3, 1, 4], 
[2, 5, 1] 
]) 

Activity: 

Using NumPy: 
● Perform vector addition, subtraction, and dot product using vector_a and vector_b 
● Perform matrix addition and matrix multiplication using matrix_a and matrix_b 
● Calculate determinant of matrix_a 
● If determinant of matrix_a is not equal to zero, then find inverse of matrix_a  
● Compute eigenvalues and eigenvectors of matrix_a 

Task 2 – Probability Concepts 

Activity: 
Using Python / NumPy / SciPy: 
● Calculate probability of successful sales 
● Demonstrate conditional probability using customer segments 
Dataset for above activity: 
sales_success = [0.65, 0.35]  
customer_segments = ["Premium", "Regular"]  
segment_purchase_probability  = { 
"Premium": 0.80, 
"Regular": 0.50 
}  


● Apply Bayes’ theorem to calculate updated probability of a customer purchase 
○ Formula: P(A|B) = [P(B|A) * P(A)] / P(B)  
Data for Bayes’ theorem : 
# Probability Dataset for Customer Purchase Analysis 
# P(A): Probability that a customer is Premium 
P_A = 0.40 
# P(B): Probability that a customer makes a purchase 
P_B = 0.62 
# P(B|A): Probability that a Premium customer makes a purchase 
P_B_given_A = 0.80 
● Simulate a binomial distribution for 20 trials 
Data for Binomial distribution: 
# Binomial Distribution Parameters - n = number of trials, p = probability of success 
n_trials = 20 
success_prob = 0.65 
● Generate a normal distribution and uniform distribution for the following parameters 
Data for above activity: 
# Distribution Parameters 
normal_mean = 50 
normal_std = 10 
uniform_low = 0 
uniform_high = 1 

Task 3 – Descriptive Statistics 

Statistical Dataset  
sales_data = [120, 135, 150, 145, 160, 155, 170, 165, 180, 175, 
190, 200, 210, 195, 185, 175, 165, 155, 145, 135] 

Activity: 
Using NumPy / Pandas / statistics library: 
● Compute mean, median, and mode of sales_data 
● Calculate range, variance, and standard deviation 
● Measure skewness and kurtosis 
● Interpret whether the dataset is symmetric, positively skewed, or negatively skewed 



