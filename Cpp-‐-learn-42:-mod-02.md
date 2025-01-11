## mod 02
Ad-hoc polymorphism, operator overloading and Orthodox Canonical class form.

Orthodox Canonical Form
- Default constructor
- Copy constructor
- Copy assignment operator
- Destructor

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

</details>

### mod02 - ex01 - fixed-point numbers (2)
### mod02 - ex02 - fixed-point numbers (3)
### mod02 - ex03 - BSP (binary space partitioning)

