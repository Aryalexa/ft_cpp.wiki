
📘📗 OOP

- classes, constructors, destructors, encapsulation, inheritance
- polymorphism (virtual functions)

- encapsulation: private and protected members of a class


#### classes - organizing files
- best practice: separate the declaration (.h) and implementation (.cpp)
- it's best to have one class per pair of .h and .cpp files.

```
project/
├── Makefile
├── main.cpp        # Entry point of the program
├── MyClass.h       # Header file for MyClass
├── MyClass.cpp     # Implementation file for MyClass
```

#### classes - Header files (.h)
Used for defining the interface of your class. (what the class does)

Usually contain
- guards or `#pragma once`
- necessary includes
- class declaration: member variables + method prototypes
```c++
#ifndef MYCLASS_H    // Include Guard Start
#define MYCLASS_H

#include <string>    // Only include what's necessary

class MyClass {
private:
    int id;
    std::string name;

public:
    // Constructor
    MyClass(int id, const std::string& name);

    // Member function
    void display() const;
};

#endif // MYCLASS_H  
```

#### Implementation - Source files (.cpp)
- Keep your class's logic and method definitions separate from the interface. (how it works)
- implement the methods declared in the .h
- include the corresponding .h file.
```c++
#include "MyClass.h"
#include <iostream>

// Constructor Implementation
MyClass::MyClass(int id, const std::string& name)
    : id(id), name(name) {}

// Method Implementation
void MyClass::display() const {
    std::cout << "ID: " << id << ", Name: " << name << std::endl;
}
```
#### constructors and destructors
🏗
#### initializing members
- Prefer Member Initializer Lists
  - Use member initializer lists to initialize class members, especially if they are const, references, or members of a base class.
  - Direct initialization in the initializer list is more efficient than assigning values inside the constructor body.
  - Members are initialized in the order they are declared in the class, not in the order they appear in the initializer list.
- Base Class Members Are Initialized via Base Class Constructor
  - The base class constructor is responsible for initializing its own members.
  - If a derived class needs to influence base class initialization, it must pass parameters to the base class constructor using the initializer list.
- Const and Reference Members Must Be Initialized
  - `const` and reference members must be initialized in the initializer list because they cannot be assigned to after construction.
#### static members
- static member variables must be defined outside the class (in one .cpp file)

... 🏗
