# 1. Create a string "Python Programming" and print only "Programming" using slicing


```python
text = "python programming"
print(text[7:])

```

    programming
    

# 2. From "Hello World", print "World" using negative indexing.



```python
text = "hello world"
print(text[-5:])
```

    world
    

# 3. Given text = "Developer", print every second character using slicing.



```python
text = "Developer "
print(text[::2])
```

    Dvlpr
    

# 4. Reverse the string "OpenAI" using slicing


```python
text ="OpenAI"
print(text[::-1])
```

    IAnepO
    

# 5. Extract "gram" from "Programming" using slicing.


```python
text = "programming"
print(text[3:7])

```

    gram
    

# 6.Given text = "Data Science", replace "Science" with "Analysis".


```python
text ="Data Science"
New_text =text.replace("Science","Analysis")
print(New_text)
```

    Data Analysis
    

# 7. Convert "python is fun" into uppercase and store it in a new variable.


```python
text = "python is fun"
print(text.upper())
```

    PYTHON IS FUN
    

# 8. Convert "WELCOME" into lowercase and print it.


```python
text ="WELCOME"
print(text.lower())

```

    welcome
    

# 9.Count how many times "e" appears in "experience".


```python
text = "experience"
print(text.count("e"))

```

    4
    

# 10. Find the index of "a" in "banana" (first occurrence).


```python
text = "banana"
print(text.find("a"))
```

    1
    

# 11. Remove leading and trailing spaces from " Hello Python ".


```python
text ="Hello Python"
print(text.strip())
```

    Hello Python
    

# 12.Replace all spaces in "I love coding" with _.


```python
text ="i love coding"
print(text.replace(" ","_"))
```

    i_love_coding
    

# 13. From "ABCDEFGHIJ", extract "CDEFG" using slicing.


```python
text = "ABCDEFGHIJ"
print(text[2:7])
```

    CDEFG
    

# 14.Print the last 4 characters of "JavaScript"


```python
text ="JavaScript"
print(text[-4:])
```

    ript
    

# 15. From "FullStack", print characters from index 1 to second last.


```python
text = "FullStack"
print(text[1:-1])
```

    ullStac
    

# 16. Create variables: name = "Aman", age = 25. Use f-string to print "My name is Aman and I am 25 years old".


```python
name = "Aman"
age = "25"
print(f"My Name is {name} and I am {age} years old")


```

    My Name is Aman and I am 25 years old
    

# 17. Create variables: apples = 3, bananas = 2. Use format() to print "I have 3 apples and 2 bananas".


```python
apples = 3
bananas = 2
print("I have {} and {}".format(apples,banana))
```

    I have 3 and 2
    

# 18. Print the string: This is "Python" using escape characters.


```python
print("This is \"python\"")
```

    This is "python"
    

# 19. Create a multi-line string for an address using triple quotes.


```python
address = """Rahul kumar 
Delhi
India"""
print(address)
```

    Rahul kumar 
    Delhi
    India
    

# 20. Print a string with a new line using \n.


```python
print("Hello\npython")
```

    Hello
    python
    

# 21. Convert "hello world" into "Hello World" using string methods.


```python
text = "hello world"
print(text.title())
```

    Hello World
    

# 22. Swap the case of "PyThOn".


```python
text = "PyThOn"
print(text.swapcase())
```

    pYtHoN
    

# 23. Find the length of "Artificial Intelligence".


```python
text = "Artificial Intelligence"
print(len(text))
```

    23
    

# 24. From "MachineLearning", extract "Learning" using slicing.


```python
text = "MachineLearning"
print(text[7:])
```

    Learning
    

# 25. Print characters from index 2 to 8 in "DataAnalytics".


```python
text = "DataAnalytics"
print(text[2:9])
```

    taAnaly
    

# 26. Replace "2024" with "2025" in "Happy New Year 2024".


```python
text = "Happy New Year 2024"
print(text.replace("2024","2025"))

```

    Happy New Year 2025
    

# 27. Find the position of "@" in "user@gmail.com".


```python
email = "user@gmail.com"
print(email.find("@"))

```

    4
    

# 28. Convert "123" (string) into integer.


```python
text = "123"
number = int(text)

print(number)
print(type(number))
```

    123
    <class 'int'>
    

# 29. Convert integer 456 into string and concatenate with "Number: ".


```python
number = "456"
text = str(number)
print("Number:" + text)

```

    Number:456
    

# 30. Remove all occurrences of "a" from "banana" using string methods.


```python
text = "banana"
print(text.replace("a",""))
```

    bnn
    


```python

```
