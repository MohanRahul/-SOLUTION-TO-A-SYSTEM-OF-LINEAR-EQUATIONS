# -SOLUTION-TO-A-SYSTEM-OF-LINEAR-EQUATIONS
## Aim:
To write a python program to find a solution to a system of linear equations.
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: 
Import the numpy module to use the built-in functions for calculation
### Step 2: 
Prepare the lists from each linear equations and assign in np.array()
### Step 3: 
Using the np.linalg.solve(), we can find the solutions.
### Step 4: 
End the program
## Program:
import os 

os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np

A=np.array([[1,3],[2,5]])

B=np.array([5,-3])

C=np.linalg.solve(A,B)

print(C)

## Output:
<img width="728" height="748" alt="image" src="https://github.com/user-attachments/assets/adefff16-9e01-4dbf-a776-8cfa11f85258" />

## Result: 
Thus the solutions for the linear equations are successfully solved using python program

