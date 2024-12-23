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

## 2. NULL and nullptr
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

