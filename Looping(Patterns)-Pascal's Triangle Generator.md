# 4. Looping(Patterns)-Pascal's Triangle Generator in Python

## 🎯 Aim
To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

## 🧠 Algorithm
1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula `C(n, k) = n! / (k! * (n-k)!)`.
5. Print all rows of Pascal's Triangle.
6. End the program.

## 💻 Program
```py
from math import factorial
n=int(input())
for i in range(n):
    for j in range(n-i+1):
        print(end=" ")
    for j in range(i+1):
        print(factorial(i)//(factorial(j)*factorial(i-j)), end=" ")
    print()
```

## Output
![Output](images/m2_p4.png)

## Result
Successfully wrote a Python program that generates **Pascal's Triangle** for the given number of rows.
