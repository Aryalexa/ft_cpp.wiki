# memory allocation, pointers, references

## memory 
Memory in C++ is categorized into:

- Static memory: Allocated at _compile time_ and persists throughout the program's execution.
- Stack memory: **Automatically** managed; stores _local variables_.
- Heap memory (_dynamic_ memory): Must be explicitly allocated and deallocated by the **programmer**.

**Dynamic mem mngmt**: In C, you use `malloc` and `free` for dynamic memory allocation. In C++, you use `new` and `delete` for heap allocation.
```c++
// raw pointer example
int* ptr = new int(42);  // Allocate memory for an integer
std::cout << *ptr << std::endl;
delete ptr;             // Free the allocated memory
```
- remember to delete every memory allocated with new
- Prefer automatic memory management with containers like std::vector or smart pointers (C++11+).



## pointers
- new + delete for pointers
- `new` allocates dynamic memory (heap memory)

```c++
int *pi = new int;
MyClass *po = new MyClass; // allocates mem and calls default constr (no params)
MyClass *po2 = new MyClass("hi"); // allocates mem and calls corresponding constr

po->doSth();

//dont forget to free mem with delete
delete pi;
delete po;
delete po2;
```
- local variables are automatically managed (stack mem)
```c++
// local variables
MyClass ob1; // calls default constr
MyClass ob2("bye"); // call corresponding constr

ob1.doSth();
```

## raw arrays
- new + delete for arrays

<details><summary>🔹 raw arrays</summary>

```c++
int *ints = new int[N];
MyClass *objs = new MyClass[N]; // allocates mem and calls default constr (no params)
objs[0]->doSth();

// Obj *array = new Obj("hi")[N]; // FAILS - you cannot call a constr w params here
// SOLUTION: alloc + placement-new init
Obj* array = new Obj[N]; // Calls the default constructor for each Obj
// Use placement-new to initialize each object with the param
for (int i = 0; i < N; ++i) {
    new (&array[i]) Obj(name); // Placement-new initializes each object
}

//dont forget to free mem with delete
delete [] ints;
delete [] objs;
delete [] array;
```
</details>

## pointers and references
- pointer - A pointer stores the memory address of a std::string.
```c++
Obj* ptr = &sth;           // Pointer
// ptr contains the memory address
// *ptr access the value stored in the address -> it dereferences the pointer to access or modify the value
```
- reference - A reference is an alias, meaning it refers directly to the original object.
```c++
Obj& ref = orig;            // Reference
// ref works as orig
// any modification to ref changes orig

```
- `char *&var` a reference of a pointer
- `char &*var` a pointer of a reference

## using references

- return a constant type: `const int func();`
- constant function: `char func() const;`
  - the object that calls this function can be a const
  - it's guaranteed that the function cannot modify the object calling.
- return a const reference: `const int &func() const;`
  - common best practice when when exposing internal data to preserve encapsulation.
  - a copy is not made -> efficient (reference)
  - the user cannot modify the private variable -> safe (first const)
  - the programmer ensures this function does not modify the calling object -> safe (second const)
- a reference as a function argument `void func(int &arg);`
  - the function receives a reference to the original variable: we could modify it, we have access to its original address.

- a reference as a private member `private: int &member;` - it cannot be null/garbage so it should be initialized in the constructor. A pointer can be null or not being initialized.
- A reference cannot be reassigned once it is initialized. This makes it unsuitable for cases where the variable value is not provided at construction and needs to be set or changed later.

# memory management: advance

- RAII - destructors, closing files, releasing resources
- Smart pointers (c++11+)
- C++98 alt: handle raw pointers