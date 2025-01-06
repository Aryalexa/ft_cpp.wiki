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

### Syntax
- std::cout vs printf
- loop, conditionals, data types

### OOP
- classes, constructors, destructors, encapsulation, inheritance
- polymorphism (virtual functions)

### Memory Management
- RAII - destructors, closing files, releasing resources
- Smart pointers (c++11+)
- C++98 alt: handle raw pointers

### standard Lib
- Containers
- Algorithms
- Iterators

### Advances topics
- templates - generic code for multiple data types
```c++
template <typename T>
T add (T a, T b) {
  return a + b;
}
```
- exceptions: try-catch for error handling
- modern features (c++11+): move semantics, lambdas