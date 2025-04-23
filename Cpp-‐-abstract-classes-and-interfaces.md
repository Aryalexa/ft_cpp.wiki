Subtype polymorphism, abstract classes, interfaces

### 🐡polymorphism
- Polymorphism allows the same interface or method to be used for different types or in different ways. 
- In C++, it’s primarily achieved through inheritance and virtual functions.

<details><summary>more</summary>

#### types
- Compile-Time Polymorphism (Static):
  - Achieved via function overloading, operator overloading, and template programming.
  - Resolved at compile-time.
```c++
printer.print(42);            // Calls print(int)
printer.print("Hello");       // Calls print(string)
```

- Runtime Polymorphism (Dynamic):
  - Achieved via inheritance and virtual functions.
  - The function to call is determined at runtime based on the type of the object, not the type of the pointer or reference. Resolved at runtime through dynamic dispatch.
  - Requires the use of a 'vtable' (virtual table) and is the basis for **subtype polymorphism**.


#### Subtype Polymorphism
- a specific kind of dynamic polymorphism where a derived class can be treated as its base class. 
- This allows objects of derived classes to be assigned to base class pointers or references, enabling runtime method overriding.

Key concepts
- A base class pointer/reference can point to an object of a derived class.
- To enable overriding in the derived class, the base class must declare its method as virtual.
- At runtime, the type of the object (not the pointer/reference type) determines which implementation of a virtual function is called.

> Subtype Polymorphism allows interface-based programming
> - Functions can work with a base class interface without being aware of the derived class specifics.
> - Promotes code extensibility and modularity.
> - Examples: `Figure` -> `Circle`, `Rectangle`. `Animal` -> `Lion`, `Bird`.
```c++
int main() {
    Base* ptr = new Derived();
    ptr->doSth(); // calls the Derived method
    delete ptr; // Calls both Derived and Base destructors

    Derived dObj;
    Base& ref = dObj; // Reference to Base, referring to a Derived object
    ref.doSth(); // Calls Derived::doSth() due to polymorphism
    return 0;
}
```
- in this case, the base class should always have a **virtual destructor** to ensure that the derived class destructor is called when deleting an object through a base class pointer.

</details>

### 🐡`virtual` keyword

<details><summary>virtual functions vs virtual inheritance</summary>

Virtual functions
- `virtual void func();`
- Virtual functions are resolved at runtime.
- Allows different behavior for derived class objects, even when accessed through a base class reference/pointer.

Virtual Inheritance
- Solves the diamond problem in multiple inheritance.
- ensures that derived classes like D only have one instance of A, avoiding ambiguity.
- It deals with data member duplication and constructor ambiguity in diamond inheritance.
- resolves in compile-time
- `class GG : virtual public AA {};`
```c++
class A {
public:
    int x;
};

class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};  // Only one shared instance of A is inherited
```
> Virtual functions focus on behavior (methods), while virtual inheritance focuses on data structure (instances of base classes).
> - They are independent concepts but can coexist in a program.

</details>

### 🐡copying: shallow and deep copies

Aspect	|Shallow Copy	|Deep Copy
--|--|--
Memory	|Copies pointers or references. |Allocates new memory and copies values.
Resource Sharing |Shared between objects. |Each object has its own copy.
Performance	|Faster but riskier.	|Safer but slower (extra memory allocation).
Issues	|Double-deletion, dangling pointers.	|None, as resources are independent.

Use Deep Copy when your class involves dynamically allocated memory or other shared resources.


### 🐡Abstract classes

Abstract classes in C++ are classes designed to act as a base class and cannot be instantiated on their own. They are often used to define a common interface for a family of derived classes.
- A class is considered abstract if it contains at least one pure virtual function. Using `= 0`.
```c++
class AbstractClass {
public:
    virtual void pureVirtualFunction() const = 0; // Pure virtual function
};
```
- You cannot create objects of an abstract class directly.
- If a derived class does not implement all pure virtual functions from its base class, it is also considered abstract and cannot be instantiated.
- Always provide a **virtual destructor** in base classes to ensure proper cleanup.
- Abstract classes are often used in polymorphism, where the base class provides a common interface for all derived classes.
- Interfaces are abstract classes with all their functions being pure virtual. A cpp file for implementation is no needed.

### 🐡dependencies between classes
Let's say
- Class `IChar` (interface) uses class `Mat`.
- Class `Mat` uses class `IChar`.

This causes circular dependencies. Possible solutions
- Use "Forward Declaration"
  - use `class MyClass;` instead of `#include "MyClass.hpp"`
  - allow you to tell the compiler that a class exists without including its full definition.
  - Pointers and references can be used because they don't require knowledge of the full class definition.

For this particular case:
- Because `IChar` is an interface and has no implementation, we can use a forward declaration here `class Mat;`
- When creating a derived concrete class of `IChar` we use both includes `#include "IChar.hpp"` (the base class) and `#include "Mat.hpp"` so that it can use `Mat` functions.
- For class `Mat`, that only knows about the interface and no its concrete derived classes, we can use `#include "IChar.hpp"` so this way `Mat` can use `IChar` functions.
