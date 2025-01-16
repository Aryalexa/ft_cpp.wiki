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


Virtual keyword - polymorphism




Diamond inheritance

Variable shadowing

