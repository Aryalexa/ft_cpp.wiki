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

reinterpret_cast is used for low-level casting. It allows you to cast between any two pointer or reference types (even types that aren't related through inheritance) and can be used to perform conversions that are normally unsafe or undefined. Essentially, reinterpret_cast allows you to tell the compiler to treat a piece of memory as if it were a different type.

When to use reinterpret_cast:

- Low-level casting: When you need to convert one pointer or reference type to another, regardless of their actual types. This is often used in cases like converting between different kinds of pointer types, or manipulating raw memory.
- Interfacing with hardware or system libraries: If you're working with raw memory or interfacing with system-level APIs that require specific data types (e.g., casting a pointer to an integer type or a pointer to a struct).
- Unsafe casting: If you need to cast between types that have no direct relationship (e.g., int* to char*, void* to a specific type of pointer).

Example of reinterpret_cast:
```cpp
Copy
int num = 42;
char* ptr = reinterpret_cast<char*>(&num);  // Treats the memory of `num` as a `char*`

// Let's print the bytes of `num` as characters
for (int i = 0; i < sizeof(num); ++i) {
    std::cout << ptr[i];  // This will output the raw byte values as characters
}
```
Note: reinterpret_cast is a powerful but dangerous tool because it bypasses type safety. It can easily lead to undefined behavior if misused, so it should only be used when you're certain that the cast is valid.


### dynamic_cast
dynamic_cast is a safe runtime check that is used specifically for polymorphic types (i.e., types that have at least one virtual function). It allows you to cast between pointers or references of types in a class hierarchy, ensuring that the cast is valid at runtime.

If you cast a pointer or reference to a base class to a derived class, dynamic_cast checks if the object being pointed to is actually of the derived class type (or a type that is further derived from it). If the cast is invalid (i.e., the object is not of the expected type), it returns nullptr (for pointers) or throws std::bad_cast (for references).

When to use dynamic_cast:
- Polymorphic types: Use dynamic_cast when you're dealing with polymorphic types (i.e., classes with virtual functions) and you need to perform safe downcasting.
- Type-safety in casting: If you want to ensure that the cast is valid at runtime, dynamic_cast is the way to go. It avoids the potential undefined behavior that could result from incorrect casting with reinterpret_cast.
- Cross-type casting within an inheritance hierarchy: When you need to cast from a base class to a derived class and are unsure whether the actual object is of the derived type, dynamic_cast is used to check at runtime.


## dynamic vs static
Works with	
- static: All types
- dynamic: Only with pointers/references to polymorphic types (virtual methods)

- Use static_cast when you're sure about the type at compile time and when working with related types (like between base/derived classes).
- Use dynamic_cast when working with polymorphic types and you need to safely downcast or check the actual type of an object at runtime.

### inheritance
In the context of inheritance, static_cast and dynamic_cast are used to perform type conversions between base and derived classes. However, the way they work in these cases differs significantly. Here's a detailed comparison of how static casting and dynamic casting behave in inheritance scenarios:

#### 1. Static Casting in Inheritance
static_cast is used for conversions between related types (such as between base and derived classes). In the context of inheritance, static_cast can be used to:

- Upcast (converting a pointer or reference of a derived class to a pointer or reference of a base class).
- Downcast (converting a pointer or reference of a base class to a pointer or reference of a derived class), but only if you're sure about the type relationship at compile time.

Example of static_cast in Inheritance:
```cpp
Copy
class Base {
public:
    virtual void show() { std::cout << "Base class" << std::endl; }
};

class Derived : public Base {
public:
    void show() override { std::cout << "Derived class" << std::endl; }
};

int main() {
    Derived d;
    Base* b = &d; // Upcasting: Derived* to Base* (implicit)
    
    // Upcasting (derived class pointer to base class pointer)
    Base* basePtr = static_cast<Base*>(&d); // OK, derived to base
    
    // Downcasting (base class pointer to derived class pointer)
    Derived* derivedPtr = static_cast<Derived*>(basePtr); // OK if basePtr is actually pointing to a Derived
    
    derivedPtr->show(); // Outputs: Derived class
}
```
- Upcasting (derived → base) is always safe and doesn't require any casting; it's implicit.
- Downcasting (base → derived) can be unsafe if the object is not actually of the derived type. In such cases, using static_cast could result in undefined behavior or incorrect results.
  - If you downcast from Base* to Derived*, and the object is not actually a Derived object, this will lead to undefined behavior because static_cast does not perform runtime type checking.

#### 2. Dynamic Casting in Inheritance
dynamic_cast is used for safe downcasting in inheritance hierarchies. It works with polymorphic classes (i.e., classes that have at least one virtual function). The key difference between dynamic_cast and static_cast in inheritance is that dynamic_cast performs runtime type checking and ensures that the cast is valid.

- Upcasting with dynamic_cast works the same way as static_cast, but it’s usually unnecessary because it’s always safe and implicit.
- Downcasting with dynamic_cast checks the actual type of the object at runtime and ensures that the cast is valid.

Example of dynamic_cast in Inheritance:
```cpp
class Base {
public:
    virtual void show() { std::cout << "Base class" << std::endl; }
    virtual ~Base() {}  // Virtual destructor to make the class polymorphic
};

class Derived : public Base {
public:
    void show() override { std::cout << "Derived class" << std::endl; }
};

int main() {
    Base* basePtr = new Derived();
    
    // Upcasting (derived class pointer to base class pointer)
    Base* upcastedBasePtr = dynamic_cast<Base*>(basePtr); // Implicit, works fine
    
    // Downcasting (base class pointer to derived class pointer)
    Derived* downcastedDerivedPtr = dynamic_cast<Derived*>(basePtr); // Works fine

    if (downcastedDerivedPtr) {
        downcastedDerivedPtr->show(); // Outputs: Derived class
    }

    Base* anotherBasePtr = new Base();
    Derived* invalidDowncast = dynamic_cast<Derived*>(anotherBasePtr); // Returns nullptr
    if (!invalidDowncast) {
        std::cout << "Invalid downcast" << std::endl;  // Will print "Invalid downcast"
    }

    delete basePtr;
    delete anotherBasePtr;
}
```
- Upcasting (derived → base) works just like static_cast, and it is implicit. You generally don’t need to use dynamic_cast for this, but it’s safe if used.
- Downcasting (base → derived) with dynamic_cast checks the actual type of the object at runtime:
  - If the cast is valid (the object is actually of the derived type), it returns a pointer to the derived class.
  - If the cast is invalid (the object is not of the derived type), it returns nullptr (for pointers) or throws a std::bad_cast exception (for references). This is the key difference from static_cast, which doesn't do any runtime checks.

Key Differences in Inheritance Scenarios:

Aspect|	Static Cast (static_cast)	|Dynamic Cast (dynamic_cast)
------|------------------------------|--------------------
Upcasting	|Implicit, always safe	|Implicit, always safe
Downcasting	|Unsafe if the object is not actually of the derived type; can lead to undefined behavior	|Safe with runtime checking; returns nullptr (for pointers) or throws std::bad_cast (for references) if the cast is invalid
Works with	|Works with any type (no need for virtual methods)	|Works only with polymorphic types (classes with at least one virtual function)
Performance	|Faster, no runtime overhead	|Slightly slower due to runtime checks
Use case	|Use when you know the type at compile-time (e.g., when working with types that are related in the class hierarchy)	|Use when the actual type may vary at runtime, and you need safe downcasting (especially with polymorphic objects)


Conclusion:
- static_cast is used when you are certain about the type of the object, typically for upcasting or downcasting when you know the relationship between base and derived types at compile time.
- dynamic_cast is safer when downcasting in inheritance hierarchies, especially when dealing with polymorphic classes, as it ensures the cast is valid at runtime and avoids undefined behavior.

# Conversion functions

functions | purpose
-- | --
`atof` | converts a byte string to a floating point value
`stof`(C++11), `stod`(C++11), `stold`(C++11) | converts a string to a **floating point** value
`strtof`(C++11), `strtod`, `strtold`(C++11) | converts a byte string to a floating-point value
-- | --
`atoi`, `atol`, `atoll`(C++11) | converts a byte string to an **integer** value
`stoi`(C++11), `stol`(C++11), `stoll`(C++11) | converts a string to a signed integer
`strtol`, `strtoll`(C++11) | converts a byte string to an integer value
-- | --
`from_chars`(C++17) | converts a character sequence to an integer or floating-point value

```c++
double atof( const char* str ); // 🌺

float       stof ( const std::string& str, std::size_t* pos = nullptr ); // (since C++11)
double      stod ( const std::string& str, std::size_t* pos = nullptr ); // (since C++11)
long double stold( const std::string& str, std::size_t* pos = nullptr ); // (since C++11)

float       strtof ( const char* str, char** str_end ); // (since C++11)
double      strtod ( const char* str, char** str_end ); // 🌺
long double strtold( const char* str, char** str_end ); // (since C++11)

int       atoi( const char* str ); // 🌺
long      atol( const char* str ); // 🌺
long long atoll( const char* str ); // (since C++11)
```

# Limits
```c++
#include <limits>
// std::numeric_limits<int>::min()
// std::numeric_limits<int>::max()
// std::numeric_limits<float>::lowest()
// std::numeric_limits<float>::max()

```
Type | Max Value | Min (Most Negative) | Notes
-- | -- | -- | --
int | 2147483647 (INT_MAX) | -2147483648 (INT_MIN) | 32-bit on most systems
long | 2147483647 or 9223372036854775807 | Depends on platform (32/64-bit) | Use std::numeric_limits<long>::max()
float | 3.4028235e+38F | -3.4028235e+38F | ~6-7 digits precision
double | 1.7976931348623157e+308 | -1.7976931348623157e+308 | ~15-17 digits precision

# Float and double

- double uses 64 bits (~15-17 decimal digits of precision)
- float uses 32 bits (~6-7 decimal digits of precision)

## Float
A float in C++ is a 32-bit IEEE 754 value:
- 1 bit for sign (0 for positive, 1 for negative)
- 8 bits for exponent (Encodes range, with a bias of 127)
- 23 bits for significant digits (mantissa)
- The mantissa actually holds 24 bits of precision, because there’s an implicit leading 1 in normalized numbers. This is called the hidden bit or implicit bit.

1. 🔍 Precision
You get ~7 decimal digits of precision with a float.
- So 1234567.0f → ok
- But 12345678.0f → may lose the last digit or be rounded.

Because only 23 (actually 24 with implicit bit) binary digits are stored, that’s not enough to represent:
- All large integers accurately beyond 16,777,216.
- All tiny fractional numbers exactly.

2. 📏 Range
You can represent numbers roughly in the range:
- Minimum: ~1.2 × 10⁻³⁸
- Maximum: ~3.4 × 10³⁸
- But again, only with 7 digits of accuracy.

## Double
A double has twice the size of a float, which gives it significantly more precision and range.
C++ double — IEEE 754 64-bit Floating Point
- 1 bit for sign (0 for positive, 1 for negative)
- 11 bits for exponent (Encodes range, with a bias of 1023)
- 52 bits for significant digits (mantissa)
- with the implicit leading 1, of course, so the effective precision is 53 bits.

1. 🔍 Precision
- About 15 to 16 decimal digits

2. 📏 Range
- Minimum: ~2.2 × 10⁻³⁰⁸
- Maximum: ~1.8 × 10³⁰⁸
- enormous


## Comparison table

Feature | `float` (32-bit) | `double` (64-bit) | `long double` (compiler-dependent)
-- | -- | -- | --
**Precision** | ~7 digits | ~15–16 digits | ~18–21 digits (typically)
**Range** | ±3.4 × 10³⁸ | ±1.8 × 10³⁰⁸ | Wider than double (depends)
**Size** | 4 bytes | 8 bytes | 8–16 bytes (varies by platform)
**Performance** | Faster, less accurate | Balanced | Slower, more accurate (not always needed)


## Casting from `double` to `float`

### 1. Precision Loss Is Inevitable
When you cast a `double` to a `float`:
- You go from ~15–16 decimal digits to just ~7.
- **Large numbers** (near `1e38`) or **many decimals** will lose precision.

> Example:
```cpp
double d = 123456789.123456789;
float f = static_cast<float>(d);
std::cout << f;  // Outputs: 123456792.0 or similar (imprecise)
```

### 2. Float Can’t Represent All Integers > 16M
If your `double` has a value like `999999999999999.0` (15 digits), converting to `float` means:
- It may **round up/down** to the **nearest representable float**.
- Integers ≥ 16,777,217 (`2^24 + 1`) are no longer precisely stored in `float`.

### 3. Decimal Overflow Happens
Numbers like `2147483647.0f` (largest 32-bit signed int) might **get rounded** to `2147483648.0f` due to the float's limited mantissa.



> Best Practices
> - ✅ Stay in `double` unless you **need float for performance/memory** (e.g., large arrays in graphics).
> - ✅ When casting, always consider rounding errors.
> - ✅ Use `<limits>` (`std::numeric_limits<float>::max()`) to check representable ranges.

