# 🎤 Python Mock Interview Question Bank (5-Day Syllabus)

> **📋 How to Use This Sheet in Tomorrow's Mock:**
> - **Structure per Student (5–10 Mins):** Ask **2 Basic/Conceptual Questions** (Day 1–2) + **2 Data Structures/Functions Questions** (Day 3–4) + **1 OOP/Output Question** (Day 5).
> - **Difficulty Tags:** 🟢 Easy (Warm-up) | 🟡 Medium (Core Logic) | 🔴 Tricky (Depth Check)

---

## Day 1: Python Basics, Internals, Variables & Operators

1. 🟢 **What is the difference between a compiler and an interpreter, and how does Python execute code internally?**
   - **Expected Answer:** Python uses a two-step process: first, the Python compiler translates `.py` source code into platform-independent **Bytecode (`.pyc`)**, and then the **PVM (Python Virtual Machine)** interprets and executes that bytecode line-by-line into machine code.

2. 🟢 **What does "Dynamically Typed" mean in Python?**
   - **Expected Answer:** We do not need to explicitly declare variable data types (`x = 10`). Data types are determined at runtime based on the assigned value, and the same variable can later hold a different type (`x = "Hello"`).

3. 🟢 **What is the difference between `/` (Division), `//` (Floor Division), and `%` (Modulus)?**
   - **Expected Answer:** `/` performs true division and always returns a `float` (`10 / 2 -> 5.0`); `//` returns the integer quotient rounded down (`10 // 3 -> 3`); `%` returns the remainder (`10 % 3 -> 1`).

4. 🟡 **What are the rules for naming an Identifier in Python? Is `user_1` valid? What about `1_user` or `pass`?**
   - **Expected Answer:** Identifiers can contain letters (`a-z`, `A-Z`), digits (`0-9`), and underscores (`_`), cannot start with a digit, cannot contain special characters (`@`, `-`, space), and cannot be Python keywords. `user_1` is valid; `1_user` (starts with digit) and `pass` (keyword) are invalid.

---

## Day 2: Operators, Precedence & Control Flow

5. 🟡 **What is the difference between `==` (Equality) and `is` (Identity) operators?**
   - **Expected Answer:** `==` checks whether two variables have the **same value**, whereas `is` checks whether both variables point to the **exact same memory address (`id()`)**.

6. 🟢 **What is the difference between `in` (Membership) and `is` (Identity) operators?**
   - **Expected Answer:** `in` checks if an element exists inside a sequence (`"a" in "cat"`), while `is` checks if two references point to the same object in memory.

7. 🟡 **Explain Bitwise Left Shift (`<<`) and Right Shift (`>>`) with a quick example.**
   - **Expected Answer:** `a << n` shifts bits left and effectively multiplies `a` by $2^n$ (`5 << 1 = 10`). `a >> n` shifts bits right and effectively performs floor division by $2^n$ (`5 >> 1 = 2`).

8. 🟢 **What is the difference between `break`, `continue`, and `pass`?**
   - **Expected Answer:** `break` terminates the entire loop immediately; `continue` skips the current iteration and jumps to the next one; `pass` is a null placeholder statement that does nothing (used to avoid `IndentationError` in empty blocks).

9. 🟡 **When does the `else` block in a `for-else` or `while-else` loop execute?**
   - **Expected Answer:** It executes **only if the loop finishes normally** without being terminated early by a `break` statement.

10. 🟡 **What is a Guard in Python's `match-case` statement?**
    - **Expected Answer:** A guard is an additional `if` condition attached to a `case` pattern (`case n if n > 0:`). The block executes only when both the pattern matches and the `if` condition evaluates to `True`.

---

## Day 3: Non-Primitive Data Structures (`str`, `list`, `tuple`, `set`, `dict`)

11. 🟡 **Why are Strings immutable in Python? Give at least two reasons.**
    - **Expected Answer:** (1) **Memory optimization via String Interning** (identical strings share memory safely), (2) **Hashing support** (allows strings to be used reliably as dictionary keys and set elements), and (3) **Thread safety**.

12. 🟢 **What is String Interning?**
    - **Expected Answer:** An internal memory optimization where Python stores only one copy of identical strings in a shared pool and points multiple variables to that same memory reference (`a is b -> True`).

13. 🟡 **How does a Python `list` work internally?**
    - **Expected Answer:** Internally, a Python list is a **dynamic array of object references (pointers)** pointing to objects stored in heap memory, with automatic over-allocation so `.append()` stays fast ($O(1)$).

14. 🟡 **What is the difference between `remove()`, `pop()`, and `del` in a List?**
    - **Expected Answer:** `remove(val)` deletes the first matching **value** and returns `None`; `pop(idx)` removes the element at an **index** (default last) and **returns that removed element**; `del list[idx]` is a keyword that deletes an index/slice/variable and returns nothing.

15. 🟡 **What is the difference between `list.sort()` and `sorted()`?**
    - **Expected Answer:** `list.sort()` sorts the list **in-place** (modifies the original list), works only on lists, and returns `None`. `sorted()` works on **any iterable**, leaves the original unchanged, and returns a **new sorted list**.

16. 🟢 **Why is a `tuple` faster and more memory-efficient than a `list`, and what is a `namedtuple`?**
    - **Expected Answer:** Because a tuple is **immutable**, Python allocates a fixed block of memory without extra over-allocation overhead. A `namedtuple` (from `collections`) lets you access tuple elements by **field names** (`s.name`) instead of just numeric indexes (`s[0]`).

17. 🟡 **What is the difference between `set` and `frozenset`? How do you create an empty set?**
    - **Expected Answer:** A `set` is mutable (can add/remove unique elements), whereas a `frozenset` is immutable (can be used as a `dict` key or inside another `set`). An empty set is created using `set()`, because `{}` creates an empty dictionary.

18. 🟡 **What is the difference between `dict[key]` and `dict.get(key)`?**
    - **Expected Answer:** If `key` is missing, `dict[key]` raises a **`KeyError`**, whereas `dict.get(key)` safely returns **`None`** (or a custom default value) without crashing.

---

## Day 4: Functions, Functional Programming & Modules

19. 🟢 **What is the difference between Formal Parameters and Actual Parameters (Arguments)?**
    - **Expected Answer:** **Formal parameters** are the variable names listed in the function definition (`def add(a, b):`), while **actual parameters** are the real values passed during the function call (`add(5, 10)`).

20. 🟡 **Explain `*args` and `**kwargs`. What data types do they collect arguments into?**
    - **Expected Answer:** `*args` collects variable numbers of positional arguments into a **Tuple**; `**kwargs` collects variable numbers of keyword arguments into a **Dictionary**.

21. 🟡 **What are the limitations of a `lambda` function?**
    - **Expected Answer:** It can contain only a **single expression** (no loops, multiple statements, or `return` keyword), cannot have docstrings, and becomes hard to read if used for complex logic.

22. 🟡 **Compare `map()`, `filter()`, and `reduce()`.**
    - **Expected Answer:** `map()` applies a function to **every item** and transforms it; `filter()` keeps only items where the function returns **`True`**; `reduce()` (from `functools`) combines all items cumulatively into a **single value**.

23. 🟡 **What is the LEGB rule in Python?**
    - **Expected Answer:** The scope lookup order Python follows when resolving a variable name: **L**ocal $\rightarrow$ **E**nclosing $\rightarrow$ **G**lobal $\rightarrow$ **B**uilt-in.

24. 🔴 **What is a Closure, and how does it relate to a Decorator?**
    - **Expected Answer:** A **closure** is a nested function that remembers and accesses variables from its enclosing scope even after the outer function has finished executing. A **decorator** uses closures and higher-order functions to wrap and extend another function's behavior (`@decorator`) without modifying its source code.

25. 🟢 **What is the difference between a Module, a Package, and `pip`?**
    - **Expected Answer:** A **module** is a single `.py` file; a **package** is a folder of related modules (typically with `__init__.py`); **`pip`** is Python's package manager used to install and manage external libraries from PyPI.

---

## Day 5: Object-Oriented Programming (OOP)

26. 🟢 **What are the three core properties of an Object?**
    - **Expected Answer:** **State** (attributes/data), **Behaviour** (methods/actions), and **Identity** (unique memory address via `id()`).

27. 🟡 **Compare Instance Method (`self`), Class Method (`cls`), and Static Method (`@staticmethod`).**
    - **Expected Answer:** Instance methods take `self` and access both instance and class variables; `@classmethod` takes `cls` and accesses/modifies class-level state; `@staticmethod` takes neither `self` nor `cls` and works like a standalone utility function grouped inside the class.

28. 🟡 **How does Method Chaining (`obj.m1().m2()`) work in Python?**
    - **Expected Answer:** Each method performs its task and ends with `return self`, passing the current object reference to the next method in the chain.

29. 🔴 **Explain Name Mangling in Python Encapsulation and how `@property` improves it.**
    - **Expected Answer:** Prefixing an attribute with double underscores (`__balance`) triggers **Name Mangling**, internally renaming it to `_ClassName__balance` to prevent accidental external access. The **`@property`** decorator lets us define getter and setter methods with validation logic while still accessing the attribute cleanly (`obj.balance`).

30. 🔴 **What is MRO (Method Resolution Order) and how does `super()` use it?**
    - **Expected Answer:** MRO is the left-to-right, depth-first order (computed via **C3 Linearization**) in which Python searches base classes in multiple/hybrid inheritance (`Class.mro()`). `super()` delegates calls to the **next class in the MRO chain**, not necessarily just the immediate parent.

31. 🟡 **What is Duck Typing in Python?**
    - **Expected Answer:** A form of dynamic polymorphism (*"If it walks like a duck and quacks like a duck, it's a duck"*) where Python cares only about whether an object implements the required method at runtime rather than checking its class inheritance.

32. 🟡 **What are the rules for creating and inheriting from an Abstract Class in Python?**
    - **Expected Answer:** Inherit from `ABC` and decorate at least one method with `@abstractmethod` (from the `abc` module). You cannot instantiate an abstract class directly, and any concrete child class **must implement all abstract methods** before it can be instantiated.

---

## ⚡ Rapid-Fire "Predict the Output" Questions (Best for Testing Real Understanding!)

Show or read these 6 short snippets and ask students what the output will be and **why**:

1. **Slicing & Immutability:**
   ```python
   s = "python"
   s.upper()
   print(s[::-2])
   ```
   - **Answer:** `nhy` (`s.upper()` returns a new string without modifying `s`; `[::-2]` steps backward by 2).

2. **List Reference vs Copy:**
   ```python
   a = [1, 2, 3]
   b = a
   b.append(4)
   print(a)
   ```
   - **Answer:** `[1, 2, 3, 4]` (`b = a` copies the memory reference, not the list).

3. **Default Argument Trap:**
   ```python
   def test(a, b=5, c=10):
       return a + b + c
   print(test(2, c=3))
   ```
   - **Answer:** `10` (`a=2`, `b=5` default, `c=3` keyword).

4. **Lambda + Filter:**
   ```python
   nums = [1, 2, 3, 4, 5]
   res = list(filter(lambda x: x % 2, nums))
   print(res)
   ```
   - **Answer:** `[1, 3, 5]` (`x % 2` gives `1` for odd numbers, which is truthy in Python).

5. **`for-else` with `break`:**
   ```python
   for i in range(3):
       if i == 1:
           break
   else:
       print("Done")
   print("End")
   ```
   - **Answer:** `End` (`Done` is skipped because the loop exited via `break`).

6. **Class Variable vs Instance Variable:**
   ```python
   class Test:
       x = 10

   t1 = Test()
   t2 = Test()
   t1.x = 20
   print(Test.x, t1.x, t2.x)
   ```
   - **Answer:** `10 20 10` (`t1.x = 20` creates a new instance variable on `t1`, leaving the class variable `Test.x` at `10`).

---

## 📊 Quick Student Evaluation Rubric (Out of 10)

| Criteria | Marks | What to Look For |
| :--- | :---: | :--- |
| **Conceptual Clarity** | 4 | Can explain *why* (e.g., mutability, `self`, MRO) in simple words rather than memorizing definitions. |
| **Syntax & Output Accuracy** | 3 | Correctly traces loops, slicing, scope, and `return` values. |
| **OOP & Real-World Thinking** | 3 | Understands when to use `list` vs `dict`/`set`, and how `class`, inheritance, and encapsulation work together. |