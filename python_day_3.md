# 🐍 Python Day 3: Non-Primitive Data Structures (2-Hour Session)

> **⏱️ 120-Minute Session Roadmap**
> - **Part 1 (0:00 – 0:35 | 35 Mins):** Strings (Creation, Slicing, Immutability, Interning, Methods)
> - **Part 2 (0:35 – 1:15 | 40 Mins):** Lists (Internal Working, CRUD, `remove/del/pop`, `sort/sorted`, Comprehension, Matrix)
> - **Part 3 (1:15 – 1:30 | 15 Mins):** Tuple & `namedtuple`
> - **Part 4 (1:30 – 1:45 | 15 Mins):** Set & `frozenset`
> - **Part 5 (1:45 – 2:00 | 15 Mins):** Dictionary (`get()` vs `[]`, Nested Dictionary) + Final Comparison Table

---

## Part 1: Strings in Python (35 Mins)

### 1. What is a String & How to Create It?
- **Definition:** A String (`str`) is an **ordered, immutable sequence of Unicode characters** enclosed in quotes.
- **Characteristics:** Ordered (supports indexing), Immutable (cannot be changed in-place), Indexed (starts at `0`, negative indexing starts at `-1` from the end).

```python
# Different ways to create a string
s1 = 'Hello'
s2 = "Python"
s3 = '''Multi-line
String'''
s4 = str(123)  # Type conversion -> "123"

print(s1, s2, s4)
```

---

### 2. Indexing & Slicing
- **Syntax:** `string[start : stop : step]` (`stop` index is always excluded).

```python
text = "PYTHON"
# Index:  0  1  2  3  4  5
# Neg  : -6 -5 -4 -3 -2 -1

print("First char :", text[0])      # P
print("Last char  :", text[-1])     # N
print("Slice [1:4]:", text[1:4])    # YTH
print("Step [::2] :", text[::2])    # PTO
print("Reverse    :", text[::-1])   # NOHTYP (Very common interview trick!)
```

---

### 3. String Iteration
```python
word = "CODE"
for ch in word:
    print(ch, end=" ")  # Output: C O D E
```

---

### 4. String Immutability & Deletion
- **Immutability:** Once a string is created in memory, its characters **cannot be modified**. Any operation (like `.upper()` or `+`) creates a **brand-new string object**.
- **String Deletion:** You cannot delete a single character (`del s[0]` gives `TypeError`), but you can delete the entire string variable using `del`.

```python
s = "Hello"
# s[0] = "M"   # ❌ TypeError: 'str' object does not support item assignment

# Reassigning creates a new object in memory
s = "M" + s[1:]  # ✅ "Mello"

del s            # Deletes the variable completely
```

#### 💡 3 Reasons Why Strings are Immutable in Python:
1. **Memory Efficiency (String Interning):** Multiple variables with the same text can safely share the exact same memory address.
2. **Thread Safety:** Since strings cannot change, multiple parts of a program can read them safely without corruption.
3. **Dictionary Keys & Hashing:** Immutable objects have a fixed hash value, allowing strings to be used reliably as `dict` keys and `set` elements.

---

### 5. String Interning
- **Definition:** An internal memory optimization technique where Python stores **only one copy** of identical short/identifier-like strings in a shared memory pool and points multiple variables to that same address.

```python
a = "python"
b = "python"
print("Same memory (a is b)?", a is b)  # True (Interned!)

c = "hello world!"
d = "hello world!"
print("With spaces (c is d)?", c is d)  # May be False in script/REPL depending on runtime optimization
```

---

### 6. Important String Methods (Most Used)
```python
msg = "  python programming  "

print(msg.strip())                  # "python programming" (Removes leading/trailing spaces)
print(msg.upper())                  # "  PYTHON PROGRAMMING  "
print(msg.lower())                  # "  python programming  "
print(msg.title())                  # "  Python Programming  "
print(msg.replace("python", "java"))# "  java programming  "
print(msg.find("pro"))              # 9 (Returns index, or -1 if not found)
print(msg.count("m"))               # 2

# split() & join() — Crucial for real-world coding!
words = "apple,banana,cherry".split(",")  # ['apple', 'banana', 'cherry']
joined = "-".join(words)                  # "apple-banana-cherry"
print(words, "|", joined)
```

---

## Part 2: Lists in Python (40 Mins)

### 1. What is a List & Internal Working?
- **Definition:** A `list` is an **ordered, mutable (changeable), heterogeneous** collection of elements enclosed in square brackets `[]`.
- **Internal Working:** Internally, a Python list is a **dynamic array of object references (pointers)**. It does not store actual values directly inside contiguous slots; instead, it stores **memory addresses (pointers)** pointing to the actual objects in heap memory. It also over-allocates extra memory capacity so `.append()` stays fast ($O(1)$).
- **Advantages:** Dynamic size, fast index access ($O(1)$), stores mixed data types.
- **Limitations:** Slower searching ($O(n)$) compared to `set`/`dict`, higher memory usage than arrays due to pointer storage.

---

### 2. Creating Lists & Accessing Elements
```python
# Creating lists
empty = []
nums = [10, 20, 30, 40, 50]
mixed = [1, "Alice", 95.5, True]
range_list = list(range(1, 6))      # [1, 2, 3, 4, 5]

# Accessing & Slicing (Same as strings)
print("First:", nums[0])            # 10
print("Last :", nums[-1])           # 50
print("Slice:", nums[1:4])          # [20, 30, 40]
```

---

### 3. Adding & Updating Elements
```python
fruits = ["apple", "banana"]

# 1. append(): Adds single item at the end
fruits.append("mango")              # ['apple', 'banana', 'mango']

# 2. insert(index, item): Inserts at specific index
fruits.insert(1, "orange")          # ['apple', 'orange', 'banana', 'mango']

# 3. extend(): Adds multiple items from another iterable
fruits.extend(["grape", "kiwi"])    # ['apple', 'orange', 'banana', 'mango', 'grape', 'kiwi']

# Updating element by index
fruits[0] = "green apple"
print(fruits)
```

---

### 4. Removing Elements: `remove()` vs `del` vs `pop()` (Important!)

| Feature | `list.remove(value)` | `list.pop(index)` | `del list[index]` |
| :--- | :--- | :--- | :--- |
| **Input** | Takes **value** to delete | Takes **index** (default: last `-1`) | Takes **index or slice** (or whole list) |
| **Return Value** | Returns `None` | **Returns the removed element** | Returns nothing (it's a keyword) |
| **If Invalid** | Raises `ValueError` | Raises `IndexError` | Raises `IndexError` |

```python
items = [10, 20, 30, 40, 50]

items.remove(20)          # Removes first occurrence of 20 -> [10, 30, 40, 50]
removed = items.pop(1)    # Removes index 1 (30) and returns it -> [10, 40, 50]
del items[0]              # Deletes index 0 (10) -> [40, 50]

print("Popped:", removed, "| Remaining:", items)
```

---

### 5. Comparing List Objects (`==` vs `is` & Lexicographical Comparison)
```python
a = [1, 2, 3]
b = [1, 2, 3]
c = [1, 2, 5]

print("a == b :", a == b)   # True (Values match)
print("a is b :", a is b)   # False (Different memory locations)
print("a < c  :", a < c)    # True (Compares element-by-element: 3 < 5)
```

---

### 6. Useful List Methods + `sort()` vs `sorted()`
```python
nums = [40, 10, 30, 10, 20]

print("Count of 10:", nums.count(10))   # 2
print("Index of 30:", nums.index(30))   # 2
nums.reverse()                          # Reverses in-place
```

#### ⚔️ Difference: `list.sort()` vs `sorted(iterable)`
| Feature | `list.sort()` | `sorted(iterable)` |
| :--- | :--- | :--- |
| **Modifies Original?** | **Yes** (In-place sorting) | **No** (Creates and returns a new list) |
| **Return Value** | `None` | New sorted `list` |
| **Works On** | **Only Lists** | **Any iterable** (list, tuple, string, set) |

```python
data = [5, 2, 9, 1]

new_data = sorted(data)         # Original 'data' stays [5, 2, 9, 1]
print("sorted():", new_data, "| Original:", data)

data.sort(reverse=True)         # Modifies 'data' directly -> [9, 5, 2, 1]
print("After .sort():", data)
```

---

### 7. List Comprehension
- **Definition:** A concise, readable one-line syntax to create a new list from an existing iterable.
- **Syntax:** `[expression for item in iterable if condition]`

```python
# Traditional loop vs List Comprehension
squares = [x**2 for x in range(1, 6)]
print("Squares:", squares)              # [1, 4, 9, 16, 25]

# With condition (Even numbers only)
evens = [x for x in range(1, 11) if x % 2 == 0]
print("Evens  :", evens)                # [2, 4, 6, 8, 10]
```

---

### 8. Nested Lists & 2D Matrix
- **Definition:** A list inside another list. Used to represent grids, tables, and 2D matrices.

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print("Row 1, Col 2:", matrix[1][2])  # 6

# Iterating through a 2D Matrix
for row in matrix:
    for val in row:
        print(val, end=" ")
    print()
```

---

## Part 3: Tuple & `namedtuple` (15 Mins)

### 1. Tuple (`tuple`)
- **Definition:** An **ordered, immutable** collection of elements enclosed in parentheses `()`.
- **Characteristics:** Ordered, Indexed, Allows duplicates, **Immutable** (cannot add, update, or delete elements).
- **Advantages over List:** Faster than lists, uses less memory, safe from accidental modification, can be used as dictionary keys.
- **Limitation:** Fixed data—cannot modify elements after creation.

```python
# Creating Tuples
t1 = (10, 20, 30, 20)
single = (5,)              # ⚠️ Comma is mandatory for a single-element tuple!
print(type(single))        # <class 'tuple'>

# Accessing & Methods
print("Index 1 :", t1[1])           # 20
print("Count 20:", t1.count(20))    # 2

# Tuple Unpacking (Very useful Python feature!)
x, y, z, w = t1
print("Unpacked:", x, y, z)
```

### 2. `namedtuple` (from `collections` module)
- **Definition:** A factory function that creates tuple subclasses with **named fields**, allowing you to access elements by **attribute name** (`emp.name`) instead of remembering index numbers (`emp[0]`).

```python
from collections import namedtuple

Student = namedtuple("Student", ["id", "name", "grade"])
s1 = Student(101, "Rohan", "A")

print(s1.name, s1.grade)   # Readable access by name -> Rohan A
print(s1[1])               # Still supports index access -> Rohan
```

---

## Part 4: Set & `frozenset` (15 Mins)

### 1. Set (`set`)
- **Definition:** An **unordered, mutable** collection of **unique** elements enclosed in curly braces `{}`. Backed by a **Hash Table**.
- **Characteristics:** No duplicates allowed, Unordered (no indexing `s[0]`!), Mutable (can add/remove items), Elements must be immutable (hashable).
- **Advantages:** Ultra-fast membership testing (`x in set` is $O(1)$) and automatic duplicate removal.
- **Limitation:** Does not maintain insertion index or allow slicing.

```python
# Creating a Set (Duplicates are automatically removed)
nums = {10, 20, 20, 30, 10}
empty_set = set()          # ⚠️ {} creates an empty dict, NOT a set!

nums.add(40)               # Adds 40
nums.discard(20)           # Removes 20 (unlike .remove(), discard() doesn't crash if missing)

# Set Mathematical Operations
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print("Union       :", A | B)   # {1, 2, 3, 4, 5, 6}
print("Intersection:", A & B)   # {3, 4}
print("Difference  :", A - B)   # {1, 2}
```

### 2. `frozenset`
- **Definition:** An **immutable version of a `set`**. Once created, elements cannot be added or removed.
- **Why use it?** Because it is immutable, a `frozenset` can be used as a **dictionary key** or stored inside another `set`.

```python
fs = frozenset([1, 2, 3, 2])
print(fs)                  # frozenset({1, 2, 3})
# fs.add(4)                # ❌ AttributeError: 'frozenset' object has no attribute 'add'
```

---

## Part 5: Dictionary (`dict`) (15 Mins)

### 1. What is a Dictionary?
- **Definition:** An **ordered (Python 3.7+), mutable** collection of **`key: value` pairs** enclosed in `{}`.
- **Characteristics:** Keys must be **unique and immutable** (`str`, `int`, `tuple`); values can be any data type and can repeat.
- **Advantage:** Instant lookup by key ($O(1)$ time complexity) using hashing.
- **Limitation:** Consumes more memory than lists/tuples; keys cannot be mutable types like `list` or `set`.

---

### 2. Creating, Updating & Key Methods
```python
student = {
    "name": "Ananya",
    "age": 20,
    "course": "B.Tech"
}

# Adding & Updating
student["city"] = "Indore"          # Adds new key-value pair
student["age"] = 21                 # Updates existing key

# Iterating over Dictionary
for key, value in student.items():
    print(f"{key} -> {value}")

print("Keys  :", list(student.keys()))
print("Values:", list(student.values()))
```

---

### 3. `dict.get(key)` vs `dict[key]` (Crucial Difference!)

| Feature | `dict[key]` | `dict.get(key, default)` |
| :--- | :--- | :--- |
| **When Key Exists** | Returns the value | Returns the value |
| **When Key is Missing** | **Crashes with `KeyError`** | **Safely returns `None`** (or custom `default` value) |

```python
emp = {"id": 101, "name": "Kabir"}

print(emp.get("name"))                  # Kabir
print(emp.get("salary"))                # None (No crash!)
print(emp.get("salary", "Not Assigned"))# Not Assigned
# print(emp["salary"])                  # ❌ KeyError: 'salary'
```

---

### 4. Nested Dictionary
- **Definition:** A dictionary inside another dictionary—used heavily in real-world JSON data and APIs.

```python
college = {
    "stu1": {"name": "Amit", "marks": 88},
    "stu2": {"name": "Neha", "marks": 94}
}

print("Neha's Marks:", college["stu2"]["marks"])  # 94
```

---

## 📊 Master Cheat-Sheet: Non-Primitive Data Types Comparison

| Data Type | Syntax | Ordered? | Mutable? | Duplicates Allowed? | Indexing? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`str`** | `"abc"` | ✅ Yes | ❌ No | ✅ Yes | ✅ Yes |
| **`list`** | `[1, 2]` | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **`tuple`** | `(1, 2)` | ✅ Yes | ❌ No | ✅ Yes | ✅ Yes |
| **`set`** | `{1, 2}` | ❌ No | ✅ Yes | ❌ No | ❌ No |
| **`frozenset`** | `frozenset([1, 2])` | ❌ No | ❌ No | ❌ No | ❌ No |
| **`dict`** | `{"a": 1}` | ✅ Yes | ✅ Yes | Keys: ❌ / Values: ✅ | By Key |

---

## 🎯 Classroom Quick Practice (Last 5 Mins / Homework)
1. **String:** Reverse a string `"Python"` using slicing and count how many vowels are in `"programming"`.
2. **List Comprehension:** Given `nums = [1, 2, 3, 4, 5, 6]`, create a new list containing the cube of only odd numbers.
3. **Set:** Remove all duplicates from `[10, 20, 10, 30, 40, 30]` in one line.
4. **Dictionary:** Create a dictionary of 3 subjects with marks, safely fetch a missing subject `"History"` using `.get()`, and print the total marks.