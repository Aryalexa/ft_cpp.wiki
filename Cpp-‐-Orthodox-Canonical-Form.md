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


## Canonical Orthodox Form: Best practices
#### copy-and-swap
- copy-and-swap idiom for **assignment** (operator=)
  - swap the members of the class
  - uses the swapped copy to destruct the original instance
  - the parameter is passed by value (copy)
  - advantages
    - cleaner, safer, avoids redundant cleanup.
    - avoid unnecessary delete operations
- keep the **copy constructor** and **operator=** separate
  - using operator= inside the copy constructor: not very efficient.
```c++
// private member: int *data;

// copy constructor
MyClass(const MyClass &other) :
  data(new int(*other.data)
{}
MyClass &operator=(MyClass other) { // pass by value (copy)
  std::swap(data, other.data);
  return *this;
  // other is destructed 
}
~MyClass() {
  delete data;
}
```
#### getters inside?
No. You should access members _directly_ inside the **copy constructor** and **copy assignment operator**, rather than using getters.
- more efficient
- more control - no no extra logic, unnecessary for copying.
- consistency - replicate directly the object's internal state
- encapsulation is respected
