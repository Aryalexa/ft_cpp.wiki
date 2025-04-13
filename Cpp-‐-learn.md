Basing our learing on the book A Tour of C++ by Bjarne Stroustrup (the creator of C++) (the book assumes you will write modern c++ when possible),  we have 2 main parts:

Basic of the language
- syntax, semantics, core constructs 🌼

Standard Library
- containers, algorithms, utilities

## Key ideas
- c++ is multi-paradigm: procedural, OO, and generic paradigms 🌼
- c++ prioritises performance, fine-grain control and static typing
- c++ is the language + the standard library
- RAII (Resource acquisition is initialisation):
  - resources (memory, file handlers, etc) should be tied to object lifetimes, so they are automatically released when no longer needed.
  - I.e: Using std::vector instead of a raw array. It cleans after itself automatically.
- Best practices: efficient and safe code
  - avoid memory management when possible: C++ requires careful use of resources unless you use smart pointers (modern c++) or rely on containers.
  - value semantics over raw pointers unless necessary 🌼
- High-level abstraction
  - templates: generic codes for multiple types (std::vector<T> works for int, double, ..)
  - lambdas (c++11+)


_🌼 needs extra explanation_

## Learning steps

📗 Basics
- std::cout vs printf
- loop, conditionals, data types

📗 OOP
- classes, constructors, destructors, encapsulation, inheritance
- polymorphism (virtual functions)

📗 Memory Management
- RAII - destructors, closing files, releasing resources
- Smart pointers (c++11+)
- C++98 alt: handle raw pointers

📗 standard Lib
- Containers
- Algorithms
- Iterators

📗 Advances topics
- templates - generic code for multiple data types
```c++
template <typename T>
T add (T a, T b) {
  return a + b;
}
```
- exceptions: try-catch for error handling
- modern features (c++11+): move semantics, lambdas


---

### 📗 Basics
- std::cout vs printf (i/o)
- loop, conditionals, data types
<details> <summary> 🔹 <h4>Input/Output: <code>std::cout</code> vs `printf` (i/o) </h4>
</summary>

C++ uses the iostream library for input/output (instead of printf and scanf).
```c++
int x;
std::cout << "Enter a number: ";
std::cin >> x;
std::cout << "You entered: " << x << std::endl;
```
- they are type-safe and more readable, no need for format specifiers
- output format manipulation
```c++
#include <iomanip>  // For manipulators
std::cout << std::fixed << std::setprecision(2) << 3.14159;  // Outputs 3.14
```
</details>

#### Loops
- `for` loop, `while` loop, `do-while` loop
```c++
    for (int i = 0; i < 5; ++i) {
        ...
    }

    int i = 0;
    while (i < 5) {
        ...
        ++i;
    }

    int j = 0;
    do { // the loop executes at least once.
        ...
        ++j;
    } while (j < 5);

```
- index-based loops to traverse containers (that support indexes)
```c++
std::vector<int> vec = {1, 2, 3, 4, 5};
// Index-based traversal
for (size_t i = 0; i < vec.size(); ++i) {
    std::cout << vec[i] << " ";  // Outputs: 1 2 3 4 5
}
```
- iterators - used to traverse containers
```c++
std::vector<int> vec = {1, 2, 3, 4, 5};
// Iterator-based traversal
for (std::vector<int>::iterator it = vec.begin(); it != vec.end(); ++it) {
    std::cout << *it << " ";  // Outputs: 1 2 3 4 5
}
```
  - vec.begin() and ve.end() returns an iterator
  - `*it` dereferences the iterator to access the value.
- reverse iteration ``for (std::vector<int>::reverse_iterator rit = vec.rbegin(); rit != vec.rend(); ++rit) {...}``
- iterators when we don't want to modify the elements ``std::vector<int>::const_iterator it = vec.begin(); ...``

- Range-based `for` loops (C++11+)
```c++
for (int val : vec) {  // Modern C++11+
    std::cout << val << " ";
}
```
#### Passings arguments
General methods
- Pass by **value** `void function(Type arg);`
   - a copy is created, you don't want to change the original value.
- Pass by **reference** `void function(Type &arg);`
  - modify the original value
- Pass by **constant reference** `void function(const Type &arg);`
  - read-only. prevent modification without creating a copy.
- Pass by **pointer** `void function(Type *arg);`
  - null pointers are available, your logic asks for pointers.
- Pass by Rvalue Reference (C++11+) `void function(Type &&arg);`
  - for handling temporary objects efficiently

Best practices by type
- primitive types (int, float, char) 
  - pass by value
  - need to modify the original value? by pointer or reference
- Large objects (string, vector, custom classes)
  - read-only -> by const ref
  - modify -> by ref
  - avoid pass by value - copies are expensive
- Arrays - by pointer or ref (`int (&arr)[5]`). Consider std::vector or std::array.
- Functions - by pointer or use `std::function`

Scenarios
- Function doesn’t modify the argument -> Pass by constant reference (`const &`).
- Function modifies the argument -> Pass by reference (&) or pointer (*).
- Working with small, lightweight data types -> Pass by value.
- Working with large, expensive-to-copy types -> Pass by constant reference (`const &`).
- Handling temporary objects (C++11+) -> Pass by rvalue reference (&&).
- Accepting optional/nullable arguments -> Pass by pointer (*).
- Working with arrays -> Pass by pointer or reference.


### 📗 OOP
- classes, constructors, destructors, encapsulation, inheritance
- polymorphism (virtual functions)

- encapsulation: private and protected members of a class


#### classes - organizing files
- best practice: separate the declaration (.h) and implementation (.cpp)
- it's best to have one class per pair of .h and .cpp files.

```
project/
├── Makefile
├── main.cpp        # Entry point of the program
├── MyClass.h       # Header file for MyClass
├── MyClass.cpp     # Implementation file for MyClass
```

#### classes - Header files (.h)
Used for defining the interface of your class. (what the class does)

Usually contain
- guards or `#pragma once`
- necessary includes
- class declaration: member variables + method prototypes
```c++
#ifndef MYCLASS_H    // Include Guard Start
#define MYCLASS_H

#include <string>    // Only include what's necessary

class MyClass {
private:
    int id;
    std::string name;

public:
    // Constructor
    MyClass(int id, const std::string& name);

    // Member function
    void display() const;
};

#endif // MYCLASS_H  
```

#### Implementation - Source files (.cpp)
- Keep your class's logic and method definitions separate from the interface. (how it works)
- implement the methods declared in the .h
- include the corresponding .h file.
```c++
#include "MyClass.h"
#include <iostream>

// Constructor Implementation
MyClass::MyClass(int id, const std::string& name)
    : id(id), name(name) {}

// Method Implementation
void MyClass::display() const {
    std::cout << "ID: " << id << ", Name: " << name << std::endl;
}
```
#### constructors and destructors
🏗
#### initializing members
- Prefer Member Initializer Lists
  - Use member initializer lists to initialize class members, especially if they are const, references, or members of a base class.
  - Direct initialization in the initializer list is more efficient than assigning values inside the constructor body.
  - Members are initialized in the order they are declared in the class, not in the order they appear in the initializer list.
- Base Class Members Are Initialized via Base Class Constructor
  - The base class constructor is responsible for initializing its own members.
  - If a derived class needs to influence base class initialization, it must pass parameters to the base class constructor using the initializer list.
- Const and Reference Members Must Be Initialized
  - `const` and reference members must be initialized in the initializer list because they cannot be assigned to after construction.
#### static members
... 🏗

### 📗 Memory Management
- RAII - destructors, closing files, releasing resources
- Smart pointers (c++11+)
- C++98 alt: handle raw pointers

#### Memory
Memory in C++ is categorized into:

- Static memory: Allocated at _compile time_ and persists throughout the program's execution.
- Stack memory: **Automatically** managed; stores _local variables_.
- Heap memory (_dynamic_ memory): Must be explicitly allocated and deallocated by the **programmer**.

**Dynamic mem mngmt**: In C, you use `malloc` and `free` for dynamic memory allocation. In C++, you use `new` and `delete` for heap allocation.
```c++
// raw pointer example
int* ptr = new int(42);  // Allocate memory for an integer
std::cout << *ptr << std::endl;
delete ptr;             // Free the allocated memory
```
- remember to delete every memory allocated with new
- Prefer automatic memory management with containers like std::vector or smart pointers (C++11+).

### 📗 standard Lib
- Containers
- Algorithms
- Iterators

#### Containers
They are data structures provided by the C++ Standard Template Library (STL). 
- They manage memory automatically and offer built-in operations like adding, removing, and iterating over elements.
  - std::vector - dynamic array with automatic resizing
    - contiguous memory (O(1) to insert/delete at the end, O(n) elsewehere)
    - random access ([] op, at()) (O(1) for random access)
  - std::array* (C++11)
    - raw c-style arrays (`int ar[5]`) are not containers - fixed size, fast and lightweight
    - `std::array<int> arr` is a container (c++11) - fixed size, safe access, itarators support
  - std::list - doubly-linked list
    - no random access (O(n) to traverse)
    - efficient insertions/deletions (O(1)) at any position if you use an iterator 🌼
  - std::deque - double-ended queue
  - std::map - associative container w key-value pairs (sorted)
  - std::set - collection of unique elements (sorted)
- Seeing a performance table could be interesting

#### Containers Operations
Common Operations
- Iterators (begin(), end(), rbegin(), rend()).
- Element access (at(), [] op, front(), back())
- Modifiers (push_back, insert, erase, clear).
- Capacity (size(), empty(), max_size()).

Container-Specific Highlights
- std::vector: Dynamic resizing, random access, efficient traversal. (resize, reserve)
- std::list: Fast insertion/deletion at _any position_.
- std::map/std::set: efficient _searches_ (insert, find (by key), count (checker), erase)
- std::deque: Fast insertions/removals _at both ends_. push and pop for front and back

### 📗 Advances topics
- templates - generic code for multiple data types
```c++
template <typename T>
T add (T a, T b) {
  return a + b;
}
```
- exceptions: try-catch for error handling
- modern features (c++11+): move semantics, lambdas