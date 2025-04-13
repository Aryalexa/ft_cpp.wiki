# 📗 Basics
- data types

<details><summary> 
🔹 Input/Output (i/o)
</summary>

#### Input/Output: `std::cout` vs `printf` (i/o) 

C++ uses the iostream library for input/output (instead of printf and scanf).
```c++
int x;
std::cout << "Enter a number: ";
std::cin >> x;
std::cout << "You entered: " << x << std::endl;
```
- they are type-safe and more readable, no need for format specifiers

##### output format manipulation
```c++
#include <iomanip>  // For manipulators

std::cout << std::fixed << std::setprecision(2) << 3.14159 << std::endl;  // Outputs 3.14
```


</details>

<details><summary> 
<h4>🔹 loops</h4>
</summary>

#### Loops
- `for` loop, `while` loop, `do-while` loop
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
- index-based loops to traverse containers (that support indexes)
```c++
std::vector<int> vec = {1, 2, 3, 4, 5};
// Index-based traversal
for (size_t i = 0; i < vec.size(); ++i) {
    std::cout << vec[i] << " ";  // Outputs: 1 2 3 4 5
}
```
- iterators - used to traverse containers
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

- Range-based `for` loops (C++11+)
```c++
for (int val : vec) {  // Modern C++11+
    std::cout << val << " ";
}
```

</details>

<details><summary> 
🔹 strings
</summary>

#### Strings

```c++
#include <string>

int main(){
  std::string s = "hi";
}
```
- character functions
```c++
// cctype. library for character functions: classification and conversion 
// Note: If you include <ctype.h> instead of <cctype>, the functions are in the global namespace.
#include <cctype>

c = std::toupper(c); // uppercase for a character
```
- for traverse the string we can use the string methods .length() or .size()



</details>

<details><summary> 
🔹 writing programs, the <code>main</code> function
</summary>

The `main` function is the entry point for c++ programs. You can pass arguments to these programs

```bash
./program arg1 arg2
```

- accessing program args
  - argc - argument count (including the program name)
  - argv - argument vector in a c-style string

```c++
int main(int argc, char* argv[]) {
 ...
}
```
