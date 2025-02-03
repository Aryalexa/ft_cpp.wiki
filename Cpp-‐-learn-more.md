### Namespaces
Namespaces allow you to organize code and avoid naming conflicts.

- You can define your own namespaces.
```c++
namespace myNamespace {
    int value = 42;
    void myfunction() {
       ...
    }
}
```

- You can access namespaces elements
```c++
myNamespace::myfunction();
```

- the `using` keyword. It can import an element from the namespace or the entire namespace.
```c++
// using
using myNamespace::value; // now use just value
std::cout << value << std::endl;

// using namespace
using namespace myNamespace; // now you can use its elements without `myNamespace::`
myfunction();
```
- Use namespaces (`std`, custom) for code organization and to avoid name conflicts.
- Avoid `using namespace` in headers or global scope for larger projects. Importing only some elements is ok.
- The placement for the `using`: (ie:  `using std::cout`)
  - inside a function - limited scope
  - at the top of a .cpp file
    - avoid polluting header files, this pollutes global scope for all files that include the header.



#### std lib's header files
Example of a header file
- `<cctype>` is part of the C++ Standard Library.
- `<cctype>` belongs to the Standard Library's header files for character handling.
- It’s a C++ wrapper for the C <ctype.h> header, which provides similar functionality.
- If you include `<ctype.h>` instead of `<cctype>`, the functions are in the global namespace.

#### the `std` namespace
All standard library features are part of the std namespace
```c++
#include <iostream>
...
std::cout << "Hello, World!" << std::endl;
```
- To avoid writing `std::` repeatedly, you can use `using namespace std;`. However, importing std globally is discouraged in large programs due to potential naming conflicts.

### Iterators: when to use them
use them when
1. Container Doesn't Support Indexing
- Containers like list, map, set does not, the only way to traverse them efficiently is with iterators.
- For containers like std::vector or std::deque, **index**-based loops are often simpler and more readable.

2. Performing Reverse Iteration
- using reverse iterators `rbegin()` and `rend()`
3. Algorithm integration
- Many STL algorithms (e.g., std::sort, std::find) accept iterators as input. 
```c++
std::vector<int> vec = {3, 1, 4, 1, 5};
std::sort(vec.begin(), vec.end());  // Sorts the vector using iterators
```



### Iterators: `++it` is more efficient than `it++`
- `++it` (Pre-Increment): Increments the iterator and returns the incremented iterator.
- `it++` (Post-Increment): Increments the iterator but returns a copy of the iterator before incrementing.
- creating a temporary copy for iterators (especially for containers like `std::list` or `std::map`) is expensive and unnecessary.
- For simple data types like integers, there's no noticeable performance difference.

```c++
std::list<int> lst = {1, 2, 3};
for (std::list<int>::iterator it = lst.begin(); it != lst.end(); ++it) {
    std::cout << *it << " ";  // Outputs: 1 2 3
}
```
- For containers where iterators involve complex operations (e.g., `std::map` or `std::set`), always prefer `++it` over `it++` unless you specifically need the behavior of post-increment (i.e., a copy of the iterator before incrementing).




### default function args
C++ allows default arguments in function declarations (not allowed in C)

```c++
#include <iostream>
void greet(const std::string& name = "Guest") {
    std::cout << "Hello, " << name << "!" << std::endl;
}

int main() {
    greet();            // Outputs: Hello, Guest!
    greet("Alice");     // Outputs: Hello, Alice!
    return 0;
}
```

### Function Overloading
In C++, you can have multiple functions with the same name, provided they have different parameter types or numbers.
```
void print(int x) { ... }
void print(double x) { ... }
int main() {
    print(10);    // Calls the int version
    print(3.14);  // Calls the double version
    return 0;
}
```
### Auxiliar/helper functions inside classes
Best Practices
- Approaches: Static or Unnamed Namespace
  - Adding the static keyword to the helper function makes it file-local, meaning its scope is restricted to the .cpp file. This prevents name clashes with functions in other files.
  - Another way to restrict an auxiliary function to a single .cpp file is to use an unnamed namespace. This is considered more modern and idiomatic C++ compared to static.
- Keep the Interface Minimal: Only include in the .h file what is part of the class's public or protected API. The .h file focuses only on the public interface of the class, making it easier to read and maintain.
- Document: Even if the function is hidden in the .cpp file, document its purpose in comments to help maintainers understand its role.

Is it really a helper function? When to Avoid This Approach
- Reusability: If the auxiliary function needs to be reused in other .cpp files, you might need to declare it in a .h file or consider moving it to a utility namespace or class.
- Testing: If the function needs to be tested independently, it must be declared and defined in a way that allows external access.

### Cleaning the input buffer
Use `std::cin.ignore()`/`std::cin.ignore(n, delim)`. 
- it skips characters in the input buffer.
- n: Maximum number of characters to ignore.
- delim: Delimiter where it stops ignoring (default is '\n').

Common uses
- discard the remaining input on the current line
```c++
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
```
- If you switch between different input methods (e.g., cin/getline), you must clean the buffer to prevent leftover input from interfering.
- If an invalid input is encountered (e.g., non-numeric input for an int), clear the error state with std::cin.clear() and clean the buffer
```c++
cin.clear();
cin.ignore(numeric_limits<streamsize>::max(), '\n');
```

> ⚠ be careful with the EOF as input (ctr-D)

### Member-function pointers
- function related with an instance of a class
- used to store and invoke member functions of a class dynamically
- dynamically: based on certain conditions, for example, in event-driven systems, callbacks, or when implementing the Strategy Design Pattern.🌼
- unlike regular function pointers, member function pointers require an instance of the class (or a pointer to an instance) to call the function.

```c++
REVISAR - this is wrong
// func is a member-function pointer
obj.func();
obj->func();
this->func();
```
#### using member-function pointers
```c++
// declare: <ReturnType (ClassName::*PointerName)(FunctionArgs);>
int (MyClass::*func)(string arg1); // now you can use func as a pointer.

// typedef + declare
typedef int (MyClass::*MyClassFunc)(string s);
MyClassFunc func;

// assign
func = &MyClass::funcA;

// call from and instance
(obj.*func)("as");

// call via a pointer of an instance
(objpointer->*func)("be");
```
#### use case: Callbacks or Strategy Patterns

Strategy Pattern example
- class Strategy
  - 3 public functions that execute 3 different strategies.
    - same structure
- class Character
  - Each character has a strategy: an private instance of Strategy
  - publicly defines the type "member function pointer" valid to point to any of the strategies functions from the Strategy class.
  - The character has a public function "attack" that receives as argument a member function pointer of the type we have just defined. 
- when we create an instance of a character, they can call the attack function with any strategy, using the strategies functions addresses.

### Placement-new initialization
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



### Canonical Orthodox Form: Best practices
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
#### getters inside
You should access members _directly_ inside the **copy constructor** and **copy assignment operator**, rather than using getters.
- more efficient
- more control - no no extra logic, unnecessary for copying.
- consistency - replicate directly the object's internal state
- encapsulation is respected