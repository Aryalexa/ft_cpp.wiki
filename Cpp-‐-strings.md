## 📗 strings basics

The class `std::string` is provided.

```c++
#include <string>

int main(){
  std::string s = "hi";
}
```

- no need to manually reserve/free memory, all is done automatically.
- they can be compare directly

#### string functions
- `.length()` or `.size()`
- concat: s1 + s2
- substr: `std::string::substr`
- search: `std::string::find`
- ...

#### character functions
- Library: `cctype`. The library for character functions: classification and conversion.

> Note: If you include <ctype.h> instead of <cctype>, the functions are in the global namespace.

```c++
#include <cctype>

c = std::toupper(c); // uppercase for a character
```



### 🔮 output format manipulation
```c++
#include <iomanip>  // For manipulators

std::cout << std::fixed << std::setprecision(2) << 3.14159 << std::endl;  // Outputs 3.14
```
- `std::fixed` forces fixed-point notation: the precision specify the number of digits after the decimal.
- If you want only meaningful digits but preserve decimals, skip std::fixed.

Other useful funcs
- `std::setw` - set width for the next value;


<details><summary> 
<h2> ⛓ parsing strings: <code>std::istringstream</code> </h2>
</summary>

- It’s a stream class that lets you treat a `std::string` like a stream, e.g., like reading from `std::cin`.
- lib `<sstream>`


```cpp
#include <sstream>
#include <string>
#include <iostream>

std::string line = "123 45.6 hello";
std::istringstream ss(line);

int i;
double d;
std::string word;

ss >> i >> d >> word;
```

#### 🐟 Why is !ss checked?
✔️ When ss is false (i.e., !ss)
- It means the stream is in a bad or failed state:
  - Type mismatch (e.g., trying to extract int from "abc")
  - No more data
  - Corrupted input
- The stream does NOT throw exceptions by default — you must check it manually (!ss).

```cpp
if (!ss) {
    std::cerr << "Parsing error\n";
}
```
✅ Tip: If you're parsing a full line, use ss >> and then check ss.fail() to detect input errors.

#### 🐟 Are strings returned empty on failure?
If extraction fails, the variable remains unchanged (might still be default-initialized).

Example:

```cpp
std::string s = "hello";
std::istringstream ss("123");
ss >> s; // OK
ss >> s; // Fails -> s remains "hello"
```
So: check `ss >> var` return value or stream state before trusting the value.

#### 🐟 Reading ints and doubles?
```cpp
int i;
double d;
ss >> i >> d;
```
- Works like scanf: it skips leading spaces, reads until non-digit (or non-number) char.
- Fails if the input isn't a valid number.

#### 🐟 Does it accept any number of spaces?
Yes!
- It skips whitespace by default (like cin >>).
- One or many spaces → all skipped.
- You only get different behavior if you use std::noskipws.

```cpp
std::istringstream ss("  123   456");
int a, b;
ss >> a >> b; // a = 123, b = 456
```

🛑 Summary

Feature|	Behavior
--|--
Spaces|	Skipped automatically
Type mismatch|	fail() becomes true (no exception by default)
Stream empty|	eof() becomes true
!ss|	True if stream failed (bad input, type error)
Empty strings on failure|	No, variables retain their old values
Exception thrown?|	❌ Not unless you enable exceptions manually


---
#### `!ss` vs `ss.fail()` 

Great question! Let's break down the difference between `!ss` and `ss.fail()` when working with C++ streams like `std::stringstream` or `std::ifstream`.


##### ✅ 1. `ss.fail()`: Checks **only the failbit**

This method returns `true` if a stream operation **failed** — typically due to:
- Type mismatch (e.g., trying to read an `int` from `"abc"`)
- Reading past the end of the stream **unsuccessfully**
- Formatting/parsing failure

```cpp
std::istringstream ss("abc");
int x;
ss >> x;

if (ss.fail()) {
    std::cout << "Failed to read an int\n";
}
```

##### ✅ 2. `!ss`: Checks **if the stream is in a *good* state**

This is shorthand for `!ss.good()`. It returns `true` if **any error state is set**:
- `failbit` (non-critical input failure)
- `eofbit` (end of file reached)
- `badbit` (critical error like corruption)

```cpp
std::istringstream ss("abc");
int x;
ss >> x;

if (!ss) {  // Equivalent to if (!ss.good())
    std::cout << "Stream not good\n"; // could be failbit or badbit
}
```


##### 📌 Summary Table

| Check         | What it means                             | When `true`                  |
|---------------|-------------------------------------------|------------------------------|
| `ss.fail()`   | Only if input operation failed            | Failed to parse or read      |
| `!ss`         | Stream is *not* in a good state           | Any error bit is set         |
| `ss.good()`   | Stream is in a good state                 | No errors at all             |
| `ss.eof()`    | Reached end of file/input stream          | All input consumed correctly |


##### 🧠 Recommendation

- Use `ss.fail()` when you care specifically about **input failures** (e.g., parsing).
- Use `!ss` or `ss.good()` for **broader health checks**, e.g., before continuing operations.


</details>

<details><summary> 
<h2> ⛓ composing strings: <code>std::ostringstream</code> </h2>
</summary>


</details>