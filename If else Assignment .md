# Q1.Take a number from the user and check whether it is positive or negative.


```python
num = int(input("Enter your number:"))


if num > 0:
    print("positive number")
    
elif num < 0:
    print("negative number")
else:
    print("Zero")
    

```

    Enter your number: 5
    

    positive number
    

# Q2. Take a number and check whether it is even or odd. Code:


```python
num = int(input("Enter your number: "))

if num % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

    Enter your number:  4
    

    Even number
    

# Q3. Take a number and check whether it is greater than 10 or not.


```python
num  = int(input("Enter your number: "))

if num > 10:
    print("number is greater than 10")
else:
    print("number is not greater than 10")
```

    Enter your number:  8
    

    number is not greater than 10
    

# Q4. Take age as input and check whether the person is eligible to vote.


```python
age = int(input("Enter your age: "))

if age >= 18:
   print("Eligible to vote")
else:
   print("Not Eligible to vote")
```

    Enter your age:  17
    

    Not Eligible to vote
    

# Q5. Take marks as input and check whether the student passed or failed (passing marks = 40).


```python
marks = int(input("Enter your marks: "))

if marks >= 40:
    print("Pass")  
else:
  print("fail")
    
          
```

    Enter your marks:  47
    

    Pass
    

# Q6. Take two numbers and print which one is greater.


```python
num1 = int(input("Enter your first number: "))
num2 = int(input("Enter your second number: "))

if num1> num2:
           print("first number is greater")
elif num2> num1 :
      print("second number is greater")
else:
    print("both numbers are equal")
```

    Enter your first number:  45
    Enter your second number:  78
    

    second number is greater
    

# Q7. Take a number and check whether it is divisible by 5.


```python
num = int(input("Enter a number: "))

if  num % 5 == 0:
    print("Divisible by 5")
else:
    print("Not Divisible by 5")
```

    Enter a number:  9
    

    Not Divisible by 5
    

# Q8. Take a number and check whether it is zero or not.


```python
num  = int(input("Enter a number: "))

if num == 0:
    print("Number is zero")
else:
    print("Number is Not Zero")
```

    Enter a number:  6
    

    Number is Not Zero
    

# Q9. Take three numbers and find the largest among them.


```python
num1 = int(input("Enter your first number: "))
num2 = int(input("Enter your second number: "))
num3 = int(input("Enter your third number: "))
if num1 >= num2 and num1 >= num3:
    print("first number is largest")
elif num2 >= num1 and num2 >= num3:
    print("second number is largest")
else:
    print("third number is largest")
```

    Enter your first number:  67
    Enter your second number:  89
    Enter your third number:  45
    

    second number is largest
    

# Q10. Take a year as input and check whether it is a leap year.


```python
year = int(input("Enter a year: "))
if year % 400 == 0:
    print("Leap year")
elif year % 100 == 0:
    print("Not a leap year")
elif year % 4 == 0:
    print("Leap year")
else:
    print("Not a leap year")
```

    Enter a year:  1890
    

    Not a leap year
    

# Q11. Take marks and assign grade.
# Conditions:
# - 90 and above → A
# - 75 to 89 → B
# - 50 to 74 → C
# - Below 50 → Fail


```python
marks = int(input("Enter your marks: "))

if marks >= 90:
    print("Grade A")
elif  marks >= 75:
    print("Grade B")
elif marks >= 50:
    print("Grade C")
else:
    print("Fail")
```

    Enter your marks:  89
    

    Grade B
    

# Q12. Take a character as input and check whether it is a vowel or consonant.


```python
char = (input("Enter a character: "))

if char.lower() in "aeiou" and len(char) == 1:
    print("Vowel")
elif char.isalpha() and len(char) == 1:
    print("Consonant")
else:
    print("Please enter a single alphabet")
```

    Enter a character:  e
    

    Vowel
    

# Q13. Take two numbers and find the smallest among them.


```python
num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

if num1 < num2:
           print("first number is smallest")
elif num2 < num1:
    print("Second number is smallest")
else:
   print("Both numbers are equal")
```

    Enter first number:  89
    Enter second number:  56
    

    Second number is smallest
    

# Q14. Take a number and check whether it is a multiple of both 3 and 7.


```python
num = int(input("Enter a number: "))

if num % 3 == 0 and num % 7 == 0:
    print("Multiple of both 3 and 7")
else:
    print("Not a Multiple of both 3 and 7")
```

    Enter a number:  21
    

    Multiple of both 3 and 7
    

# Q15. Create a simple calculator.
# Take two numbers and an operator (+, -, *, /).
# Perform operation based on user input.


```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

operator = input ("Enter operator (+,-,*,/): ")

if operator == "+":
    print("Addition =", num1 + num2)
     
elif operator == "-":
    print("Subtarction =", num1 - num2)
    
elif operator == "*":
    print("Multiplication =", num1 * num2)
    
elif operator == "/":
    if num2 != 0:
        print("Division =", num1 / num2)
    else:
      print("Cannot divide by zero")

else:
   print("Invaild operator")
    
```

    Enter first number:  90
    Enter second number:  67
    Enter operator (+,-,*,/):  /
    

    Division = 1.3432835820895523
    


```python

```
