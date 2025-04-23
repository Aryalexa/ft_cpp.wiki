- data types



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

The class `std::string` is provided.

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
- for traverse the string we can use the string methods `.length()` or `.size()`
- concat: s1 + s2
- substr: `std::string::substr`
- search: `std::string::find`
- ...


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
</details>

### variables and functions
- const
- static

### typedef

### switch statement
- switch
  - work over integral values (ints, enum, char, ..): one variable or expressions.
  - more readable and easier to maintain than a long series of if-else statements
  - potential for optimization: Many compilers can optimize switch statements using jump tables or binary search, especially when the switch is based on integer values or enumerations.
  - Switch allows for fallthrough, meaning you can allow multiple cases to share the same block of code.
```c++
switch(lvl):
  case CAT:
  case DOG:
    cout << "basic!" << endl;
    break;
  case ZEBRA:
    cout << "you crazy" << endl;
    break;
  default:
    cout << "unknown level" << endl;
    break;
```

### enums
- enum
  - Basic Enum: A simple set of named integer constants. You can assign custom values if needed.
```c++
enum DayOfWeek {
    Sunday = 1,
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```
