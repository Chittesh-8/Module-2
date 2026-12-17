## CHITTESH R (26018514)

# 1. Built-in Functions - Binary Conversion in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 💻 Program
```py
a=16
print(bin(a))
```

## Output
![Output](images/m2_p1.png)

## Result
Successfully wrote a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

# 2. Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 💻 Program
```py
def result(a,b):
    print(a%b)

a=int(input())
b=int(input())
result(a,b)
```

## Output
![Output](images/m2_p2.png)

## Result
Successfully wrote a Python program that defines a function to compute and print the **modulo** of two values.

# 3. Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 💻 Program
```py
a=int(input())
b=int(input())
f=lambda a,b: a+b
print(f(a,b))
```

## Output
![Output](images/m2_p3.png)

## Result
Successfully wrote a Python program using a **lambda function** to add two numbers.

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

# 5. Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0.
4. Use a `while` loop to reverse the digits.
5. Compare `rev` with `num` and print whether it is a palindrome.

## 💻 Program
```py
num=int(input())
temp=num
rev=0
while temp>0:
    rev=(10*rev)+temp%10
    temp=temp//10
if rev==num:
    print("Palindrome")
else:
    print("Not a Palindrome")
```

## Output
![Output](images/m2_p5.png)

## Result
Successfully wrote a Python program to check whether a given number is a **palindrome** using loops.
