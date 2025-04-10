## `struct` in C++
A `struct` in C++ is almost identical to a class. 
The main difference is default access level for its members :
- class -> private
- struct -> private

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