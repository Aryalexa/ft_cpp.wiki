# Casting
conversion process wherein data can be changed from one type to another.

- implicit conversions
```cpp
float f = my_int; // conversion triggered
```
- explicit conversions - the programmer decides
```cpp
float f = (float) my_int / 10;
```

🌳 In C++, there are four types of casting operators.
- `static_cast` - normal type conversions
- `const_cast` - adding or removing const
- `reinterpret_cast` - low-level pointer manipulation
- `dynamic_cast` - used for handling polymorphism

🌳 C-Style Casting is unsafe

It is available for backward compatibility, but it is considered unsafe and error-prone compared to C++'s more explicit casting mechanisms.
- It can perform any of the following casts:
  - `static_cast`
  - `const_cast`
  - `reinterpret_cast`
  - and
    - `void*` conversions
    - base-to-derived and derived-to-base conversions, and 
    - conversions that may involve risky assumptions about memory or object layout.
- ⚠️ these casts are too general. The compiler cannot tell what type of cast you're performing, which creates ambiguity.
- ⚠️ it can implicitly cast between types that should not be compatible, or between types that are only compatible in specific scenarios.
- ⚠️ no automatic runtime checks (unlike dynamic_cast)
- ⚠️ perform low-level manipulations of memory or pointers without restrictions (unlike reinterpret_cast), that can lead to segfaults, data corruption, undefined behavior. In C++, it’s recommended to avoid these low-level casts unless absolutely necessary, and even then, reinterpret_cast should be used with extreme caution.


### Static casting
```static_cast<type>(expression);```

- Allows safe conversions between related types (e.g., base-to-derived class or numeric conversions).
- Checks type compatibility at compile-time.
- > Ensures type safety and will not allow invalid casts.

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

### Const casting
`const_cast<type>(expression);`

To put or remove the const-ness of a variable.

If you find yourself using this cast, you should stop and rethink your design.

### reinterpret_cast
`reinterpret_cast<type>(expression);`

- can convert from any built-in type to any other, and from any pointer type to another pointer type.
- can convert between built in data types and pointers without any regard to type safety or const-ness.
- This particular cast operator should be used only when absolutely necessary.

