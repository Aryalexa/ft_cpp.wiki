## mod 02
Ad-hoc polymorphism, operator overloading and Orthodox Canonical class form.

Orthodox Canonical Form
- Default constructor
- Copy constructor
- Copy assignment operator
- Destructor

Or "Rule of 5", being the fifth:
- Move Assignment Operator (C++11 and later)

### mod02 - ex00 - OrthCanForm

#### Floating Point Numbers

<details><summary>FP theory</summary>

Strange behaviour
- floating point numbers that look the same do not necessarily satisfy C's "==" test
- Occasionally, mathematically sound formulae, when implemented using floating point, produce seemingly random or disappointingly inaccurate results.
- we have inf, -inf, and NaN

vs. Integers
- integers strong point: accuracy (close to the true value). They lack precision, no fractional parts.
- floating point strong point: precision (more granulation). Poor accuracy, not every rational number can be represented exactly in binary (think periodic numbers, or even more.. irrational numbers) -> We know that floats are still useful, though; we just have to prevent those little roundoff errors.

Representation
- Lots of variations. The most common: the IEEE-754 standard.
- in general: number = (sign ? -1:1) * 2^(exponent) * 1.(mantissa bits)
- there are lots of peculiarities...

Use
- **Equality** - "What do you mean by equality?" For most people, equality means "close enough". Beware of whether it is appropriate for your application or not.
```c++
#define EPSILON 1.0e-7 // we define some small distance
#define flt_equals(a, b) (fabs((a)-(b)) < EPSILON)
```
- **overflow**
  - one of the truly nice things about floats is that when they overflow, you are conveniently left with +/-inf.
  - Sometimes the final result of a computation is smaller than some of the intermediate values involved; even though your final result is representable, you might overflow during an intermediate step.
- **loss of significance**
  - these refer to situations where you end up inadvertently losing precision (discarding information) and potentially ending up with laughably bad results.
  - be careful when you want to subtract two numbers that are very close to each other,
  - also when summing a series of numbers. If some terms of your series are around an epsilonth (FP epsilon) of other terms their contribution is effectively lost if the bigger terms are added first.
- Little advice
  - the way we often think about loss of precision problems is that a float gradually gets "corrupted" as you do more and more operations on it. 
  - All I can say here is that you should avoid this and refresh the value if it's possible (`x+=inc` vs `x=n*inc`)   
- You can use integers... if its rational, use a numerator and denominator until you need the the float result.

Printing
- %f for floats and %e for scientific notation
- but they usually do not behave like we want them to. [Here](https://www.cprogramming.com/tutorial/floating_point/understanding_floating_point_printing.html) is a nice `print_real` function.

</details>


#### Orthodox Canonical Form

<details><summary>OCF theory</summary>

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
  - Defines how an object is copied from another object during initialization (e.g., `A a = b`).
  - Ensures that the two objects are independent.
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
```c++
// prototype
MyClass& operator=(const MyClass& other);
// call
MyClass d;
d = b; // assignation
```

5.1. Move Constructor (C++11 and later)
  - Transfers ownership of resources from one object to another during initialization (e.g., `A a = std::move(b)`).

5.2. Move Assignment Operator (C++11 and later)
  - Transfers ownership of resources from one object to another during assignment (e.g., `a = std::move(b)`).


</details>

### mod02 - ex01 - fixed-point numbers (2)
### mod02 - ex02 - fixed-point numbers (3)
### mod02 - ex03 - BSP (binary space partitioning)

