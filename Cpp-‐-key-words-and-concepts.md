<details><summary>🔹 the <code>friend</code> keyword</summary>

- In OOP, encapsulation ensures everything is its it place and protected.
- The `friend` keyword is a bypass that gives one class or function access to the **private** and **protected** members of another class.
- Using `friend` excessively can break encapsulation and make code harder to maintain. Use it only when absolutely necessary.
- Use Carefully for Testing: Friends are sometimes used in testing to grant access to private members for verification. This is fine in test code, but avoid doing it in production.
</details>

- 🔹 TTD - test-driven development
- 🔹 logging: debug, info, warning, error


<details><summary>🔹 A <code>struct</code> in C++</summary>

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

<details><summary>🔹 "Placement-new" initialization</summary>

- a special form of the `new` operator.
- allows you to construct an object at a specific memory location. It requires an address.
```c++
Obj *ptr = new (existing_memory) Obj(args...);

Obj *x = new Obj; // default constr
new (x) Obj(arg); // init with another constr in the memory pointed by x.

// allocate raw memory and construct the object directly
void* rawMemory = operator new(sizeof(Obj)); // "operator new()" allocates mem
Obj* z = new (rawMemory) Obj(arg);
```
- Using placement-new on an already constructed object effectively "replaces" it, but it does not clean up the old object's resources. You may need to explicitly call the destructor before reinitializing.
</details>

<details><summary>🔹 <code>typedef</code> inside the class</summary>
Create an alias for the class. It can be used inside the class declaration and implementation, and outside too, because it is public.

```c++
class Account {
public:
	typedef Account    t; // declares an alias t for the class Account (type).
    ...
};
```
</details>
