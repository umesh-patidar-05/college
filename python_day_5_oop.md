# 🐍 Python Day 5: Object-Oriented Programming (OOP) — Complete Guide (2-Hour Session)

> **⏱️ 120-Minute Session Roadmap**
> - **Part 1 (0:00 – 0:30 | 30 Mins):** Class, Object (State, Behaviour, Identity), Constructors, `self`, Variables & Methods (`cls`), Dynamic Nature, Internal Call & Method Chaining
> - **Part 2 (0:30 – 0:50 | 20 Mins):** Encapsulation, Access Specifiers, Name Mangling & `@property` Decorator
> - **Part 3 (0:50 – 1:25 | 35 Mins):** Inheritance, Types of Inheritance, `super()`, MRO, `isinstance()` & `issubclass()`
> - **Part 4 (1:25 – 1:45 | 20 Mins):** Polymorphism (Overriding + `super()`, Duck Typing, Built-in & Operator Overloading)
> - **Part 5 (1:45 – 2:00 | 15 Mins):** Abstraction (`abc` module, `ABC`, `@abstractmethod`) + Wrap-Up

---

## Part 1: Foundations of OOP, Variables, Methods & Chaining (30 Mins)

### 1. Class & Object (State, Behaviour, Identity)
- **Class:** A logical blueprint, template, or user-defined data type that defines attributes (data) and methods (actions). No memory is allocated for instance data until an object is created.
- **Object:** A real-world physical instance of a class occupying memory. Every object has 3 core properties:
  1. **State:** Represented by attributes/variables (e.g., `name = "Rohan"`, `marks = 85`).
  2. **Behaviour:** Represented by methods/functions (e.g., `study()`, `display()`).
  3. **Identity:** A unique memory address assigned to each object (checked via `id(obj)`).

```python
class Student:
    def study(self):
        print("Student is studying Python.")

s1 = Student()          # Object creation (Instantiation)
s1.study()              # Calling behaviour
print("Identity:", id(s1))
```

---

### 2. Constructor (`__init__`) & `self` Keyword
- **Constructor (`__init__`):** A special dunder (magic) method automatically invoked when a new object is created. Its primary job is to **initialize instance variables**.
- **`self` Keyword:** Refers to the **current calling object**. Python automatically passes the object reference as the first argument to instance methods. *(Note: `self` is a strong naming convention, not a reserved keyword).*
- **Types of Constructors in Python:**
  1. **Default / Non-Parameterized Constructor:** Takes only `self` (or uses default parameter values).
  2. **Parameterized Constructor:** Takes `self` plus custom arguments to initialize objects with unique data.
  *(Important Point: Python does **not** support constructor overloading—if you define multiple `__init__` methods, the latest one overwrites the previous ones).*

```python
class Car:
    # Parameterized Constructor (with default fallback)
    def __init__(self, brand="Tata", price=800000):
        self.brand = brand      # Instance variable
        self.price = price

c1 = Car()                      # Uses default values
c2 = Car("Mahindra", 1500000)   # Uses parameterized values
print(c1.brand, "|", c2.brand)
```

---

### 3. Types of Variables in a Class
1. **Instance Variables:** Defined using `self.var` inside `__init__` or methods. **Separate copy** is created for each object.
2. **Class (Static) Variables:** Defined inside the class body, outside any method. **Single shared copy** across all objects.
3. **Local Variables:** Defined inside a method without `self`. Accessible only inside that method.

```python
class Employee:
    company = "TechCorp"            # Class Variable (Shared by all)

    def __init__(self, name):
        self.name = name            # Instance Variable (Unique per object)

    def bonus(self):
        rate = 0.10                 # Local Variable (Only inside bonus())
        print(f"{self.name} at {Employee.company} gets {rate*100}% bonus")

e1 = Employee("Amit")
e2 = Employee("Neha")
e1.bonus()
```

---

### 4. Types of Methods in a Class (`self` vs `cls` vs Static)

| Method Type | Decorator | First Parameter | Can Access |
| :--- | :--- | :--- | :--- |
| **Instance Method** | None | `self` (Object ref) | Both Instance & Class variables |
| **Class Method** | `@classmethod` | `cls` (Class ref) | Only Class variables (also used as factory constructors) |
| **Static Method** | `@staticmethod` | None | Neither `self` nor `cls` (acts like a utility helper function inside class namespace) |

```python
class College:
    college_name = "IET Indore"

    def __init__(self, student):
        self.student = student

    def show_student(self):                 # Instance Method
        print(f"{self.student} -> {self.college_name}")

    @classmethod
    def change_college(cls, new_name):      # Class Method
        cls.college_name = new_name

    @staticmethod
    def is_passing(marks):                  # Static Method
        return marks >= 40

College.change_college("SGSITS Indore")
s = College("Kabir")
s.show_student()
print("Passed?", College.is_passing(75))
```

---

### 5. Dynamic Nature of Python Classes
- Unlike Java/C++, Python classes and objects are **dynamic**—you can add, modify, or delete attributes/methods at runtime.

```python
class Box:
    pass

b1 = Box()
b1.color = "Red"        # Dynamically added attribute to b1 only
Box.material = "Wood"   # Dynamically added class attribute to all objects
print(b1.color, b1.material)
```

---

### 6. Internal Method Call & Method Chaining (`return self`)
- **Internal Method Call:** Calling one method of the same class from inside another method using `self.method_name()`.
- **Method Chaining:** Calling multiple methods sequentially on the same object in a single line (`obj.m1().m2().m3()`). Achieved by returning `self` from each method.

```python
class Builder:
    def __init__(self):
        self.text = ""

    def add_hello(self):
        self.text += "Hello "
        return self                     # Enables Method Chaining

    def add_world(self):
        self.text += "World!"
        return self

    def build(self):
        self._display()                 # Internal Method Call
        return self.text

    def _display(self):
        print("Building string internally...")

msg = Builder().add_hello().add_world().build()
print(msg)  # Output: Hello World!
```

---

## Part 2: Encapsulation & Property Decorator (20 Mins)

### 1. Encapsulation & Access Specifiers
- **Encapsulation:** Wrapping data (variables) and methods together inside a single unit (class) and restricting direct unauthorized access to internal data.
- **Access Specifiers in Python (Convention-based):**
  1. **Public (`var`):** Accessible anywhere inside and outside the class.
  2. **Protected (`_var`):** Single underscore—convention signaling *"for internal/subclass use only"* (still accessible, not strictly enforced).
  3. **Private (`__var`):** Double underscore—triggers **Name Mangling** to prevent accidental access from outside.

### 2. Name Mangling
- When an attribute starts with `__` (and does not end with `__`), Python internally renames it to `_ClassName__varName`.

```python
class BankAccount:
    def __init__(self, balance):
        self._branch = "Main"       # Protected
        self.__balance = balance    # Private -> Mangled as _BankAccount__balance

acc = BankAccount(5000)
# print(acc.__balance)              # ❌ AttributeError
print("Via Name Mangling:", acc._BankAccount__balance)  # ✅ 5000 (Avoid in production!)
```

### 3. `@property` Decorator (Pythonic Getters & Setters)
- **Definition:** Allows you to access a method like a regular attribute while running validation logic behind the scenes.

```python
class Product:
    def __init__(self, price):
        self.__price = price

    @property
    def price(self):                # Getter
        return self.__price

    @price.setter
    def price(self, value):         # Setter with validation
        if value < 0:
            raise ValueError("Price cannot be negative!")
        self.__price = value

p = Product(100)
p.price = 250                       # Calls setter cleanly without parentheses
print("Updated Price:", p.price)    # Calls getter -> 250
```

---

## Part 3: Inheritance & MRO (35 Mins)

### 1. What is Inheritance?
- **Definition:** Mechanism where a **Child (Derived/Sub) Class** acquires properties and methods of a **Parent (Base/Super) Class**, promoting code reusability (`IS-A` relationship).

### 2. Types of Inheritance in Python
1. **Single Inheritance:** `Parent` $\rightarrow$ `Child`
2. **Multilevel Inheritance:** `GrandParent` $\rightarrow$ `Parent` $\rightarrow$ `Child`
3. **Hierarchical Inheritance:** One `Parent` $\rightarrow$ Multiple `Children` (`Child1`, `Child2`)
4. **Multiple Inheritance:** Multiple `Parents` (`Father`, `Mother`) $\rightarrow$ One `Child`
5. **Hybrid Inheritance:** Combination of two or more types above (e.g., Diamond Problem).

```python
# Single & Multilevel Inheritance Example
class Animal:
    def eat(self):
        print("Eating...")

class Dog(Animal):              # Single Inheritance
    def bark(self):
        print("Barking...")

class Puppy(Dog):               # Multilevel Inheritance
    def weep(self):
        print("Weeping...")

p = Puppy()
p.eat()
p.bark()
p.weep()
```

### 3. `super()` Keyword & MRO (Method Resolution Order)
- **`super()`:** Returns a proxy object that delegates method/constructor calls to the next class in the **MRO** chain (most commonly used to call parent `__init__`).
- **MRO (Method Resolution Order):** The exact order in which Python searches base classes for a method or attribute. Python uses the **C3 Linearization Algorithm** (Left-to-Right, Depth-First without duplicating shared ancestors). View via `ClassName.mro()` or `ClassName.__mro__`.

```python
class A:
    def show(self):
        print("Class A")

class B(A):
    def show(self):
        print("Class B")
        super().show()

class C(A):
    def show(self):
        print("Class C")
        super().show()

class D(B, C):                  # Multiple Inheritance (Diamond Structure)
    pass

d = D()
d.show()                        # Prints: B -> C -> A
print("MRO:", [cls.__name__ for cls in D.mro()])
```

### 4. `isinstance()` and `issubclass()`
- **`isinstance(obj, Class)`:** Returns `True` if `obj` is an instance of `Class` or any of its subclasses.
- **`issubclass(SubClass, ParentClass)`:** Returns `True` if `SubClass` inherits from `ParentClass`.

```python
print(isinstance(d, D))         # True
print(isinstance(d, A))         # True (A is an ancestor of D)
print(issubclass(D, B))         # True
print(issubclass(A, D))         # False
```

---

## Part 4: Polymorphism (20 Mins)

- **Definition:** *"Poly" = Many, "Morph" = Forms.* The ability of the same function, method, or operator name to behave differently depending on the object or context.
- *(Important Point: Python does **not** support traditional compile-time method overloading like Java/C++; instead, it uses default arguments/`*args` and Runtime Polymorphism).*

### 1. Method Overriding & `super()` in Overriding (Runtime / Dynamic Polymorphism)
- **Method Overriding:** When a Child class defines a method with the **exact same name and parameters** as its Parent class to provide a specialized implementation. Resolved at **runtime** based on the object type.

```python
class Vehicle:
    def start(self):
        print("Starting vehicle engine...")

class ElectricCar(Vehicle):
    def start(self):            # Overrides parent start()
        super().start()         # Calls parent logic first
        print("Battery systems active. Silent start!")

ev = ElectricCar()
ev.start()
```

### 2. Duck Typing (Dynamic Polymorphism)
- **Philosophy:** *"If it walks like a duck and quacks like a duck, then it is a duck."* Python doesn't check an object's class type—it only checks whether the object has the required method at runtime.

```python
class Laptop:
    def execute(self):
        print("Running VS Code on Laptop")

class Mobile:
    def execute(self):
        print("Running Python IDE on Mobile")

def run_code(device):           # Works with ANY object having .execute()
    device.execute()

run_code(Laptop())
run_code(Mobile())
```

### 3. Built-in & Operator Polymorphism (Operator Overloading)
- **Built-in Polymorphism:** `len("Python")` $\rightarrow$ `6`, `len([1, 2, 3])` $\rightarrow$ `3`. Same function, different types.
- **Operator Polymorphism:** `+` adds integers (`5 + 3 = 8`), concatenates strings (`"Hi " + "All"`), and can be customized for user classes using dunder methods (`__add__`).

```python
class Point:
    def __init__(self, x):
        self.x = x

    def __add__(self, other):   # Overloading the '+' operator
        return Point(self.x + other.x)

p1 = Point(10)
p2 = Point(20)
p3 = p1 + p2
print("Combined Point:", p3.x)  # Output: 30
```

---

## Part 5: Abstraction (15 Mins)

### 1. Abstraction, Abstract Class & `abc` Module
- **Abstraction:** Hiding complex internal implementation details and exposing only the essential interface/blueprint to the user.
- **Abstract Class:** A class that cannot be instantiated directly and serves as a strict contract for child classes.
- **How to Implement in Python:**
  1. Import `ABC` (Abstract Base Class) and `abstractmethod` from the built-in **`abc`** module.
  2. Inherit from `ABC`.
  3. Decorate abstract methods with `@abstractmethod` (they have no implementation in the parent class).
- **Important Rules Students Must Know:**
  - You **cannot create an object** of an abstract class (`TypeError`).
  - Every concrete child class **must override all `@abstractmethod` methods**, otherwise the child class also remains abstract and cannot be instantiated.
  - An abstract class **can** contain both abstract methods and normal (concrete) methods.

```python
from abc import ABC, abstractmethod

class PaymentGateway(ABC):          # Abstract Class
    @abstractmethod
    def pay(self, amount):          # Abstract Method (Mandatory for children)
        pass

    def receipt(self):              # Concrete Method (Inherited normally)
        print("Payment receipt generated.")

class UPI(PaymentGateway):
    def pay(self, amount):
        print(f"Paid ₹{amount} via UPI.")

# pg = PaymentGateway()             # ❌ TypeError: Can't instantiate abstract class
upi = UPI()
upi.pay(500)
upi.receipt()
```

---

## 🎯 Final Classroom Practice & Capstone Mini-Challenge (Last 5 Mins)
1. **Bank System (Encapsulation + Methods):** Create a `Wallet` class with private `__balance`, a `@property` getter, a `deposit(amt)` method returning `self` for chaining, and an `add_bonus()` method.
2. **Shape Area (Abstraction + Overriding):** Create an abstract class `Shape` with `@abstractmethod def area(self):` and implement `Circle` and `Rectangle` subclasses.
3. **MRO Check:** Create a Diamond inheritance structure (`A` $\rightarrow$ `B(A)`, `C(A)` $\rightarrow$ `D(B, C)`) and print `D.mro()`.