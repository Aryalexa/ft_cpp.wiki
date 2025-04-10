## `struct` in C++
A `struct` in C++ is almost identical to a class. 
The main difference is default access level for its members :
- class -> private
- struct -> public

All members:
- Data members (variables)
- Member functions
- Nested types (inner structs, classes, typedefs, etc.)

```cpp
struct MyStruct {
    // public by default
    int x;            
    void print() { std::cout << x; }
};

class MyClass {
    // private by default
    int x;            
    void print() { std::cout << x; }
};
```

## `uintptr_t` in C++
`uintptr_t` is an unsigned integer type 
- guaranteed to be large enough to hold a pointer. 
- It is defined in `<cstdint>`
- Stores memory addresses as integers
- used for pointer arithmetic or bitwise operations on pointers safely
- ensures ptr/int safe conversion, without truncation issues.

```cpp
int x = 42;
int* ptr = &x;  // Pointer to an integer

// Convert pointer to integer
uintptr_t int_address = reinterpret_cast<uintptr_t>(ptr);

// Convert back to pointer
int* ptr_again = reinterpret_cast<int*>(int_address);

```
