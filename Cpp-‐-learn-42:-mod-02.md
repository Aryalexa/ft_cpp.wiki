## mod 02
Ad-hoc polymorphism, operator overloading and Orthodox Canonical class form.

Orthodox Canonical Form
- Default constructor
- Copy constructor
- Copy assignment operator
- Destructor

Or "Rule of 5", being the fifth:
- Move Assignment Operator (C++11 and later)

---
- parametrized classes and templates

---

### mod02 - ex00 - OrthCanForm

#### Floating Point Numbers

<details><summary>...</summary>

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

#### Fixed Point Number

<details><summary>...</summary>

[Introduction to Fixed Point Number Representation (Berkeley)](https://web.archive.org/web/20231224143018/https://inst.eecs.berkeley.edu/~cs61c/sp06/handout/fixedpt.html)

The fixed point representation of real numbers. 
- The use of fixed point data type is used widely in digital signal processing (DSP) and game applications, where performance is sometimes more important than precision.
- Fixed point arithmetic is much faster than floating point arithmetic.
- a close relative to integer representation
- benefit: they are as straight-forward and efficient as integers arithmetic in computers. We can reuse all the hardware built to for integer arithmetic to perform real numbers arithmetic using fixed point representation.
- disadvantage: loss of range and precision when compare with floating point number representations.

The Binary Point
- A binary point is like the decimal point in a decimal system.
- It acts as a divider between the integer and the fractional part of a number.
- All digits (or bits) to the left of the binary point carries a weight of 2^0, 2^1, 2^2, and so on. 
- And digits (or bits) on the right of binary point carries a weight of 2^-1, 2^-2, 2^-3, and so on.

Shifting
- Shifting right the number one position == dividing by 2.
- `num >> 1` means `num / 2`
- Shifting a number to the left by 1 bit multiplies the number by 2.
- `num << 3` means `num * 2^3`
- Fixed point examples: 53 (110101) and 26.5 (11010.1).


Representation
- We will define a parametrized class
- The fixed point type will need two parameters `fixed<w,b>`
  - width - number of bits of the representation
  - binary point position (0 being the least significant bit; if b==0 then no fractional part)
- Using 2's complement for negative numbers.
  - 1011 -> -5 and  101.1 -> -2.5
  - 0101 -> 5 and 010.1 -> 2.5
- Then the class fixed<8,1> contains fractions where the fractional part is only precise to a quantum of 0.5.



</details>

#### Orthodox Canonical Form

<details><summary>...</summary>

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


</details>



### mod02 - ex01 - fixed-point numbers (2)

<details><summary>...</summary>

- shifting bits `<<`/`>>`
- overload of operators `<retType> [&]operator<Symbol>() [const]`
  - it can return a variable or a reference (&).
  - if the args should not change -> const (the arg)
  - if you don't need a copy of the args -> reference
  - if the operation should not change the obj calling -> const (the fn)
- insertion operator `<<`: it inserts a representation into the output stream object passed as a parameter.
```c++
// overload 
std::ostream &operator<<(std::ostream &out, const MyClass &obj) const;
//  - it should return a reference: the modified ostream object. 
//  - the second parameter changes to what we want to use with <<.
```

</details>


### mod02 - ex02 - fixed-point numbers (3)

<details><summary>...</summary>

- more overload of operators, this time within the class
- comparison operators return a bool and should not change the calling object.
  - all operators should be implemented to be able to offer all comparisons.
  - we can define just a core set (`==`,`<`) and derive the rest `a!=b : !(a==b)` , ...
  - after defining <,>,>=,<= gives you can sort.
- arithmetic operators return the class type, and do not change the calling obj.
- increment and decrement operators -> change the calling obj.
  - pre and post increment have almost the same signature. 
    - pre has no params. Return Type: void or MyClass& (most commonly MyClass& to allow chaining of operations).
    - post returns an obj of the class, it has a dummy int as param to distinguish both.
  - pre: Increments the value before use. -> modifies the obj
  - post: Increments the value after returning the previous state. -> creates a temp copy, modifies the obj, returns the copy.
- epsilon: the smallest ep such as 1 + ep > 1
  - The last bit of the W bits as 1. EPS = 1 * 2^-W
  - 2^-W = 1/2^W
- min and max.
  - When overloading them, we need two versions for each. This way the object could be modifiable or not, min just choose the smaller.
  - They need to be static: it is a class function (no instance-related)
```c++
// non-const reference (args and return)
static Fixed &min(Fixed &o1, Fixed &o2);

// const reference (args and return)
static const Fixed &min(const Fixed &o1, const Fixed &o2);
// -  the fn works in read-only contexts
```
</details>

### mod02 - ex03 - BSP (binary space partitioning)

<details><summary>...</summary>

> How are you given each side of the triangle? If you are given the vertices of the triangle you can write the line between two points in the form ax+ by+ c= 0. 
> If a point is on one side of that line, ax+ by+ c will be larger than 0, if on the other, less than 0. For each line, check to see if the given point is on the same side as the third vertex. (check to see if ax+ by+ c has the same sign for both.) 
> If the given point is on the same side of the line given by each pair of vertices as the third vertex, the the point is inside the triangle.

Reference: https://www.physicsforums.com/threads/calculating-if-a-point-is-inside-outside-a-triangle-in-2d.158248/

I changed the equation of the line from ax+by+c=0 to mx+n-y=0 and it works.

More direct: https://stackoverflow.com/questions/2049582/how-to-determine-if-a-point-is-in-a-2d-triangle + https://math.stackexchange.com/questions/51326/determining-if-an-arbitrary-point-lies-inside-a-triangle-defined-by-three-points

</details>