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

📗 Syntax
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

### 📗 Syntax
- std::cout vs printf (i/o)
- loop, conditionals, data types
#### Input/Output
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
### 📗 OOP
- classes, constructors, destructors, encapsulation, inheritance
- polymorphism (virtual functions)

### 📗 Memory Management
- RAII - destructors, closing files, releasing resources
- Smart pointers (c++11+)
- C++98 alt: handle raw pointers

### 📗 standard Lib
- Containers
- Algorithms
- Iterators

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