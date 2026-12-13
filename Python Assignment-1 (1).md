# Q 1. What is Python, do you know who created Python?

# Python is a high-level, interpreted, and general-purpose programming language. It is easy to learn, read, and write.
# Python is used to create websites, software, games, and AI applications.
# Python was created by Guido van Rossum in the late 1980s in the Netherlands.

# Q 2. Tell me when was the first version of python released? What is the current version of Python.

# The first version of Python was released on 20 February 1991.
# . First version: Python 0.9.0
# . Creator: Guido van Rossum
# . Current stable series (December 2026): Python 3.14

# Q 3. Where is Python being used? Tell me the areas.

# Python is used in many fields because it is simple and powerful.
# 1. Web Development: To create websites and web applications.
# 2. Data Science: To analyze and understand data.
# 3. Artificial Intelligence (AI): To create intelligent applications.
# 4. Machine Learning: To train computers using data.
# 5. Automation: To perform repetitive tasks automatically.
# 6. Game Development: To create simple games.
# 7. Cybersecurity: To develop security and testing tools.
# 8. Desktop Applications: To create computer software.
# 9. Scientific Computing: To perform scientific calculations.
# Examples: YouTube, Instagram, and Dropbox use Python in parts of their systems.

# Q 4. What is PEP 8,and why do developers use it?

# PEP 8 stands for Python Enhancement Proposal 8.
# It is a style guide that tells programmers how to write clean and readable Python code.
# Why developers use PEP 8:
# 1. It makes code easy to read.
# 2. It improves code quality.
# 3. It helps developers work together.
# 4. It makes code easier to maintain.

# Q 5. What is pip and why do we use it?


# pip is the package installer for Python.
# It is used to install, update, and remove Python packages.
# Why we use pip:
# 1. To install external libraries.
# 2. To manage Python packages.
# 3. To save development time.

# Q 6. What is the difference between high-level and low-level languages? Give an example of each.

# | High-Level Language |      	   
# Easy to understand	            
# Similar to human language	       
# Easier to write and maintain
# Example: Python, Java
#
# | Low-Level Language |
# Difficult to understand
# Closer to machine instructions
# Requires more hardware knowledge 
# Example: Assembly language

# High-level example (Python):
# print("Hello")
#
# Low-level example (Assembly):
# MOV AX, 5

# Q 7. What is the difference between an interpreted language and a compiled language? Explain with examples.

# An interpreted language executes code using an interpreter or runtime environment.
# A compiled language is generally translated into machine code before execution.
# | Interpreted Language |	
# Uses an interpreter/runtime	
# Often runs through a virtual machine	
# Example: Python
# Python example:
# print("Welcome")
#
# | Compiled Language |
# Uses a compiler
# Often produces a native executable
# Example: C, C++
# C example:
# #include <stdio.h>
# int main() {
#     printf("Welcome");
#     return 0;
# }

    

# Q 8. What is the difference between statically typed and dynamically typed language? Explain with examples.

# Statically Typed Language: Variable types are checked before the program runs.
# Dynamically Typed Language: Types are checked while the program runs, and variables can refer to different types of values.
# Statically Typed	
# Types checked before execution	
# Usually requires type declarations or inference	
# Example: Java, C
# Dynamically Typed
# Types checked at runtime
# Types checked at runtime
# Example: Python, JavaScript
#
# Python example:
# x = 10
# x = "Hello" 
# print(x)
# Output:
# Hello
# Java example:
# int x = 10;


# Q 9. What is the difference between strongly typed and weakly typed language? Explain with examples.

# Strongly Typed Language: Does not automatically mix incompatible data types in many operations.
# Weakly Typed Language: Allows more automatic conversions between different data types.
# Strongly Typed	
# Strict about incompatible types	
# Example: Python
# Python example:
# x = 10
# y = "20"
# print(x + y)
# Output: TypeError
# | Weakly Typed |
# Allows more automatic conversions
# Example: JavaScript 
# JavaScript example:
# let x = 10;
# let y = "20";
# console.log(x + y);
# Output: 1020 


# Q 10. How does CPython run a Python program end to end?
# Explain Each One

# a) Source File?

# b) Byte code
# (.pyc
# file)?

# c)  PVM?
 
# d) __pycach__?

# CPython is the standard and most commonly used implementation of Python. It converts Python source code into bytecode and then executes that bytecode using the Python Virtual Machine (PVM).

                    Python Source Code
                      program.py  
                            |
                   CPython Compiler
                 Converts source into bytecode
                            |
                        Bytecode 
                  May be cached as a .pyc file
                            |
                  Python Virtual Machine (PVM)
                      Executes bytecode
                            |
                      Program Output

# a) Source File
# A source file contains Python code written by a programmer. 
# Python source files have the .py extension. 
# Example:
# # hello.py
# print("Hello Python")
# 
# b) Bytecode (.pyc file)
# Bytecode is an intermediate form of Python code.
# CPython compiles source code into bytecode before executing it. 
# Bytecode can be saved in a .pyc file so Python can reuse it later.

# c) PVM (Python Virtual Machine)
# PVM stands for Python Virtual Machine.
 
# It is responsible for executing Python bytecode.
# It reads bytecode instructions and performs the required operations.

# d) __pycache__
# __pycache__ is a folder created by Python to store cached bytecode files. 
# It helps Python load imported modules faster.
 
# Example:
# project/
#     main.py
#     student.py
#     __pycache__/
#         student.cpython-314.pyc
# 

# Q 11. Why do we say that  CPython is compiled as well as interpreted language?

# CPython is called both compiled and interpreted because it uses two steps to execute Python code.
# 1. Compilation: Python source code is compiled into bytecode.
# 2. Interpretation: The Python Virtual Machine executes the bytecode.
# Example:
# a = 10
# b = 20
# print(a + b) 
# Output: 30

# Q 12. What are the differences among CPython, PyPy, Jython, and IronPython? Explain with examples.

# These are different implementations of the Python programming language.
# | Implementation |	
# CPython	               
# PyPy	              
# Jython	            
# IronPython	            
#
# | Explanation |
# Standard Python implementation, mainly written in C
# Python implementation with a JIT compiler, often faster for some programs 
# Python implementation that runs on the Java Virtual Machine(JVM)
#  Python implementation that works with the .NET platform
# Examples:
 
# 1. CPython
# print("Hello from CPython") 
# Used for general Python programming.
# 
# 2. PyPy
# print("Hello from PyPy") 
# Used when faster execution is needed for suitable programs.
# 
# 3. Jython
# from java.lang import SystemSystem.out.println("Hello") 
# Used to work with Java libraries.
# 
# 4. IronPython
# import SystemSystem.Console.WriteLine("Hello")
# Used to work with .NET libraries.

# Q 13. What are variables and keywords in Python? Tell me Five Naming rule of variable in Python.

# Variables
# A variable is a name used to store or refer to a value in a program.
# Example:
# name = "Rahul"age = 20marks = 85
# Here, name, age, and marks are variables.
#     
# Keywords
# Keywords are reserved words in Python that have special meanings.
# We cannot use keywords as normal variable names.
# 
# Examples:
# if, else, for, while, True, False, class, def, return
# 
# Five variable naming rules
# 1. A variable name must start with a letter or underscore (_).
# 2. It cannot start with a number.
# 3. It can contain letters, numbers, and underscores.
# 4. It cannot be a Python keyword.
# 5. Variable names are case-sensitive (age and Age are different).
# Example:
# student_name = "Aman"_age = 18marks1 = 90
# 
# Invalid examples:
# 1name = "Aman"student-name = "Aman"class = 10

# Q 14. What are Python's common built-in data types? Name all.

# Python has several built-in data types used to store different kinds of values.
# Python Built-in Data Types

# | Category | Data Type | Example |
# | Numeric | int | 10 |
# | Numeric | float | 10.5 |
# | Numeric | complex | 2 + 3j |
# | Text | str | "Hello" |
# | Sequence | list | [1, 2, 3] |
# | Sequence | tuple | (1, 2, 3) |
# | Sequence | range | range(5) |
# | Mapping | dict | {"name": "Aman"} |
# | Set | set | {1, 2, 3} |
# | Set | frozenset | frozenset({1, 2}) |
# | Boolean | bool | True |
# | Binary | bytes | b"Hello" |
# | Binary | bytearray | bytearray(5) |
# | Binary | memoryview | memoryview(b"Hi") |
# | None | NoneType | None |
# 
# Example:
# a = 10b = 12.5c = "Python"d = [10, 20, 30]e = Trueprint(type(a))print(type(c))# 

# Output:
# <class 'int'>
# <class 'str'>

# Q 15. Explain Naming conventions. How should Python variables, functions, classes, and constants be named? Explain snake_case, camelCase, PascalCase, and UPPER_SNAKE_CASE (SCREAMING_SNAKE_CASE).

# Naming conventions are rules or guidelines used to give meaningful and readable names to variables, functions, classes, and constants.
# 1. snake_case
# Words are written in lowercase and separated by underscores.
# 
# Used for variables and functions in Python.
# student_name = "Rahul"def student_details():    print("Student Details")
# 
# 2. camelCase
# The first word starts with a lowercase letter, and the next words start with capital letters.
# studentName = "Rahul"totalMarks = 450
# 
# 3. PascalCase
# Every word starts with a capital letter.
# 
# Used for class names in Python.
# class StudentDetails:    pass
# 
# 4. UPPER_SNAKE_CASE (SCREAMING_SNAKE_CASE)
# All letters are uppercase, and words are separated by underscores.
# 
# Used for constants.
# PI = 3.14MAX_SPEED = 100
# 
# Python naming recommendations:
# | Item     | Convention	       |  Example |
# | Variable |  snake_case	   |  student_age |
# | Function |  snake_case	   |  calculate_marks()|
# | Class	   |  PascalCase	   |  StudentDetails |
# | Constant |  UPPER_SNAKE_CASE |	MAX_VALUE |

# Q 16. What is the difference between type () and isinstance()? Explain with examples.

# Both type() and isinstance() are used to check data types in Python.
# type(): Returns the exact type of an object.
# isinstance(): Checks whether an object belongs to a given type or its subclasses.
# Example of type():
# x = 10print(type(x))
# Output:
# <class 'int'>
# 
# Example of isinstance():
# x = 10print(isinstance(x, int))print(isinstance(x, str))
# Output:
# True
# False
# 
# Difference:
# - type() returns the object's type.
# - isinstance() returns True or False.
# - isinstance() also supports inheritance checks.

# Q 17. What is the walrus operator (: =)?

# The walrus operator (:=) is an assignment expression operator introduced in Python 3.8.
# It allows us to assign a value to a variable inside an expression.
# 
# Example:
# if (n := 10) > 5:    
# print(n)
# Output:
# 10

# Q 18. What is the difference between == and is Operator? Explain with examples.

# == (Equality Operator): Checks whether two values are equal.
# is (Identity Operator): Checks whether two variables refer to the exact same object in memory.
# 
# Example of ==:
# a = [1, 2, 3]b = [1, 2, 3]
# print(a == b)
# Output:
# True
# 
# Example of is:
# a = [1, 2, 3]b = [1, 2, 3]
# print(a is b)
# Output:
# False

# Q 19. What is the difference between / and // in Python? Explain with positive and negative examples.

# / (Division Operator): Performs normal division and returns a floating-point result.
# // (Floor Division Operator): Divides two numbers and rounds the result down to the nearest integer (when both operands are integers).
# Positive examples
# print(10 / 3)
# print(10 // 3)
# Output:
# 3.3333333333333335
# 3
# Negative examples
# print(-10 / 3)
# print(-10 // 3)
# Output:
# -3.3333333333333335
# -4 

# Important: Floor division rounds toward negative infinity, not toward zero.
# | Expression    | Result|
# | 10 /2	      | 5.0 |
# | 10 // 2	      |  5 |
# | 7 // 2	      |  3 |
# | -7 // 2	      |-4 |
# | 7 // -2	     | -4 |

# Q 20. What is the difference between implicit and explicit type conversion? Explain with examples.

# Type conversion means changing a value from one data type to another.
# 1. Implicit Type Conversion
# Python automatically converts one data type into another when needed.
# Example:
# a = 10
# b = 2.5
# c = a + bprint(c)
# Output:
# 12.5
# 2. Explicit Type Conversion
# The programmer manually converts a value using functions such as int(), float(), or str().
# Example:
# a = "100"
# b = int(a)print(b + 50)
# Output:
# 150 

# Difference:
# | Implicit Conversion          |   | Explicit Conversion |  
# | Done automatically by Python	|  | Done manually by programmer |
# | No conversion function needed |	|     Uses int(), float(), et.|
# | Example: int + float	       |   |  "Example: int(""10"")" |

# Q 21. What are membership, identity, logical, and bitwise operators. Tell me the name of all.


# 1. Membership Operators
# Membership operators check whether a value exists inside a sequence or collection.
# Operators: in, not in
# numbers = [10, 20, 30]
# print(20 in numbers)
# print(40 not in numbers)
# Output:
# True
# True
# 2. Identity Operators
# Identity operators check whether two variables refer to the same object.
# Operators: is, is not
# a = [1, 2]
# b = aprint(a is b)
# print(a is not b)
# Output:
# True
# False
# 3. Logical Operators
# Logical operators combine or reverse conditions.
# Operators: and, or, not
# a = 10b = 20
# print(a < b and b > 15)
# print(a > b or b > 15)
# print(not(a > b))
# Output:
# True
# True
# True
# 4. Bitwise Operators
# Bitwise operators perform operations on the binary bits of integers.
# | Operator |  | Name	    |  | xample   |
# | &	      |   | Bitwise AND	|  | 5 & 3 |
# | \|	  |   | Bitwise OR	|  | 5 \| 3 |
# | ^	      |   | Bitwise XOR	|  | 5 ^ 3 |
# | ~	      |   |  Bitwise NOT | |    ~5 |
# | <<	  |   |  Left Shift	 | |   5 << 1 |
# | >>	  |   |  Right Shift | |    5 >>  |
# Example:
# a = 5b = 3
# print(a & b)
# print(a | b)
# print(a ^ b)
# print(~a)
# print(a << 1)
# print(a >> 1)
# Output:
# 1
# 7
# 6
# -6
# 10
# 2

# Q 21.a) How does a chained comparison such as a < b < c work?

# A chained comparison allows us to check multiple conditions in a single expression.
# Example:
# a = 5
# b = 10
# c = 15
# print(a < b < c)
# Output:
# True
# It works like:
# print(a < b and b < c)





# Q 22. What are operator precedence and associativity in Python? Explain how they determine the order in which operators are evaluated, with examples.


# Operator Precedence
# Operator precedence decides which operator is evaluated first when an expression contains multiple operators.
# Example:
# result = 10 + 5 * 2
# print(result)
# Output:
# 20
# Explanation:
# Multiplication (*) has higher precedence than addition (+).
# So Python first calculates:
# 5 * 2 = 10
# 10 + 10 = 20 

# Operator Associativity
# Associativity decides how operators of the same precedence are grouped.
# Most arithmetic operators are left-associative.
# Example:
# print(20 - 10 - 5)
# Output:
# 5
# Explanation:
# Python groups the expression from left to right.
# (20 - 10) - 5
# 10 - 5 = 5
# Right-to-left associativity
# The exponentiation operator (**) is right-associative.
# Example:
# print(2 ** 3 ** 2)
# Output:
# 512 

# Explanation:
# 2 ** (3 ** 2)
# 2 ** 9 = 512 

# Operator Precedence Table
# The following table shows common Python operators from higher to lower precedence.
# | Priority    | | erators	                      |  | Description              
# | 1	       | |    ()	                      |  | Parentheses / grouping
# | 2	       | |  **	                          |  | Exponentiation
# | 3	       | | +x, -x, ~x	                  |  |  Unary operators
# | 4	       | |  /, //, %	                  |  |   Multiplication, division
# | 5	       | |  +, -	                      |  |   Addition, subtraction
# | 6	       | |  <<, >>	                      |  |   Bitwise shifts
# | 7	       | |    &	                          |  |    Bitwise AND
# | 8	       | | ^	                          |  |     Bitwise XOR
# | 9	       | |   \|	                          |  |     Bitwise OR
# | 10	       | |      ==, !=, <, >, <=, >=, is, |  |    Comparisons, identity, membership
# | 11	       | |      not	                      |  |      Logical NOT   
# | 12	       | |      and	                      |  |     Logical AND  
# | 13	       | |     or	                      |  |      Logical OR 
#                     
# Example using parentheses:
# a = (10 + 5) * 2
# print(a)
# Output:
# 30


```python

```
