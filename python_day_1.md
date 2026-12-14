# 🔁 Python Day 1 Quick Revision (10–15 Mins Warm-Up)

> **🎯 Goal:** Refresh Day 1 concepts with quick definitions, visual flow, and rapid-fire output questions before starting Day 2 (Operators & Control Flow).

---

## 1. Python Basics & Key Advantages
- **What is Python?** A high-level, interpreted, general-purpose, dynamically typed programming language created by **Guido van Rossum (1991)**.
- **Why Python? (Key Advantages):**
  1. **Simple & Readable Syntax:** Looks close to plain English; fewer lines of code.
  2. **Dynamically Typed:** No need to declare variable data types explicitly (`x = 10`).
  3. **Platform Independent:** Write once, run anywhere (Windows, Linux, macOS).
  4. **Rich Standard Library & Ecosystem:** Built-in support for AI/ML, Web Dev, Data Science, and Automation.
  5. **Multi-Paradigm:** Supports Procedural, Object-Oriented (OOP), and Functional programming.

---

## 2. Internal Working of Python (How Code Runs)
Unlike C/C++ (purely compiled), Python uses a **two-step execution process** behind the scenes:

1. **Source Code (`.py`) $\rightarrow$ Bytecode (`.pyc`):**
   - The Python compiler checks syntax and translates `.py` source code into platform-independent **Bytecode** (stored in `__pycache__`).
2. **Bytecode $\rightarrow$ Machine Code (via PVM):**
   - The **PVM (Python Virtual Machine)** acts as the runtime interpreter engine, executing bytecode line-by-line into binary machine instructions for the CPU.

```text
[ Source Code (.py) ]  ──(Compiler)──▶  [ Bytecode (.pyc) ]  ──(PVM / Interpreter)──▶  [ Machine Output ]
```

---

## 3. Variables & Identifiers

### A. Variables
- A **variable** is a named label/reference pointing to a memory location where a value is stored.
- In Python, variables store **references to objects**, not raw values directly (`id(x)` shows the memory address).

### B. Identifier Naming Rules
An **identifier** is the name given to variables, functions, classes, etc.
- ✅ **Allowed:** Letters (`a-z`, `A-Z`), digits (`0-9`), and underscore (`_`).
- ❌ **Not Allowed:**
  - Cannot start with a digit (`1num` is invalid; `num1` is valid).
  - No special characters (`@`, `$`, `%`, `-`, spaces).
  - Cannot use **Python Keywords** (`if`, `for`, `class`, `True`, `None`, etc.).
- **Case-Sensitive:** `age`, `Age`, and `AGE` are three different identifiers.

---

## 4. Built-in Primitive Data Types
Use `type(var)` to inspect any variable's data type.

| Category | Data Type | Example | Notes |
| :--- | :--- | :--- | :--- |
| **Numeric** | `int` | `x = 25` | Whole numbers (unlimited precision) |
| **Numeric** | `float` | `pi = 3.14` | Decimal / floating-point numbers |
| **Numeric** | `complex` | `z = 2 + 3j` | Real + Imaginary part (`j`) |
| **Text** | `str` | `name = "Python"` | Sequence of characters in quotes |
| **Boolean** | `bool` | `flag = True` | Only `True` or `False` (capitalized) |
| **None** | `NoneType` | `data = None` | Represents absence of a value |

---

## 5. Arithmetic Operators (Covered on Day 1)
Used for mathematical calculations (`a = 10, b = 3`):

| Operator | Name | Example | Output |
| :--- | :--- | :--- | :--- |
| `+` | Addition | `10 + 3` | `13` |
| `-` | Subtraction | `10 - 3` | `7` |
| `*` | Multiplication | `10 * 3` | `30` |
| `/` | Division (Always returns `float`) | `10 / 2` | `5.0` |
| `//` | Floor Division (Quotient without decimal) | `10 // 3` | `3` |
| `%` | Modulus (Remainder) | `10 % 3` | `1` |
| `**` | Exponentiation (Power) | `10 ** 3` | `1000` |

---

## ⚡ 5-Minute Classroom Warm-Up Quiz (Ask Students!)

1. **Identifier Check:** Which of these is a valid variable name?
   - `2value`, `user_name`, `total-marks`, `class` $\rightarrow$ **Answer:** `user_name`
2. **Data Type Check:** What is the output of `type(10 / 2)`?
   - **Answer:** `<class 'float'>` (Standard `/` division always returns a float in Python 3).
3. **Floor Division vs Modulus:** What are `17 // 5` and `17 % 5`?
   - **Answer:** `3` and `2`
4. **Internal Working:** What is the role of **PVM** in Python?
   - **Answer:** It executes compiled bytecode line-by-line into machine code.
5. **Dynamic Typing:** Will this code give an error?
   ```python
   x = 10
   x = "Hello"
   print(x)
   ```
   - **Answer:** No error! Output is `Hello` because Python is dynamically typed.