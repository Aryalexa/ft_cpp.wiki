# Floating Point Numbers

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

# Fixed Point Number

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

Además,
- shifting bits `<<`/`>>`
- epsilon: the smallest ep such as 1 + ep > 1
  - The last bit of the W bits as 1. EPS = 1 * 2^-W
  - 2^-W = 1/2^W

</details>

# Float and double

- double uses 64 bits (~15-17 decimal digits of precision)
- float uses 32 bits (~6-7 decimal digits of precision)

## Float
A float in C++ is a 32-bit IEEE 754 value:
- 1 bit for sign (0 for positive, 1 for negative)
- 8 bits for exponent (Encodes range, with a bias of 127)
- 23 bits for significant digits (mantissa)
- The mantissa actually holds 24 bits of precision, because there’s an implicit leading 1 in normalized numbers. This is called the hidden bit or implicit bit.

1. 🔍 Precision
You get ~7 decimal digits of precision with a float.
- So 1234567.0f → ok
- But 12345678.0f → may lose the last digit or be rounded.

Because only 23 (actually 24 with implicit bit) binary digits are stored, that’s not enough to represent:
- All large integers accurately beyond 16,777,216.
- All tiny fractional numbers exactly.

2. 📏 Range
You can represent numbers roughly in the range:
- Minimum: ~1.2 × 10⁻³⁸
- Maximum: ~3.4 × 10³⁸
- But again, only with 7 digits of accuracy.

## Double
A double has twice the size of a float, which gives it significantly more precision and range.
C++ double — IEEE 754 64-bit Floating Point
- 1 bit for sign (0 for positive, 1 for negative)
- 11 bits for exponent (Encodes range, with a bias of 1023)
- 52 bits for significant digits (mantissa)
- with the implicit leading 1, of course, so the effective precision is 53 bits.

1. 🔍 Precision
- About 15 to 16 decimal digits

2. 📏 Range
- Minimum: ~2.2 × 10⁻³⁰⁸
- Maximum: ~1.8 × 10³⁰⁸
- enormous


## Comparison table

Feature | `float` (32-bit) | `double` (64-bit) | `long double` (compiler-dependent)
-- | -- | -- | --
**Precision** | ~7 digits | ~15–16 digits | ~18–21 digits (typically)
**Range** | ±3.4 × 10³⁸ | ±1.8 × 10³⁰⁸ | Wider than double (depends)
**Size** | 4 bytes | 8 bytes | 8–16 bytes (varies by platform)
**Performance** | Faster, less accurate | Balanced | Slower, more accurate (not always needed)


## Casting from `double` to `float`

### 1. Precision Loss Is Inevitable
When you cast a `double` to a `float`:
- You go from ~15–16 decimal digits to just ~7.
- **Large numbers** (near `1e38`) or **many decimals** will lose precision.

> Example:
```cpp
double d = 123456789.123456789;
float f = static_cast<float>(d);
std::cout << f;  // Outputs: 123456792.0 or similar (imprecise)
```

### 2. Float Can’t Represent All Integers > 16M
If your `double` has a value like `999999999999999.0` (15 digits), converting to `float` means:
- It may **round up/down** to the **nearest representable float**.
- Integers ≥ 16,777,217 (`2^24 + 1`) are no longer precisely stored in `float`.

### 3. Decimal Overflow Happens
Numbers like `2147483647.0f` (largest 32-bit signed int) might **get rounded** to `2147483648.0f` due to the float's limited mantissa.



> Best Practices
> - ✅ Stay in `double` unless you **need float for performance/memory** (e.g., large arrays in graphics).
> - ✅ When casting, always consider rounding errors.
> - ✅ Use `<limits>` (`std::numeric_limits<float>::max()`) to check representable ranges.


# Limits
```c++
#include <limits>
// std::numeric_limits<int>::min()
// std::numeric_limits<int>::max()
// std::numeric_limits<float>::lowest()
// std::numeric_limits<float>::max()

```
Type | Max Value | Min (Most Negative) | Notes
-- | -- | -- | --
int | 2147483647 (INT_MAX) | -2147483648 (INT_MIN) | 32-bit on most systems
long | 2147483647 or 9223372036854775807 | Depends on platform (32/64-bit) | Use std::numeric_limits<long>::max()
float | 3.4028235e+38F | -3.4028235e+38F | ~6-7 digits precision
double | 1.7976931348623157e+308 | -1.7976931348623157e+308 | ~15-17 digits precision

# Float and double

- double uses 64 bits (~15-17 decimal digits of precision)
- float uses 32 bits (~6-7 decimal digits of precision)

## Float
A float in C++ is a 32-bit IEEE 754 value:
- 1 bit for sign (0 for positive, 1 for negative)
- 8 bits for exponent (Encodes range, with a bias of 127)
- 23 bits for significant digits (mantissa)
- The mantissa actually holds 24 bits of precision, because there’s an implicit leading 1 in normalized numbers. This is called the hidden bit or implicit bit.

1. 🔍 Precision
You get ~7 decimal digits of precision with a float.
- So 1234567.0f → ok
- But 12345678.0f → may lose the last digit or be rounded.

Because only 23 (actually 24 with implicit bit) binary digits are stored, that’s not enough to represent:
- All large integers accurately beyond 16,777,216.
- All tiny fractional numbers exactly.

2. 📏 Range
You can represent numbers roughly in the range:
- Minimum: ~1.2 × 10⁻³⁸
- Maximum: ~3.4 × 10³⁸
- But again, only with 7 digits of accuracy.

## Double
A double has twice the size of a float, which gives it significantly more precision and range.
C++ double — IEEE 754 64-bit Floating Point
- 1 bit for sign (0 for positive, 1 for negative)
- 11 bits for exponent (Encodes range, with a bias of 1023)
- 52 bits for significant digits (mantissa)
- with the implicit leading 1, of course, so the effective precision is 53 bits.

1. 🔍 Precision
- About 15 to 16 decimal digits

2. 📏 Range
- Minimum: ~2.2 × 10⁻³⁰⁸
- Maximum: ~1.8 × 10³⁰⁸
- enormous


## Comparison table

Feature | `float` (32-bit) | `double` (64-bit) | `long double` (compiler-dependent)
-- | -- | -- | --
**Precision** | ~7 digits | ~15–16 digits | ~18–21 digits (typically)
**Range** | ±3.4 × 10³⁸ | ±1.8 × 10³⁰⁸ | Wider than double (depends)
**Size** | 4 bytes | 8 bytes | 8–16 bytes (varies by platform)
**Performance** | Faster, less accurate | Balanced | Slower, more accurate (not always needed)


## Casting from `double` to `float`

### 1. Precision Loss Is Inevitable
When you cast a `double` to a `float`:
- You go from ~15–16 decimal digits to just ~7.
- **Large numbers** (near `1e38`) or **many decimals** will lose precision.

> Example:
```cpp
double d = 123456789.123456789;
float f = static_cast<float>(d);
std::cout << f;  // Outputs: 123456792.0 or similar (imprecise)
```

### 2. Float Can’t Represent All Integers > 16M
If your `double` has a value like `999999999999999.0` (15 digits), converting to `float` means:
- It may **round up/down** to the **nearest representable float**.
- Integers ≥ 16,777,217 (`2^24 + 1`) are no longer precisely stored in `float`.

### 3. Decimal Overflow Happens
Numbers like `2147483647.0f` (largest 32-bit signed int) might **get rounded** to `2147483648.0f` due to the float's limited mantissa.



> Best Practices
> - ✅ Stay in `double` unless you **need float for performance/memory** (e.g., large arrays in graphics).
> - ✅ When casting, always consider rounding errors.
> - ✅ Use `<limits>` (`std::numeric_limits<float>::max()`) to check representable ranges.



## Conversion functions
from string to float/double

functions | purpose
-- | --
`atof` | converts a byte string to a floating point value
`stof`(C++11), `stod`(C++11), `stold`(C++11) | converts a string to a **floating point** value
`strtof`(C++11), `strtod`, `strtold`(C++11) | converts a byte string to a floating-point value
-- | --
`atoi`, `atol`, `atoll`(C++11) | converts a byte string to an **integer** value
`stoi`(C++11), `stol`(C++11), `stoll`(C++11) | converts a string to a signed integer
`strtol`, `strtoll`(C++11) | converts a byte string to an integer value
-- | --
`from_chars`(C++17) | converts a character sequence to an integer or floating-point value

```c++
double atof( const char* str ); // 🌺

float       stof ( const std::string& str, std::size_t* pos = nullptr ); // (since C++11)
double      stod ( const std::string& str, std::size_t* pos = nullptr ); // (since C++11)
long double stold( const std::string& str, std::size_t* pos = nullptr ); // (since C++11)

float       strtof ( const char* str, char** str_end ); // (since C++11)
double      strtod ( const char* str, char** str_end ); // 🌺
long double strtold( const char* str, char** str_end ); // (since C++11)

int       atoi( const char* str ); // 🌺
long      atol( const char* str ); // 🌺
long long atoll( const char* str ); // (since C++11)
```



## Limits
```c++
#include <limits>
// std::numeric_limits<int>::min()
// std::numeric_limits<int>::max()
// std::numeric_limits<float>::lowest()
// std::numeric_limits<float>::max()

```
Type | Max Value | Min (Most Negative) | Notes
-- | -- | -- | --
int | 2147483647 (INT_MAX) | -2147483648 (INT_MIN) | 32-bit on most systems
long | 2147483647 or 9223372036854775807 | Depends on platform (32/64-bit) | Use std::numeric_limits<long>::max()
float | 3.4028235e+38F | -3.4028235e+38F | ~6-7 digits precision
double | 1.7976931348623157e+308 | -1.7976931348623157e+308 | ~15-17 digits precision

