> Orthodox Canonical Form
> - Default constructor
> - Copy constructor
> - Copy assignment operator
> - Destructor
>
> Or "Rule of 5", being the fifth:
> - Move Assignment Operator (C++11 and later)


- It's a set of 4 special member functions (5 in C++11+)
- they ensure proper behavior when dealing with resource management in a class (e.g., dynamic memory)
- critical when a class manages its own resources, like dynamically allocated memory, file handles, or other system resources.

Components
1. Default Constructor
  - Initializes an object when no arguments are provided.
  - Initializes members to default values.
```c++
// prototype
MyClass();
// call
MyClass a;
```

2. Destructor
  - Cleans up resources when the object goes out of scope.
  - Cleans up the allocated memory (`delete[] data`).
```c++
// prototype
~MyClass();
```

3. Copy Constructor
  - Defines how an object is copied from another object during initialization (e.g., `A a = b` or `A c(a)`).
  - Ensures that the two objects are independent.
  - A copy constructor should
    - Initialize the new object using values from the original object.
    - Ensure deep copying of dynamically allocated resources.
    - Avoid shallow copying of pointers or references.
```c++
// prototype
MyClass(const MyClass& other);
// call
MyClass b = a; //declaration + assignation
```

4. Copy Assignment Operator
  - Defines how an object is assigned the value of another object after being initialized (e.g., a = b).
  - First, it cleans up the current object’s resources.
  - Then, allocates new memory and copies the contents of the source object (other).
  - It also, handles self-assignment gracefully.
  - Returning *this allows chaining of assignments. `Cl a, b, c; a = b = c;` c -> b -> a.
```c++
// prototype
MyClass &operator=(const MyClass& other);
//definition
MyClass &MyClass::operator=(const MyClass &other) 
{...} // it returns itself: *this
// call
MyClass d;
d = b; // assignation
```

5.1. Move Constructor (C++11 and later)
  - Transfers ownership of resources from one object to another during initialization (e.g., `A a = std::move(b)`).

5.2. Move Assignment Operator (C++11 and later)
  - Transfers ownership of resources from one object to another during assignment (e.g., `a = std::move(b)`).

