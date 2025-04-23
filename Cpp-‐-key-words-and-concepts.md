<details><summary>🔹 the <code>friend</code> keyword</summary>

- In OOP, encapsulation ensures everything is its it place and protected.
- The `friend` keyword is a bypass that gives one class or function access to the **private** and **protected** members of another class.
- Using `friend` excessively can break encapsulation and make code harder to maintain. Use it only when absolutely necessary.
- Use Carefully for Testing: Friends are sometimes used in testing to grant access to private members for verification. This is fine in test code, but avoid doing it in production.
</details>

- 🔹 TTD - test-driven development
- 🔹 logging: debug, info, warning, error


<details><summary>🔹 the <code>struct</code> in C++</summary>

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
</details>


