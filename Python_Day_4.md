


### Common Function Terminology (Single Code Example)

- **Called Function (Callee):** The function that is defined and executed when invoked (`calculate_total`).
- **Calling Function (Caller):** The function (or main script block) that invokes/calls another function (`generate_bill`).
- **Formal Parameters:** The placeholder variable names listed inside the parentheses of the **function definition** (`price, tax`).
- **Actual Parameters (Arguments):** The real values passed inside the parentheses during the **function call** (`500, 50`).

```python
# 1. CALLED FUNCTION (Callee)
# 'price' and 'tax' are FORMAL PARAMETERS (placeholders receiving values)
def calculate_total(price, tax):
    total = price + tax
    return total


# 2. CALLING FUNCTION (Caller)
def generate_bill():
    item_price = 500
    gst_tax = 50

    # Calling 'calculate_total' from inside 'generate_bill'
    # 'item_price' and 'gst_tax' are ACTUAL PARAMETERS (real values passed)
    final_amount = calculate_total(item_price, gst_tax)
    print("Final Bill Amount:", final_amount)


# Main script calling 'generate_bill'
generate_bill()

```





---

# 🐍 Python Day 4: Functions, Functional Programming & Modules (2-Hour Session)

> **⏱️ 120-Minute Session Roadmap**
> - **Part 1 (0:00 – 0:30 | 30 Mins):** Functions Basics, Syntax, Advantages, Types of Functions, Arguments & `return`
> - **Part 2 (0:30 – 0:55 | 25 Mins):** Lambda (Anonymous Functions), `map()`, `filter()`, `reduce()`, Sorting & Limitations
> - **Part 3 (0:55 – 1:10 | 15 Mins):** Recursion (Concept, Base Case, Advantages & Limitations)
> - **Part 4 (1:10 – 1:40 | 30 Mins):** LEGB Scope Rule, Nested Functions, `nonlocal`, Higher-Order Functions, Closures & Decorators
> - **Part 5 (1:40 – 2:00 | 20 Mins):** Type Hints, Docstrings, Modules, Packages & `pip`

---

## Part 1: Functions, Arguments & `return` (30 Mins)

### 1. What is a Function?
- **Definition:** A function is a named, reusable block of code that performs a specific task and executes only when it is called.
- **Syntax:**
  ```python
  def function_name(parameters):
      """Optional docstring"""
      # function body
      return result
  ```
- **Advantages of Functions:**
  1. **Reusability (DRY Principle):** Write once, call multiple times without repeating code.
  2. **Modularity:** Breaks a large, complex program into smaller, manageable parts.
  3. **Easy Debugging & Maintenance:** Fixing a bug in one function updates it everywhere.
  4. **Readability:** Clean, self-documenting code structure.

---

### 2. Types of Functions in Python
1. **Built-in Functions:** Already provided by Python (`print()`, `len()`, `type()`, `sum()`, `max()`, `range()`).
2. **User-Defined Functions:** Created by programmers using the `def` keyword.
3. **Anonymous (Lambda) Functions:** Single-line nameless functions created using `lambda`.
4. **Recursive Functions:** Functions that call themselves.

---

### 3. The `return` Statement
- **Definition:** Sends a result back from the function to the caller and immediately terminates the function's execution.
- **Note:** If a function has no `return` statement, it returns `None` by default. Python functions can also return **multiple values** (as a tuple).

```python
def calculate(a, b):
    return a + b, a * b   # Returns multiple values as a tuple

total, prod = calculate(4, 5)
print("Sum:", total, "| Product:", prod)  # Sum: 9 | Product: 20
```

---

### 4. Types of Function Arguments (Important!)

#### A. Positional Arguments
Values are matched to parameters in the exact order they are passed.
```python
def greet(name, age):
    print(f"Hi {name}, you are {age} years old.")

greet("Rohan", 20)   # Order matters!
```

#### B. Keyword Arguments
Values are passed using `parameter=value` syntax, so order doesn't matter.
```python
greet(age=22, name="Ananya")
```

#### C. Default Arguments
Parameters assigned a fallback value in the function definition if no argument is passed during the call. *(Rule: Default parameters must always come after non-default parameters).*
```python
def welcome(name, course="Python"):
    print(f"{name} enrolled in {course}")

welcome("Amit")             # Uses default -> Amit enrolled in Python
welcome("Neha", "Java")     # Overrides default -> Neha enrolled in Java
```

#### D. Variable-Length Arguments (`*args` and `**kwargs`)
- **`*args` (Non-Keyword Variable Arguments):** Collects extra positional arguments into a **Tuple**.
- **`**kwargs` (Keyword Variable Arguments):** Collects extra keyword arguments into a **Dictionary**.

```python
def demo_args(*args, **kwargs):
    print("Positional (*args)  :", args)     # Tuple
    print("Keyword (**kwargs)  :", kwargs)   # Dictionary

demo_args(10, 20, 30, city="Indore", role="Student")
```

---

## Part 2: Lambda & Functional Tools (25 Mins)

### 1. Lambda Function (Anonymous / Arrow-style Function)
- **Definition:** A small, single-expression, nameless function defined using the `lambda` keyword (similar to arrow functions `=>` in JavaScript). It implicitly returns the result of its expression.
- **Syntax:** `lambda arguments : expression`

```python
# Normal function vs Lambda
square = lambda x: x ** 2
add = lambda a, b: a + b

print("Square of 5:", square(5))    # 25
print("Add 3 & 7  :", add(3, 7))     # 10
```

#### ⚠️ Limitations of Lambda Functions:
1. **Single Expression Only:** Cannot contain multiple statements, loops (`for`/`while`), or `return`/`pass` keywords.
2. **No Docstrings:** Cannot attach documentation strings directly.
3. **Reduced Readability:** Complex logic inside a `lambda` becomes hard to read and debug.

---

### 2. `map()`, `filter()`, and `reduce()`

| Function | Purpose | Syntax | Return Type |
| :--- | :--- | :--- | :--- |
| **`map()`** | Transforms **every item** in an iterable | `map(func, iterable)` | Map object (convert via `list()`) |
| **`filter()`** | Selects items where function returns `True` | `filter(func, iterable)` | Filter object (convert via `list()`) |
| **`reduce()`** | Combines all items into a **single cumulative value** | `reduce(func, iterable)` | Single value (import from `functools`) |

```python
from functools import reduce

nums = [1, 2, 3, 4, 5, 6]

# 1. map(): Double every number
doubled = list(map(lambda x: x * 2, nums))
print("Mapped (Doubled) :", doubled)    # [2, 4, 6, 8, 10, 12]

# 2. filter(): Keep only even numbers
evens = list(filter(lambda x: x % 2 == 0, nums))
print("Filtered (Evens) :", evens)      # [2, 4, 6]

# 3. reduce(): Sum of all numbers (((1+2)+3)+4...)
total = reduce(lambda a, b: a + b, nums)
print("Reduced (Sum)    :", total)      # 21
```

---

### 3. Using Lambda in Sorting (`key` parameter)
- **Use Case:** Sorting complex data like tuples or dictionaries based on a specific field.

```python
students = [("Amit", 85), ("Neha", 95), ("Raj", 78)]

# Sort by marks (index 1) in descending order
sorted_students = sorted(students, key=lambda x: x[1], reverse=True)
print("Sorted by Marks:", sorted_students)
# Output: [('Neha', 95), ('Amit', 85), ('Raj', 78)]
```

---

## Part 3: Recursion (15 Mins)

### 1. What is Recursion?
- **Definition:** A programming technique where a function **calls itself** directly or indirectly to solve smaller sub-problems of the same task.
- **Two Mandatory Parts:**
  1. **Base Case:** Stopping condition that prevents infinite recursion.
  2. **Recursive Case:** The step where the function calls itself with a smaller input.

```python
# Classic Example: Factorial (5! = 5 * 4 * 3 * 2 * 1 = 120)
def factorial(n):
    if n == 0 or n == 1:        # Base Case
        return 1
    return n * factorial(n - 1) # Recursive Case

print("Factorial of 5:", factorial(5))  # Output: 120
```

### 2. Advantages & Disadvantages of Recursion
- **Advantages:** Clean, concise code for naturally recursive problems (trees, graphs, factorial, Fibonacci, directory traversal).
- **Disadvantages:** High memory usage (each call adds a frame to the Call Stack), slower than loops due to function-call overhead, and risk of `RecursionError` (Stack Overflow) if the base case is missing or depth exceeds ~1000 calls.

---

## Part 4: Scope (LEGB), Nested Functions, Closures & Decorators (30 Mins)

### 1. Variable Scope & The LEGB Rule
When Python looks up a variable name, it searches in this exact order (**LEGB**):
1. **L — Local:** Inside the current function.
2. **E — Enclosing:** Inside enclosing (outer) functions (for nested functions).
3. **G — Global:** At the top level of the module/file (modified using `global` keyword).
4. **B — Built-in:** Python's pre-assigned names (`len`, `print`, `int`, etc.).

```python
x = "Global"

def outer():
    x = "Enclosing"
    def inner():
        x = "Local"
        print("Inside inner:", x)   # Prints "Local"
    inner()

outer()
```

---

### 2. Nested Functions & `nonlocal` Keyword
- **Nested Function:** A function defined inside another function.
- **Advantages of Nested Functions:**
  1. **Encapsulation / Data Hiding:** Inner helper functions are hidden from the outside global scope.
  2. **Helper Logic:** Keeps utility logic localized where it is needed.
  3. **Enables Closures & Decorators.**
- **`nonlocal` Keyword:** Used inside a nested function to **modify** a variable belonging to the enclosing (outer) function's scope.

```python
def counter():
    count = 0
    def increment():
        nonlocal count      # Allows modifying outer 'count'
        count += 1
        print("Count:", count)
    increment()
    increment()

counter()   # Output: Count: 1, Count: 2
```

---

### 3. Higher-Order Functions (HOF)
- **Definition:** A function that either **takes another function as an argument** OR **returns a function** as its result (e.g., `map()`, `filter()`, `sorted()`, and decorators).

```python
def shout(text):
    return text.upper()

def greet_user(func):       # Higher-Order Function accepting 'func'
    print(func("hello students!"))

greet_user(shout)           # Output: HELLO STUDENTS!
```

---

### 4. Closures
- **Definition:** A closure occurs when a **nested function remembers and accesses variables from its enclosing scope even after the outer function has finished executing**.
- **3 Conditions for a Closure:** (1) Nested function, (2) Inner function references outer variable, (3) Outer function returns the inner function.

```python
def multiplier(n):
    def multiply_by(x):
        return x * n        # Remembers 'n' even after multiplier() finishes
    return multiply_by

times3 = multiplier(3)
print("3 x 10 =", times3(10))   # Output: 30
```

---

### 5. Decorators
- **Definition:** A design pattern (built using Higher-Order Functions + Closures) that **adds extra functionality to an existing function without modifying its source code**, applied using the `@decorator_name` syntax.

```python
def my_decorator(func):
    def wrapper():
        print("--- Before function execution ---")
        func()
        print("--- After function execution ---")
    return wrapper

@my_decorator
def say_hello():
    print("Hello, Python Learners!")

say_hello()
```

---

## Part 5: Type Hints, Docstrings, Modules, Packages & `pip` (20 Mins)

### 1. Type Hints & Docstrings
- **Type Hints (Python 3.5+):** Optional annotations indicating expected parameter and return data types. Improves readability and IDE autocomplete (does not enforce errors at runtime).
- **Docstrings:** Triple-quoted strings (`"""..."""`) placed as the first line inside a function/module to document what it does. Accessible via `func.__doc__` or `help(func)`.

```python
def add_numbers(a: int, b: int) -> int:
    """Takes two integers and returns their sum."""
    return a + b

print(add_numbers(10, 20))      # 30
print(add_numbers.__doc__)      # Takes two integers and returns their sum.
```

---

### 2. Modules & Types of Modules
- **Module:** Any single `.py` file containing Python code (functions, variables, classes) that can be imported and reused in other files.
- **Types of Modules:**
  1. **Built-in Modules:** Come pre-installed with Python (`math`, `random`, `datetime`, `os`, `sys`).
  2. **User-Defined Modules:** `.py` files created by you (e.g., `my_utils.py` $\rightarrow$ `import my_utils`).
  3. **External / Third-Party Modules:** Installed externally via `pip` (`numpy`, `pandas`, `requests`).

```python
import math
from random import randint

print("Square root of 16:", math.sqrt(16))      # 4.0
print("Random number    :", randint(1, 10))     # Random int between 1 and 10
```

---

### 3. Packages & `pip`
- **Package:** A folder/directory containing multiple related Python modules along with an `__init__.py` file that tells Python to treat the directory as a package.
  ```text
  my_package/
  ├── __init__.py
  ├── math_ops.py
  └── string_ops.py
  ```
- **`pip` (Pip Installs Packages):** Python's official **package manager** used in the terminal/command prompt to install, update, and manage third-party libraries from **PyPI (Python Package Index)**.
  ```bash
  pip install requests      # Install a package
  pip list                  # View all installed packages
  pip uninstall requests    # Remove a package
  ```

---

## 🎯 Classroom Quick Practice (Last 5 Mins / Homework)
1. **`*args` & `return`:** Write a function `find_average(*nums)` that takes any number of integers and returns their average.
2. **`filter()` + `lambda`:** Given `words = ["cat", "elephant", "dog", "tiger"]`, filter out words having length greater than 3.
3. **Recursion:** Write a recursive function to print numbers from `N` down to `1`.
4. **Decorator:** Create a simple `@timer_info` decorator that prints `"Task Started"` before a function runs and `"Task Completed"` after it finishes.
