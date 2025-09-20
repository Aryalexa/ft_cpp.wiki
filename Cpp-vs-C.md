The common subset of C and C++ is easier to learn than C. There will be less type errors to catch manually (the C++ type system is stricter and more expressive), fewer tricks to learn (C++ allows you to express more things without circumlocution), and better libraries available. The best initial subset of C++ to learn is not “all of C”.

> If your ultimate goal is to learn C++ and you don’t already know C, reading books or taking courses in C will not only waste your time, but it will teach you a bunch of things that you’ll explicitly have to un-learn when you finally get back on track and learn C++ (e.g., [malloc()](https://isocpp.org/wiki/faq/freestore-mgmt#new-vs-malloc), [printf()](https://isocpp.org/wiki/faq/input-output#iostream-vs-stdio), [unnecessary use of switch statements](https://isocpp.org/wiki/faq/virtual-functions), [error-code exception handling](https://isocpp.org/wiki/faq/exceptions), [unnecessary use of #define macros](https://isocpp.org/wiki/faq/inline-functions#inline-vs-macros), etc.).

See the versions to see the features included in C++ over the years.



# Best practices

Best practices focuses on:
- writing safe and maintainable code
- leveraging STL (Standard Template Lib) and modern features
- Avoiding manual memory management unless absolutely necessary.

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
- `nullptr` was introduced in C++11. It is a type-safe null pointer constant.

```c++
void func(int);
void func(int *);
func(NULL); // !! ambiguous, int or int*?
func(nullptr);
``` 

## 3. Use STL containers
Instead of raw arrays.
- `std::vector` for dynamic arrays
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

name.c_str() // string returns its "char *" version
```

## 5. input and output
Type-safe cin/cout for input/output. instead of printf and scanf
```c++
#include <iostream>

...

std::cout << "Hello!" << std::endl;

```


## 6. `malloc` vs `new`. `free` vs `delete`
In C++, we use arrays (Raw arrays) with new and delete.
Same for pointers.

```c++
// array of ints
int *ar = new int[n];
delete [] ar;

// array of objects
Obj *objs = new Obj[n]; // default constructor only
delete [] objs;


// pointer to a char
char *p = new char;
delele p;

// pointer to an object
Obj *o = new Obj; // same as new Obj() - the default constructor
delete o;

// pointer to an object
Obj *o = new Obj(3, "hi"); // using a specific constructor
delete o;

```


## 6. OO features like constructors

## 7. C vs C++: Switch vs Virtual Functions

### In C

* **No polymorphism** → behavior chosen manually.
* Common pattern: `switch` on type enum.
* Example:

  ```c
  switch(shape.type) {
      case CIRCLE:   draw_circle(shape); break;
      case RECT:     draw_rect(shape);   break;
  }
  ```
* Downsides: centralized logic, hard to extend.

### In C++

* **Polymorphism via inheritance + virtual functions**.
* Each class defines its own behavior.
* Example:

  ```cpp
  class Shape { public: virtual void draw() = 0; };
  class Circle: public Shape { void draw() override { /*...*/ } };
  class Rect:   public Shape { void draw() override { /*...*/ } };

  Shape* s = new Circle();
  s->draw(); // no switch
  ```
* Benefits: distributed logic, easy to extend.


### Relation

* **Switch (C)** = procedural dispatch.
* **Virtual functions (C++)** = built-in dynamic dispatch.
* Overuse of `switch` in C++ is a sign you’re not using polymorphism properly.



---
 [Learning C++ if you already know C](https://isocpp.org/wiki/faq/c)
