## Inheritance

Basics

```c++
class Base {
    // Base class members
};

class Derived : public Base {
    // Derived class members
};
```

Access specifiers

Access Level in Base | Public Inheritance | Protected Inheritance | Private Inheritance
-- | -- | -- | --
public ➡ | public | protected | private
protected ➡ | protected | protected | private
private ➡ | Not accessible | Not accessible | Not accessible

Use public inheritance for "is-a" relationships.

### Types
Single, multiple, multilevel, hierarchical, hybrid

```c++
// multiple - use with caution as it can lead to ambiguity and complexity
class Parent1 { /*...*/ };
class Parent2 { /*...*/ };
class Child : public Parent1, public Parent2 { /*...*/ };

//multilevel
class Grandparent { /*...*/ };
class Parent : public Grandparent { /*...*/ };
class Child : public Parent { /*...*/ };

// Hierarchical - Multiple derived classes inherit from a single base class
class Base { /*...*/ };
class Child1 : public Base { /*...*/ };
class Child2 : public Base { /*...*/ };
```
### Protected members
Protected members of a base class are accessible in the derived class but not outside the class hierarchy.
- Protected members in a base class are initialized by the base class itself. Derived classes can only interact with them after initialization.
- If protected_member needs to be initialized, you must provide its value via the BaseClass constructor.

### constructor and destructors 
Order of Execution
- When constructing, 
  - the base class constructor is executed first, 
  -followed by the derived class constructor
- When destructing, 
  - the derived class destructor is executed first, 
  - followed by the base class destructor.

#### Explicit Calling of the Base Class Constructor
- By default, the default constructor (constructor with no arguments) of the base class is called automatically if it exists.
- If the base class has no default constructor or if you need to call a parameterized constructor of the base class, you must explicitly call it in the derived class constructor's initializer list.
```c++
Derived() : Base(42) { // Explicitly calling the parameterized constructor
    std::cout << "Derived constructor\n";
}
```

### Overriding member functions
The derived class can redefine functions of the base class. To achieve this:
- Use the same function signature.
- In C++11 and later, use the override keyword for clarity


### polymorphism
- it allows you to use a single interface to represent different types of objects.
#### types
- Compile-Time Polymorphism (Static Binding):
  - Achieved via function overloading and operator overloading.
  - The function to call is determined at compile-time.
```c++
printer.print(42);            // Calls print(int)
printer.print("Hello");       // Calls print(string)
```

- Runtime Polymorphism (Dynamic Binding):
  - Achieved via virtual functions.
  - The function to call is determined at runtime based on the type of the object, not the type of the pointer or reference.
```c++
class Animal {
public:
    virtual void sound() const {
        std::cout << "Animal makes a sound\n";
    }
};
...

Dog dog;
Cat cat;

makeAnimalSound(dog); // Output: Dog barks
makeAnimalSound(cat); // Output: Cat meows
```

### Virtual keyword
Use the `virtual` keyword in the base class to enable polymorphism.
When a member function is declared as virtual, the function to call is determined at runtime based on the type of the object, not the type of the pointer/reference.

- If you’re using polymorphism, the base class should always have a virtual destructor to ensure that the derived class destructor is called when deleting an object through a base class pointer.
```c++
int main() {
    Base* ptr = new Derived();
    delete ptr; // Calls both Derived and Base destructors
    return 0;
}
```

### Diamond inheritance
well-known problem in C++ caused by multiple inheritance, where a derived class inherits from two base classes that both derive from a common base class. This can lead to ambiguity and inefficiency, but C++ provides mechanisms to resolve these issues.
```
     A
   /   \
  B     C
   \   /
     D
```
- A is the common base class.
- B and C inherit from A.
- D inherits from both B and C.

When D tries to access members of A, ambiguity arises because it is unclear which copy of A (from B or C) should be used.

#### Solutions to the Diamond Problem

<details><summary>Virtual Inheritance</summary>

C++ provides **virtual inheritance** to ensure that only one copy of the common base class (A) is inherited, regardless of how many times it is included in the hierarchy.
```c++
class A {} // show() function
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};

D d;
d.show(); // works! No ambiguity; only one copy of A exists.
```
With virtual public A, both B and C share the same instance of A.
When D is created, there is only one copy of A in the memory.

- In virtual inheritance, the most derived class (e.g., D in this case) is responsible for initializing the common base class. The intermediate classes do not construct the virtual base class, even if their constructors are executed.

```c++
D() : A(42) {}
```
</details>

<details><summary>Explicit Scope Resolution</summary>

If you don’t want to use virtual inheritance, you can explicitly specify which base class’s version of A you want to use.

```
class A {} // show() function
class B : public A {};
class C : public A {};
class D : public B, public C {};

D d;
d.B::show(); // Calls A::show() from B's branch
d.C::show(); // Calls A::show() from C's branch

```
While this resolves ambiguity, it's not ideal because it bypasses polymorphism and introduces tight coupling to specific base classes.

</details>

### Variable shadowing

