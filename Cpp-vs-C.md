Best practices focuses on:
- writing safe and maintainable code
- leveraging STL (Standard Template Lib) and modern features
- Avoiding manual memory management unless absolutely necessary.

# Versions
c++98 (1998) vs c++11 (2011) vs c++11+ (14, 17, 20, 23)

98 (first standardisation)
- STL with containers (vector, map) and algorithms (sort)
- exceptions, namespaces, basic RAII concepts 🌼
- std::string
- basic support for templates, enabling generic programming
- Still relies heavily on manual memory management (new/delete) and raw pointers.

11 (modern c++)
- smart pointers for automatic mem mngmt
- move semantics for handling remporary objects (std::move and rvalue references) 🌼
- nullptr: a type-safe replacement for NULL
- range-based FOR loops, simplified iterations over containers
- lambdas for inline operations
- threading
- constexpr (const expr) for comile-time evaluation of functions and constants.
- uniform initialization ({} for variables and objects)
- auto Keyword (allows the compiler to deduce types automatically)




_🌼 needs more explanation_



# Best practices
## 1. C-types 
In C++ we avoid using C-types, except primitives.

C types
```c
// C TYPES
int *a;           // raw pointers
int arr[100];     // c-style arrays
char *str;
char strr[100];   // c-style strings
malloc();
free();           // manual memory management
```
Why? 
- Memory safety. C++ alternatives (`std::vector`, ..) automatically manage memory. Reducing the risk of memory leaks and undefined behaviour.
- Type safety. C++ abstractions `std::string` and `std::array` include built-in safeguards.
- Ease of use. easier to read and maintain, tasks become simpler.

Primitives: basic types like `int`, `float`, `double` and `char` are fundamental and are not tied to manual memory management.

## 2. NULL and nullptr (c++11+)
Best practice: Do not use `NULL`, use `nullptr`.
- In C, null is defined as `#define NULL 0`. In cm 0 can act as a null pointer constant.
- In C++, NULL is ambiguous. Overload could complicate things, integer vs pointer.
- `nullptr`was introduced in C++11. It is a type-safe null pointer constant.

```c++
void func(int);
void func(int *);
func(NULL); // !! ambiguous, int or int*?
func(nullptr);
``` 
## 3. Use STL containers
Instead of war arrays.
- `std::vector` for dynimic arrays
- `std::array` for fixed-size arrays
- `std::deque`, `std::list`, ... 

```c++
int arr[3] = {1,2,3};
std::vector<int> arr = {1,2,3};
``` 
## 4. Use `std::string`
```c++
char name[] = "Lily";
std::string name = "Lily";
```

---

> If your ultimate goal is to learn C++ and you don’t already know C, reading books or taking courses in C will not only waste your time, but it will teach you a bunch of things that you’ll explicitly have to un-learn when you finally get back on track and learn C++ (e.g., [malloc()](https://isocpp.org/wiki/faq/freestore-mgmt#new-vs-malloc), [printf()](https://isocpp.org/wiki/faq/input-output#iostream-vs-stdio), [unnecessary use of switch statements](https://isocpp.org/wiki/faq/virtual-functions), [error-code exception handling](https://isocpp.org/wiki/faq/exceptions), [unnecessary use of #define macros](https://isocpp.org/wiki/faq/inline-functions#inline-vs-macros), etc.).