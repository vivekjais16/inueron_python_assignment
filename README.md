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
