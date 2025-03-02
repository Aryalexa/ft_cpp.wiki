# Casting
### Static casting

Done at compiling time.

The `&` in `static_cast<Base&>(x)` is critical because it ensures that you are casting x to a reference type (`Base&`) rather than making a copy of the object.

`static_cast<Base&>(x)` is better than `(Base)(x)` (C-style).

<details><summary>Reasons</summary>

- Type Safety
  - It checks the validity of the cast at compile time
  - C-style cast doesn't differentiate between different types of casts (e.g., `static_cast`, `reinterpret_cast`, etc.). It can perform dangerous casts without warnings, such as bypassing access controls or converting unrelated types.
- Efficiency
  - It operates at compile time and performs no unnecessary conversions. In contrast
  - C-style cast invokes a copy constructor (if available), creating a temporary object
- Avoiding Ambiguity
  - C-style casts are ambiguous because they attempt multiple cast types (e.g., `const_cast`, `reinterpret_cast`, `static_cast`, etc.) until one succeeds.
- No Accidental Object Slicing
- C-style casts can lead to object slicing because they can invoke copy constructors, inadvertently slicing off the derived parts of an object. `static_cast<Base&>(*this)` avoids slicing because it directly casts the reference, rather than creating a new temporary object.
```c++
class Base {
public:
    virtual void show() { std::cout << "Base show\n"; }
};

class Derived : public Base {
public:
    void show() override { std::cout << "Derived show\n"; }
};

int main() {
    Derived d;
    Base b1 = (Base)d;           // Slicing: Derived parts are lost
    b1.show();                   // Output: "Base show"

    Base& b2 = static_cast<Base&>(d); // No slicing: Reference remains
    b2.show();                   // Output: "Derived show"
}
```
</details>