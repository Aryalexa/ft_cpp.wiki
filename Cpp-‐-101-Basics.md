- data types

<details><summary> 
<h3>📗 Input/Output (i/o)</h3>
</summary>

> `std::cout` vs `printf`

#### cin and cout
C++ uses the iostream library for input/output (instead of `printf` and `scanf`).
```c++
#include <iostream>

int x;
std::cout << "Enter a number: ";
std::cin >> x;
std::cout << "You entered: " << x << std::endl;
```
- they are type-safe and more readable, no need for format specifiers

#### read
- what if the program expects an int but some letters are given? we have to protect us.

```c++
cout << "Enter a positive number: ";
while (!(cin >> number) || number <= 0) { // check input and positive
    cin.clear(); // reset error state of std::in
    cin.ignore(1000, '\n'); //discard invalid chars in the input buffer..
    // ..up to a newline, preventing an infinite loop
    cout << "Invalid input. Please enter a positive number: ";
}
```


#### write
##### output format manipulation
```c++
#include <iomanip>  // For manipulators

std::cout << std::fixed << std::setprecision(2) << 3.14159 << std::endl;  // Outputs 3.14
```

#### Cleaning the input buffer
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

</details>

<details><summary> 
<h3>📗 loops</h3>
</summary>

#### `for` loop, `while` loop, `do-while` loop
```c++
    for (int i = 0; i < 5; ++i) {
        ...
    }

    int i = 0;
    while (i < 5) {
        ...
        ++i;
    }

    int j = 0;
    do { // the loop executes at least once.
        ...
        ++j;
    } while (j < 5);

```
#### traverse containers
##### index-based loops
to traverse containers (that support indexes)
```c++
std::vector<int> vec = {1, 2, 3, 4, 5};
// Index-based traversal
for (size_t i = 0; i < vec.size(); ++i) {
    std::cout << vec[i] << " ";  // Outputs: 1 2 3 4 5
}
```

##### iterators
used to traverse containers
```c++
std::vector<int> vec = {1, 2, 3, 4, 5};
// Iterator-based traversal
for (std::vector<int>::iterator it = vec.begin(); it != vec.end(); ++it) {
    std::cout << *it << " ";  // Outputs: 1 2 3 4 5
}
```
  - vec.begin() and ve.end() returns an iterator
  - `*it` dereferences the iterator to access the value.
- reverse iteration ``for (std::vector<int>::reverse_iterator rit = vec.rbegin(); rit != vec.rend(); ++rit) {...}``
- iterators when we don't want to modify the elements ``std::vector<int>::const_iterator it = vec.begin(); ...``

##### Range-based `for` loops (C++11+)
```c++
for (int val : vec) {  // Modern C++11+
    std::cout << val << " ";
}
```
</details>

<details><summary> 
<h3>📗 strings</h3>
</summary>

```c++
#include <string>

int main(){
  std::string s = "hi";
}
```
#### character functions
- Library: `cctype`. The library for character functions: classification and conversion.

> Note: If you include <ctype.h> instead of <cctype>, the functions are in the global namespace.

```c++
#include <cctype>

c = std::toupper(c); // uppercase for a character
```

#### string functions
- for traverse the string we can use the string methods .length() or .size()



</details>

<details><summary> 
<h3>📗 writing programs</h3>
</summary>

#### the `main` function
The `main` function is the entry point for c++ programs. You can pass arguments to these programs

```bash
./program arg1 arg2
```

#### program arguments
accessing program args
- `argc` - argument count (including the program name)
- `argv` - argument vector in a c-style string

```c++
int main(int argc, char* argv[]) {
 ...
}
```

### variables and functions
- const
- static

### typedef

### switch statement

### pointers and references

### memory allocation

### files

### enums

