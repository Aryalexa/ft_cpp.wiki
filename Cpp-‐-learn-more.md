### intro

<details><summary>🔹 the <code>friend</code> keyword</summary>

- In OOP, encapsulation ensures everything is its it place and protected.
- The `friend` keyword is a bypass that gives one class or function access to the **private** and **protected** members of another class.
- Using `friend` excessively can break encapsulation and make code harder to maintain. Use it only when absolutely necessary.
- Use Carefully for Testing: Friends are sometimes used in testing to grant access to private members for verification. This is fine in test code, but avoid doing it in production.
</details>

<details><summary>🔹 <code>new</code> keyword</summary>
...
- you must avoid memory leaks
</details>

<details><summary>🔹 Orthodox Canonical Form</summary>
...
</details>

<details>
<summary>🔹 function templates</summary>
- they go in the header files
</details>


- TTD - test-driven development

## `struct` in C++
A `struct` in C++ is almost identical to a class. 
The main difference is default access level for its members :
- class -> private
- struct -> public

All members:
- Data members (variables)
- Member functions
- Nested types (inner structs, classes, typedefs, etc.)

```cpp
struct MyStruct {
    // public by default
    int x;            
    void print() { std::cout << x; }
};

class MyClass {
    // private by default
    int x;            
    void print() { std::cout << x; }
};
```

## variables
- private static const for MAX_N
- `uintptr_t` in C++

`uintptr_t` is an unsigned integer type 
- guaranteed to be large enough to hold a pointer. 
- It is defined in `<cstdint>`
- Stores memory addresses as integers
- used for pointer arithmetic or bitwise operations on pointers safely
- ensures ptr/int safe conversion, without truncation issues.

```cpp
int x = 42;
int* ptr = &x;  // Pointer to an integer

// Convert pointer to integer
uintptr_t int_address = reinterpret_cast<uintptr_t>(ptr);

// Convert back to pointer
int* ptr_again = reinterpret_cast<int*>(int_address);
```

....



## other

- typedef inside the class - 
```c++
class Account {
public:
	typedef Account    t; // declares an alias t for the class Account (type).
    ...
};
```
- logging: debug, info, warning, error
- pointers to member functions -> [here](https://github.com/Aryalexa/ft_cpp/wiki/Cpp-%E2%80%90-learn-more#member-function-pointers)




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

#### BSP (binary space partitioning)

<details><summary>...</summary>

> How are you given each side of the triangle? If you are given the vertices of the triangle you can write the line between two points in the form ax+ by+ c= 0. 
> If a point is on one side of that line, ax+ by+ c will be larger than 0, if on the other, less than 0. For each line, check to see if the given point is on the same side as the third vertex. (check to see if ax+ by+ c has the same sign for both.) 
> If the given point is on the same side of the line given by each pair of vertices as the third vertex, the the point is inside the triangle.

Reference: https://www.physicsforums.com/threads/calculating-if-a-point-is-inside-outside-a-triangle-in-2d.158248/

I changed the equation of the line from ax+by+c=0 to mx+n-y=0 and it works.

More direct: https://stackoverflow.com/questions/2049582/how-to-determine-if-a-point-is-in-a-2d-triangle + https://math.stackexchange.com/questions/51326/determining-if-an-arbitrary-point-lies-inside-a-triangle-defined-by-three-points

</details>


### 📗 Advances topics
- templates - generic code for multiple data types
```c++
template <typename T>
T add (T a, T b) {
  return a + b;
}
```
- exceptions: try-catch for error handling
- modern features (c++11+): move semantics, lambdas