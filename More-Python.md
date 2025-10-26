# Further Practice with Python

Let's try out a few more things with ```Python``` programming in JupyterLab!

## Variables and Code Comments

Open a new JupyterLab notebook (hit the "+" and choose the CompPhys kernel on ```timur```). 

You can define variables, e.g. by:

```python
eggs = 3
text1 = "Break the"
```

These are now "saved" in memory. You can now print the ```eggs``` or ```text1``` variables via:

```python
print(eggs)
print(text1)
print(text1, eggs) 
```

The last line will print them with a space in between. 

You can also add comments to your code, to help others understand your code, and help *you* down the line remember what you did! Anything that starts with a ```#``` is *not* read by the Python interpreter. Comments are *very* important, and you should include them, even if the code is simple! 

```python
text2 = "eggs" # comments are written this way in Python
```

You can also use Python as a calculator:

```python
eggs2 = 2
total_eggs = eggs + eggs2 # now total_eggs is 5!
print('the total number of eggs is', total_eggs)
print('the square of the total number of eggs is', total_eggs**2)
print(8/5)
print(9**2)
# etc.
```

# Strings 

Strings are simply pieces of text. You can define them either with double or single quotation marks, '' or "".

```python
string1 = "Hello Whimsical World of Pythonic Physics!"
```

You can access an *element* of a string by indexing them. E.g. if you want the *first* (zeroth) element:

```python
print('The zeroth element of string1 is', string1[0])
```

Counting in Python starts at 0. You can check the length of a string using ```len()```:

```python
print('The length of string1 is', len(string1))
```

Therefore, you can access 42 elements of ```string1```. Since we start at zero in Python, the last element will be 41:

```python
print('The last element of string1 is', string1[41])
```

In Python, you can also count the elements from the *right* by using negative numbers:

```python
print('The last element of string1 is', string1[-1])
```

This allows you to access the last element without knowing the length of the string a priori. 

You can keep counting from the right, e.g. the penultimate element of ```string1``` would be: 

```python
print('The penultimate element of string1 is', string1[-2])
```

You can also *slice* strings by using ":" as follows:

```python
print('The first three elements of string1 are:', string1[0:3])
```

This will print elements 0, 1, 2, so the *last* number in the slicing operation is excluded. 

## Lists

Lists are used to group together values. They are written as a list of comma-separated values (items) between square brackets. They may contain items of different types but usually the items all have the same type.

Let's define the list of squares of the first five integers:

```python
squares = [1, 4, 9, 16, 25]
```

You can index lists the same way you index strings, e.g. the item with position 3 (i.e. the fourth item) is:

```python
print('The fourth item in squares is', squares[3])
```

You can also count from the right, and slice:

```python
print('The last element of squares is', squares[-1])
print('The first three elements of squares are', squares[0:3])
```

List also support operations like concatenation: 

```python
extended_squares = squares + [36, 49, 64, 81, 100]
print(extended_squares)
```

Unlike strings, which are immutable, lists are a mutable type, i.e. it is possible to change their content:

```python
cubes = [1, 8, 27, 65, 125]  # something's wrong here
4 ** 3  # the cube of 4 is 64, not 65!
```

Let's replace the wrong value:

```python
cubes[3] = 64  # replace the wrong value
print(cubes)
```

You can also add new items at the end of the list, by using the ```list.append()``` method:

```python
cubes.append(216)  # add the cube of 6
cubes.append(7 ** 3)  # and the cube of 7
print(cubes)
```

You can also use ```len()``` to check the length of lists:

```python
print(len(cubes))
```

## Exercise 

Define a list of five fruit that you like, and print the last and second to last element. Show that the length is indeed five. 



