### intro
- Leaks: use any of the different tools available on the computer such as leaks, valgrind, or e_fence.

<details><summary>🔹 compilation</summary>

Compile your code with `c++` and the flags `-Wall -Wextra -Werror`
- `c++` is often just a **symlink** to the default C++ compiler on your system. On most Linux systems, it points to g++. Clang for Mac.

Compiling with the flag `-std=c++98`
- You can control the version of the C++ standard your compiler uses by specifying the appropriate standard flag in the compiling command.
- When you specify a C++ standard (e.g., -std=c++98), the compiler will enable or disable features depending on the selected version, and strictly enforce rules of the specified version.
- Testing for Compatibility: If you need to work on both modern and legacy projects, explicitly compile your code with the required version flag to ensure compatibility
```
g++ -std=c++98 -o legacy_program legacy_program.cpp   # Legacy
g++ -std=c++17 -o modern_program modern_program.cpp   # Modern

```

</details>

<details><summary>🔹 style</summary>

naming files, classes, functions, member functions and attributes
- class names in UpperCamelCase format
- Files containing class code will be named according to the class name. (ClassName.hpp/ClassName.h, ClassName.cpp, or ClassName.tpp)
- Unless specified otherwise, every output messages must be ended by a new-line
character and displayed to the standard output.
</details>

<details><summary>🔹 standard library and external libraries</summary>

Standard Library
- Utilities (iostream, string, ..)
- Containers (vector, deque, map, ..)and Algorithms (`<algorithm>`).
- Already included with the language.

External libraries
- types
  - header-only libs. Ex: Boost, Eigen
    - simply include the header file `#include <Eigen/Dense>`
  - static libs. They are `.a`/`.lib` files that need to be linked at runtime.
    - link the lib using the compiler (-l flag)
    - provide the include (-I flag) and library (-L flag) paths.
    ```sh
    g++ -I/usr/include -L/usr/lib -lboost_system -o my_program my_program.cpp
    ```
  - dynamic/shared libs. They are `.so`/`.dyLib`/`.dll` files linked at runtime.
- Boost - a popular general-purpose external lib
  - many areas: containers, threading, regex, file systems, networking, etc.
  - high-quality, peer-reviewed.
  - Install via system package managers or source code.
- GLib, Eigen, Armadillo, CGAL, SDL2, SFML, OpenGL/GLFW/GLUT, Qt, wxWidgets, Boost.Asio, POCO C++, TensorFlow C++ API, Dlib, SQLite3, MySQL Connector/C++, Google Test, fmt, spdlog, Cereal/Boost.Serialization
- Install the Library via System Package Managers: Most libraries are available via package managers like apt (Ubuntu), brew (macOS), or pacman (Arch).
```sh
# Example: Installing Boost on Ubuntu
sudo apt install libboost-all-dev
```
- Install from Source
```sh
git clone https://github.com/some-library.git
cd some-library
mkdir build && cd build
cmake .. && make && sudo make install
```
- If you're stuck with C++98, make sure to check the library documentation to confirm compatibility.

</details>

<details><summary>🔹 namespaces and <code>using namespace ns_name</code></summary>
...
</details>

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

<details>
<summary>🔹 headers</summary>
...
You should use each of each of your headers independently from others. avoid the problem of double inclusion by adding include guards. 
</details>

<details><summary>🔹 ...</summary>
...
</details>

### mod00 - ex00

<details><summary>🔹 main + use of strings</summary>

```c++
#include <string>

int main(){
  std::string s = "hi";
}
```
</details>

<details><summary>🔹 upper case</summary>

```c++
#include <cctype> // for character functions: classification and conversion - If you include <ctype.h> instead of <cctype>, the functions are in the global namespace.
c = std::toupper(c); // uppercase for a character
```
for traverse the string we can use the string methods `.length()` or `.size()`
</details>

<details><summary>🔹 print</summary>

```c++
#include <iostream>
...
std::cout << "my string: " << str << std::endl;
```
</details>

<details><summary>🔹 program args</summary>

```c++
int main(int argc, char* argv[]) {
 ...
}
```
- argc - argument count (including the program name)
- argv - argument vector in a c-style string
</details>


### mod00 - ex01
- classes files: MyClass.h and MyClass.cpp
- private static const for MAX_N
- iomanip for display format
- std::cin reads until first whitespace, std::getline (from string) reads until nl.
- reading a number with std::cin
```c++
cout << "Enter a positive number: ";
while (!(cin >> number) || number <= 0) { // check input and positive
    cin.clear(); // reset error state of std::in
    cin.ignore(1000, '\n'); //discard invalid chars in the input buffer..
    // ..up to a newline, preventing an infinite loop
    cout << "Invalid input. Please enter a positive number: ";
}
```

### mod00 - ex02

- TTD - test-driven development
- typedef inside the class - 
```c++
class Account {
public:
	typedef Account    t; // declares an alias t for the class Account (type).
    ...
};
```
- `const` at the end of the function declaration
  - the function cannot modify the state of the object it belongs to.
  - It **promises** that this member function will not change any member variables of the class (except those explicitly marked as `mutable`).
  - The `const` applies to the object on which the function is called, ensuring it is read-only when this function executes.
  - Typical examples include:
    - Getter functions that simply return the values of member variables.
    - Utility functions that perform calculations based on member variables without altering them.

- private static members of a class
  - can be accessed inside the class only (no children can access)
  - they belong to the class, not to a specific instance.
  - use: `MyClass::myStaticVar`, `MyClass::myStaticFunc(..)`
  - variables: 
    - they are declare in the interface. they are defined and initialized in the cpp file.
    - data shared among all instances
  - functions:
    - used by other class members
    - cannot access instance-specific data, only other static data
- `amounts_size` in the code is initialized using **direct initialization** (with parentheses), which is a valid C++ style.
- `std::vector` has a constructor that takes a pair of iterators (or pointers) to initialize the vector with elements from a range.

### mod01
Memory allocation, pointers to members, references, switch statement

### mod01 - ex00
- new + delete for pointers
- `new` allocates dynamic memory (heap mem)

```c++
int *pi = new int;
MyClass *po = new MyClass; // allocates mem and calls default constr (no params)
MyClass *po2 = new MyClass("hi"); // allocates mem and calls corresponding constr

po->doSth();

//dont forget to free mem with delete
delete pi;
delete po;
delete po2;
```
- local variables are automatically managed (stack mem)
```c++
// local variables
MyClass ob1; // calls default constr
MyClass ob2("bye"); // call corresponding constr

ob1.doSth();
```

### mod01 - ex01
- new + delete for arrays

<details><summary>🔹 raw arrays</summary>

```c++
int *ints = new int[N];
MyClass *objs = new MyClass[N]; // allocates mem and calls default constr (no params)
objs[0]->doSth();

// Obj *array = new Obj("hi")[N]; // FAILS - you cannot call a constr w params here
// SOLUTION: alloc + placement-new init
Obj* array = new Obj[N]; // Calls the default constructor for each Obj
// Use placement-new to initialize each object with the param
for (int i = 0; i < N; ++i) {
    new (&array[i]) Obj(name); // Placement-new initializes each object
}

//dont forget to free mem with delete
delete [] ints;
delete [] objs;
delete [] array;
```
</details>



### mod01 - ex02 - pointers and references
- pointer - A pointer stores the memory address of a std::string.
```c++
Obj* ptr = &sth;           // Pointer
// ptr contains the memory address
// *ptr access the value stored in the address -> it dereferences the pointer to access or modify the value
```
- reference - A reference is an alias, meaning it refers directly to the original object.
```c++
Obj& ref = orig;            // Reference
// ref works as orig
// any modification to ref changes orig

```
- `char *&var` a reference of a pointer
- `char &*var` a pointer of a reference

### mod01 - ex03 - using references

- return a constant type: `const int func();`
- constant function: `char func() const;`
  - the object that calls this function can be a const
  - it's guaranteed that the function cannot modify the object calling.
- return a const reference: `const int &func() const;`
  - common best practice when when exposing internal data to preserve encapsulation.
  - a copy is not made -> efficient (reference)
  - the user cannot modify the private variable -> safe (first const)
  - the programmer ensures this function does not modify the calling object -> safe (second const)
- a reference as a function argument `void func(int &arg);`
  - the function receives a reference to the original variable: we could modify it, we have access to its original address.

- a reference as a private member `private: int &member;` - it cannot be null/garbage so it should be initialized in the constructor. A pointer can be null or not being initialized.
- A reference cannot be reassigned once it is initialized. This makes it unsuitable for cases where the variable value is not provided at construction and needs to be set or changed later.

### mod01 - ex04 - files and strings
- program arguments
- open, close, read and write files.
```c++
#include <fstream>

// open to read
ifstream fin;
fin.open("file.txt", ios::in); // or just ifstream fin("file.txt", ios::in);
if (!fin) cout << "file not found!" << endl;
else
{
  fin >> var;
  while (cin >> var) ...
  // Or check for EOF: fin.eof()
}
fin.close();
  
// open to write
ofstream fout; // or just ofstream fout("file.txt", ios::out | ios::trunc);
fout.open("file.txt", ios::out | ios::trunc); //ios::app for append
if (!fout) cout << "file failed to be created" << endl;
else
{
  fout << "writing in file" << endl;
}
fout.close();
```
- we can read chars (`char c; cin >> c;`), words (`string w; cin >> w;`) or lines (`string l; getline(cin, l);`)
- string function members: find, substr, append, ...
- "sed" (stream editor) refers to the Unix/Linux tool that replaces strings.
- tests: bash tests, diff command, ..
```sh
# if program or command returns 0, then success!
if ./prog arg1; then
  echo "ok";
else
  echo "fail";
fi
```
### mod01 - ex05
- logging: debug, info, warning, error
- pointers to member functions -> [here](https://github.com/Aryalexa/ft_cpp/wiki/Cpp-%E2%80%90-learn-more#member-function-pointers)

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
### mod01 - ex06


