# inueron_python_assignment
Inueron Python 
# Python Basics Assignment 1

## 1. Identify values and expressions

* `*` → expression (mathematical operator)
* `'hello'` → value (string)
* `-87.8` → value (floating-point number)
* `-` → expression (mathematical operator)
* `/` → expression (mathematical operator)
* `+` → expression (mathematical operator)
* `6` → value (integer)

## 2. Difference between string and variable

* **String:** A sequence of characters enclosed in quotes, e.g., `'hello'`.
* **Variable:** A name that stores a value, e.g., `x = 10`. Variables can hold strings, numbers, or other data types.

## 3. Three different data types

1. **Integer (`int`)** – Whole numbers, e.g., `5`, `-10`
2. **Floating-point (`float`)** – Decimal numbers, e.g., `3.14`, `-0.5`
3. **String (`str`)** – Text data enclosed in quotes, e.g., `'Python'`

## 4. Expression: components and purpose

* **Components:** Values, variables, and operators.
* **Purpose:** Expressions are evaluated to produce a single value, e.g., `2 + 3` evaluates to `5`.

## 5. Difference between an expression and a statement

* **Expression:** Produces a value, e.g., `2 + 3`
* **Statement:** Performs an action but may not produce a value, e.g., `spam = 10`

## 6. Value of `bacon`

```python
bacon = 22
bacon + 1
```

* `bacon` still contains `22`. To update, assign back: `bacon = bacon + 1`

## 7. Values of terms

* `'spam' + 'spamspam'` → `'spamspamspam'`
* `'spam' * 3` → `'spamspamspam'`

## 8. Validity of variable names

* `eggs` is valid because it starts with a letter.
* `100` is invalid because variable names cannot start with a number.

## 9. Functions to convert data types

* **`int()`** → converts to integer
* **`float()`** → converts to floating-point number
* **`str()`** → converts to string

## 10. Fixing the concatenation error

Expression:

```python
'I have eaten ' + 99 + ' burritos.'
```

* **Reason for error:** Cannot concatenate a string with an integer.
* **Fix:** Convert the integer to a string:

```python
'I have eaten ' + str(99) + ' burritos.'
```


# Python Basics Assignment 2

## 1. Two values of the Boolean data type

* True and False (first letter capitalized)

## 2. Three Boolean operators

1. and → True if both conditions are True
2. or → True if at least one condition is True
3. not → Returns the opposite of a Boolean value

## 3. Truth tables

**AND operator (and)**

| A     | B     | A and B |
| ----- | ----- | ------- |
| True  | True  | True    |
| True  | False | False   |
| False | True  | False   |
| False | False | False   |

**OR operator (or)**

| A     | B     | A or B |
| ----- | ----- | ------ |
| True  | True  | True   |
| True  | False | True   |
| False | True  | True   |
| False | False | False  |

**NOT operator (not)**

| A     | not A |
| ----- | ----- |
| True  | False |
| False | True  |

## 4. Values of expressions

1. (5 > 4) and (3 == 5) → False
2. not (5 > 4) → False
3. (5 > 4) or (3 == 5) → True
4. not ((5 > 4) or (3 == 5)) → False
5. (True and True) and (True == False) → False
6. (not False) or (not True) → True

## 5. Six comparison operators

1. == → equal to
2. != → not equal to
3. > → greater than
4. < → less than
5. > = → greater than or equal to
6. <= → less than or equal to

## 6. Equal to vs Assignment operators

* Equal to (==) → used in a condition, e.g., if x == 5:
* Assignment (=) → used to assign a value to a variable, e.g., x = 5

## 7. Three blocks in the code

* Block 1: Code under if spam == 10:
* Block 2: Code under if spam > 5:
* Block 3: Code under else:

## 8. Conditional printing code

if spam == 1:
print("Hello")
elif spam == 2:
print("Howdy")
else:
print("Greetings!")

## 9. Keys to stop an endless loop

* Ctrl + C

## 10. Difference between break and continue

* break → exits the loop completely
* continue → skips the current iteration and moves to the next

## 11. Difference between range(10), range(0, 10), range(0, 10, 1)

* All generate numbers 0 to 9
* range(10) → starts at 0 by default
* range(0, 10) → explicitly starts at 0
* range(0, 10, 1) → explicitly sets step to 1

## 12. Print numbers 1 to 10

**Using for loop:**
for i in range(1, 11):
print(i)

**Using while loop:**
i = 1
while i <= 10:
print(i)
i += 1

## 13. Calling bacon() function inside spam module

import spam
spam.bacon()

