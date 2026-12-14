# 🐍 Python Day 2: Complete Teaching Guide (2-Hour Session)

> **⏱️ 120-Minute Session Roadmap**
> - **Part 1 (0:00 – 0:40 | 40 Mins):** Remaining Operators & Precedence
> - **Part 2 (0:40 – 1:15 | 35 Mins):** Indentation, Conditionals, Ternary & `match-case` (with Guards)
> - **Part 3 (1:15 – 1:50 | 35 Mins):** Loops (`while`, `for`, `range`), Loop Controls, `else` & Nested Loops
> - **Part 4 (1:50 – 2:00 | 10 Mins):** Quick Revision & Classroom Practice

---

## Part 1: Remaining Operators & Precedence (40 Mins)
*(Note: Arithmetic Operators were covered on Day 1. Start directly from Relational Operators.)*

### 1. Relational (Comparison) Operators
**Definition:** Used to compare two values. They always evaluate to a Boolean value (`True` or `False`).

| Operator | Name | Example (`a = 10, b = 20`) | Output |
| :--- | :--- | :--- | :--- |
| `==` | Equal to | `a == b` | `False` |
| `!=` | Not equal to | `a != b` | `True` |
| `>` | Greater than | `a > b` | `False` |
| `<` | Less than | `a < b` | `True` |
| `>=` | Greater than or equal to | `a >= 10` | `True` |
| `<=` | Less than or equal to | `b <= 15` | `False` |

```python
# Combined Example: Relational Operators
a, b = 10, 20

print("a == b :", a == b)   # False
print("a != b :", a != b)   # True
print("a > b  :", a > b)    # False
print("a < b  :", a < b)    # True
print("a >= 10:", a >= 10)  # True
print("b <= 15:", b <= 15)  # False
```

---

### 2. Assignment Operators
**Definition:** Used to assign values to variables. Compound assignment operators perform an arithmetic/bitwise operation and assign the result in a single step.

| Operator | Example | Equivalent To |
| :--- | :--- | :--- |
| `=` | `x = 10` | `x = 10` |
| `+=` | `x += 5` | `x = x + 5` |
| `-=` | `x -= 3` | `x = x - 3` |
| `*=` | `x *= 2` | `x = x * 2` |
| `/=` | `x /= 4` | `x = x / 4` |
| `//=` | `x //= 2` | `x = x // 2` |
| `%=` | `x %= 3` | `x = x % 3` |
| `**=` | `x **= 2` | `x = x ** 2` |

```python
# Combined Example: Assignment Operators
x = 10
x += 5   # 15
print("After += 5 :", x)

x -= 3   # 12
print("After -= 3 :", x)

x *= 2   # 24
print("After *= 2 :", x)

x //= 5  # 4
print("After //= 5:", x)
```

---

### 3. Logical Operators
**Definition:** Used to combine multiple conditional statements and return `True` or `False`.

- `and`: Returns `True` only if **both** conditions are `True`.
- `or`: Returns `True` if **at least one** condition is `True`.
- `not`: Reverses the Boolean result (`True` becomes `False` and vice-versa).

```python
# Combined Example: Logical Operators
age = 21
has_id = True

print("AND:", age >= 18 and has_id)   # True
print("OR :", age < 18 or has_id)     # True
print("NOT:", not has_id)             # False
```

---

### 4. Membership Operators
**Definition:** Used to check whether a value exists inside a sequence (such as a string, list, tuple, set, or dictionary).

- `in`: Returns `True` if the value is found in the sequence.
- `not in`: Returns `True` if the value is **not** found in the sequence.

```python
# Combined Example: Membership Operators
text = "Python Workshop"
nums = [10, 20, 30, 40]

print("'Python' in text     :", "Python" in text)      # True
print("'Java' not in text   :", "Java" not in text)    # True
print("20 in nums           :", 20 in nums)            # True
print("50 not in nums       :", 50 not in nums)        # True
```

---

### 5. Identity Operators
**Definition:** Used to check whether two variables refer to the **exact same object in memory** (`id()`), rather than just having equal values.

- `is`: Returns `True` if both variables point to the same memory location.
- `is not`: Returns `True` if both variables point to different memory locations.

```python
# Combined Example: Identity Operators
list1 = [1, 2, 3]
list2 = [1, 2, 3]
list3 = list1

print("list1 == list2    :", list1 == list2)      # True (Same values)
print("list1 is list2    :", list1 is list2)      # False (Different memory objects)
print("list1 is list3    :", list1 is list3)      # True (Same memory reference)
print("list1 is not list2:", list1 is not list2)  # True
```

---

### 6. Bitwise Operators
**Definition:** Perform bit-by-bit operations on integers in their binary form.

*(Board Reference: `5` in binary = `0101`, `3` in binary = `0011`)*

| Operator | Name | Description | Example (`a=5, b=3`) | Output |
| :--- | :--- | :--- | :--- | :--- |
| `&` | Bitwise AND | `1` if both bits are `1` | `5 & 3` (`0101 & 0011 = 0001`) | `1` |
| `\|` | Bitwise OR | `1` if at least one bit is `1` | `5 \| 3` (`0101 \| 0011 = 0111`) | `7` |
| `^` | Bitwise XOR | `1` if bits are different | `5 ^ 3` (`0101 ^ 0011 = 0110`) | `6` |
| `~` | Bitwise NOT | Inverts all bits (`-(n + 1)`) | `~5` | `-6` |
| `<<` | Left Shift | Shifts bits left (multiplies by $2^n$) | `5 << 1` (`0101 -> 1010`) | `10` |
| `>>` | Right Shift | Shifts bits right (divides by $2^n$) | `5 >> 1` (`0101 -> 0010`) | `2` |

```python
# Combined Example: Bitwise Operators
a, b = 5, 3  # 5 = 0101, 3 = 0011

print("a & b  :", a & b)    # 1
print("a | b  :", a | b)    # 7
print("a ^ b  :", a ^ b)    # 6
print("~a     :", ~a)       # -6
print("a << 1 :", a << 1)   # 10
print("a >> 1 :", a >> 1)   # 2
```

---

### 7. Operator Precedence
**Definition:** Defines the priority order in which operators are evaluated in an expression containing multiple operators. Higher precedence operators execute first.

**Priority Order (Highest to Lowest):**
1. `()` — Parentheses
2. `**` — Exponentiation (Right-to-Left)
3. `+x, -x, ~x` — Unary operators
4. `*, /, //, %` — Multiplication, Division, Floor Division, Modulus (Left-to-Right)
5. `+, -` — Addition, Subtraction (Left-to-Right)
6. `<<, >>` — Bitwise Shifts
7. `&` — Bitwise AND
8. `^` — Bitwise XOR
9. `|` — Bitwise OR
10. `==, !=, >, >=, <, <=, is, is not, in, not in` — Comparison, Identity, Membership
11. `not` — Logical NOT
12. `and` — Logical AND
13. `or` — Logical OR

```python
# Precedence Example
result = 10 + 2 * 3 ** 2 - (4 + 2) // 2
# Step 1: (4 + 2) = 6        -> 10 + 2 * 3 ** 2 - 6 // 2
# Step 2: 3 ** 2 = 9         -> 10 + 2 * 9 - 6 // 2
# Step 3: 2 * 9 = 18, 6//2=3 -> 10 + 18 - 3
# Step 4: 10 + 18 - 3 = 25
print("Result:", result)  # Output: 25
```

---

## Part 2: Control Flow & Conditional Statements (35 Mins)

### 1. Indentation in Python
**Definition:** Indentation refers to the leading whitespace (standard **4 spaces** or 1 Tab) at the start of a line. Python uses indentation instead of curly braces `{}` to define blocks of code. Incorrect indentation causes an `IndentationError`.

```python
if 10 > 5:
    print("Inside if-block (4 spaces indent)")
print("Outside if-block")
```

---

### 2. Conditional Statements (`if`, `if-else`, `if-elif-else`, `nested if-else`)

#### A. `if` Statement
Executes a block of code only when the condition is `True`.
```python
num = 12
if num > 0:
    print("Positive number")
```

#### B. `if-else` Statement
Executes the `if` block when the condition is `True`, otherwise runs the `else` block.
```python
age = 17
if age >= 18:
    print("Eligible to vote")
else:
    print("Not eligible to vote")
```

#### C. `if-elif-else` Ladder
Evaluates multiple conditions sequentially from top to bottom. Only the first `True` block executes.
```python
marks = 82

if marks >= 90:
    print("Grade: A+")
elif marks >= 75:
    print("Grade: A")
elif marks >= 60:
    print("Grade: B")
else:
    print("Grade: C")
```

#### D. Nested `if-else`
An `if-else` statement placed inside another `if` or `else` block for multi-level decision making.
```python
has_ticket = True
age = 10

if has_ticket:
    if age >= 12:
        print("Full-ticket entry allowed.")
    else:
        print("Child-pass entry allowed.")
else:
    print("Please buy a ticket first.")
```

---

### 3. Conditional Expression (Ternary Operator)
**Definition:** A one-line shorthand for simple `if-else` statements that evaluates a condition and returns one of two values.

- **Syntax:** `<value_if_true> if <condition> else <value_if_false>`

```python
# Example 1: Even or Odd
num = 7
status = "Even" if num % 2 == 0 else "Odd"
print("Status:", status)  # Output: Odd

# Example 2: Nested Ternary (Positive, Negative, or Zero)
n = -4
sign = "Positive" if n > 0 else ("Negative" if n < 0 else "Zero")
print("Sign:", sign)      # Output: Negative
```

---

### 4. `match-case` & Guards (Python 3.10+)
**Definition:**
- **`match-case`:** Structural pattern matching (similar to `switch-case` in C/Java, without needing `break`). `_` acts as the default wildcard case.
- **Guard:** An extra `if` condition attached to a `case` pattern. The block runs **only if both the pattern matches AND the `if` guard condition is `True`**.

```python
# Example 1: Simple match-case
day = 6
match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 6 | 7:
        print("Weekend!")
    case _:
        print("Other weekday")

# Example 2: match-case with Guards
num = -12
match num:
    case 0:
        print("Zero")
    case n if n > 0 and n % 2 == 0:
        print(f"{n} is Positive Even")
    case n if n > 0 and n % 2 != 0:
        print(f"{n} is Positive Odd")
    case n if n < 0:
        print(f"{n} is Negative")
```

---

### 5. `pass` Statement
**Definition:** A null operation (placeholder) that does nothing when executed. Used when a code block is syntactically required (e.g., empty `if`, loop, or function) to prevent an `IndentationError`.

```python
temp = 32
if temp > 30:
    pass  # Placeholder for future logic
else:
    print("Normal weather")
```

---

## Part 3: Loops & Loop Control (35 Mins)

### 1. `while` Loop
**Definition:** Repeats a block of code as long as the given condition remains `True`. Best used when the exact number of iterations is not known beforehand.

```python
count = 1
while count <= 5:
    print("Count:", count)
    count += 1  # Mandatory update to prevent an infinite loop
```

---

### 2. `range()` Function & `for` Loop
- **`range(start, stop, step)`**: Generates a sequence of integers (stops before `stop`).
  - `range(5)` $\rightarrow$ `0, 1, 2, 3, 4`
  - `range(1, 6)` $\rightarrow$ `1, 2, 3, 4, 5`
  - `range(2, 11, 2)` $\rightarrow$ `2, 4, 6, 8, 10`
- **`for` Loop**: Iterates directly over items of any sequence (`range()`, string, list, tuple, etc.).

```python
# Using range() in for loop
for i in range(1, 6):
    print("Number:", i)

# Iterating over a string
for ch in "PYTHON":
    print(ch, end=" ")
print()
```

---

### 3. Loop Control Statements (`break` & `continue`)
- **`break`**: Immediately exits the loop completely.
- **`continue`**: Skips the remaining statements in the **current iteration** and jumps directly to the next iteration.

```python
for i in range(1, 8):
    if i == 3:
        continue  # Skips 3
    if i == 6:
        break     # Exits loop when i reaches 6
    print(i, end=" ")
# Output: 1 2 4 5
```

---

### 4. `for-else` and `while-else`
**Definition:** An optional `else` block attached to a loop that executes **only if the loop finishes normally** (i.e., it was **not** terminated early by a `break` statement).

```python
# Example 1: for-else (Searching in a list)
numbers = [10, 20, 30, 40]
target = 25

for n in numbers:
    if n == target:
        print("Target found!")
        break
else:
    print("Target not found in the list.")  # Runs because break did not execute

# Example 2: while-else
x = 1
while x <= 3:
    print("x =", x)
    x += 1
else:
    print("While loop finished normally!")
```

---

### 5. Nested Loops
**Definition:** A loop placed inside the body of another loop. For **each single iteration** of the outer loop, the inner loop executes **completely from start to finish**.

- **Total Executions:** $\text{Outer Iterations} \times \text{Inner Iterations}$

```python
# Example 1: Dry-run demonstration
for i in range(1, 4):        # Outer loop: 3 times
    for j in range(1, 3):    # Inner loop: 2 times per outer iteration
        print(f"i={i}, j={j}")
    print("---")

# Example 2: Classic Star Pattern (Right-Angled Triangle)
rows = 5
for i in range(1, rows + 1):
    for j in range(1, i + 1):
        print("*", end=" ")
    print()  # New line after each row
```

**Output of Example 2:**
```text
* 
* * 
* * * 
* * * * 
* * * * * 
```

---

## 🎯 Part 4: Last 10 Minutes — Classroom Practice Problems
1. **Ternary Operator:** Check whether a number entered by a user is `"Divisible by 5"` or `"Not Divisible"` in a single line.
2. **Bitwise XOR:** Swap two numbers (`a = 4`, `b = 7`) without using a third variable.
3. **`for-else` Loop:** Check whether a given number is **Prime** or **Not Prime**.
4. **Nested Loop:** Print a number triangle (`1`, `1 2`, `1 2 3`, `1 2 3 4`).