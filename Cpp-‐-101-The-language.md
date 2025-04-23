<details><summary>
Leaks
</summary>

use any of the different tools available on the computer such as `leaks`, `valgrind`, or `e_fence`.
</details>

<details><summary>
🔹 compilation
</summary>

```sh
c++ -Wall -Wextra -Werror main.cpp MyClass.cpp other.cpp
```

- `c++` is often just a **symlink** to the default C++ compiler on your system. On most Linux systems, it points to g++. Clang for Mac.
- flags `-Wall -Wextra -Werror` for warnings.

Compiling with the flag `-std=c++98`
- You can control the version of the C++ standard your compiler uses by specifying the appropriate standard flag in the compiling command.
- When you specify a C++ standard (e.g., -std=c++98), the compiler will enable or disable features depending on the selected version, and strictly enforce rules of the specified version.
- Testing for Compatibility: If you need to work on both modern and legacy projects, explicitly compile your code with the required version flag to ensure compatibility
```
g++ -std=c++98 -o legacy_program legacy_program.cpp   # Legacy
g++ -std=c++17 -o modern_program modern_program.cpp   # Modern

```

</details>

<details><summary>🔹 style guides</summary>

The [Google C++ style guide](https://google.github.io/styleguide/cppguide.html) is widely referenced.

Some general guides
- Naming: 
  - `UpperCamelCase` for classes, 
  - `snake_case` or `camelCase` for vars
- Indentation: Usually 2 or 4 spaces, no tabs
- Braces: Opening braces on the same line {
- Constants: `kMaxLength`, `MAX_SIZE`, or `MaxLength` depending on guide
- Files: .cpp for implementation, .h or .hpp for headers
  - Files containing class code will be named according to the class name. (ClassName.hpp/ClassName.h, ClassName.cpp, or ClassName.tpp)
- Function Style: Short inline vs long multi-line declarations
- Includes Ordered: standard, third-party, local
- Spacing: `int x = 0;`, not `int x=0;`


Automated Tools to Enforce Style
- clang-format: Applies consistent formatting (supports Google, LLVM, etc.)
- cpplint: Google-style linter for C++ code
- astyle: Artistic Style: formatter for C/C++/Java

```bash
# Example clang-format usage:
clang-format -style=Google -i myfile.cpp
```


</details>

<details><summary>🔹 The standard library and external libraries</summary>

📙 C++ Standard Library
- It is a collection of classes and functions provided by the C++ language to perform common tasks.
- It is part of the C++ standard and every compliant compiler must provide it.
- It includes
  - Utilities (iostream, string, tuples, math, time, ...)
  - Containers (vector, deque, map, ..) and Algorithms (`<algorithm>`).
- The STL (Standard Template Library) is a subset of the C++ Standard Library focused on generic containers and algorithms, built using templates. (the data structures and algorithms toolbox inside the standard library)
- STL includes
  - Containers: vector, list, map, set, etc.
  - Algorithms: sort, find, count, accumulate, etc.
  - Iterators: A unified way to traverse containers.
  - Function objects (functors)

```
C++ Standard Library
├── I/O: <iostream>, <fstream>
├── Strings: <string>, <cstring>
├── STL:
│   ├── Containers: <vector>, <list>, <map>, ...
│   ├── Algorithms: <algorithm>, <numeric>
│   ├── Iterators: <iterator>
├── Utilities: <utility>, <tuple>, <functional>
├── Memory: <memory>
├── Time: <ctime>, <chrono> (C++11+)
├── Type Traits: <typeinfo>, <type_traits> (C++11+)
```

📚 External libraries

- 🔸 types
  - 1️⃣ header-only libs. Ex: Boost, Eigen
    - simply include the header file `#include <Eigen/Dense>`
  - 2️⃣ static libs. They are `.a`/`.lib` files that need to be linked at runtime.
    - link the lib using the compiler (-l flag)
    - provide the include (-I flag) and library (-L flag) paths.
    ```sh
    g++ -I/usr/include -L/usr/lib -lboost_system -o my_program my_program.cpp
    ```
  - 3️⃣ dynamic/shared libs. They are `.so`/`.dyLib`/`.dll` files linked at runtime.
- 🔸 Boost - a popular general-purpose external lib
  - many areas: containers, threading, regex, file systems, networking, etc.
  - high-quality, peer-reviewed.
  - Install via system package managers or source code.
- 🔸 More libs: GLib, Eigen, Armadillo, CGAL, SDL2, SFML, OpenGL/GLFW/GLUT, Qt, wxWidgets, Boost.Asio, POCO C++, TensorFlow C++ API, Dlib, SQLite3, MySQL Connector/C++, Google Test, fmt, spdlog, Cereal/Boost.Serialization
- 🔸 Install libraries via System Package Managers: Most libraries are available via package managers like apt (Ubuntu), brew (macOS), or pacman (Arch).
```sh
# Example: Installing Boost on Ubuntu
sudo apt install libboost-all-dev
```
- 🔸 Install from Source
```sh
git clone https://github.com/some-library.git
cd some-library
mkdir build && cd build
cmake .. && make && sudo make install
```

</details>

<details><summary>
🔹 headers
</summary>

### Header files (.h).

You should use each of each of your headers independently from others. Avoid the problem of double inclusion by adding include guards.

- guards 
```c++
#ifndef MYCLASS_H    // Include Guard Start
#define MYCLASS_H

#include <string>    // Only include what's necessary
...

#endif
```
- or `#pragma once` at the beginning of the file

</details>


<details><summary>
🔹 namespaces 
</summary>

### Namespaces
Namespaces allow you to organize code and avoid naming conflicts.

- You can define your own namespaces.
```c++
namespace myNamespace {
    int value = 42;
    void myfunction() {
       ...
    }
}
```

- You can access namespaces elements
```c++
myNamespace::myfunction();
```

- the `using` keyword. It can import an element from the namespace or the entire namespace.
```c++
// using
using myNamespace::value; // now use just value
std::cout << value << std::endl;

// using namespace
using namespace myNamespace; // now you can use its elements without `myNamespace::`
myfunction();
```
- Use namespaces (`std`, custom) for code organization and to avoid name conflicts.
- Avoid `using namespace` in headers or global scope for larger projects. Importing only some elements is ok.
- The placement for the `using`: (ie:  `using std::cout`)
  - inside a function - limited scope
  - at the top of a .cpp file
    - avoid polluting header files, this pollutes global scope for all files that include the header.



#### std lib's header files
Example of a header file
- `<cctype>` is part of the C++ Standard Library.
- `<cctype>` belongs to the Standard Library's header files for character handling.
- It’s a C++ wrapper for the C <ctype.h> header, which provides similar functionality.
- If you include `<ctype.h>` instead of `<cctype>`, the functions are in the global namespace.

#### the `std` namespace
All standard library features are part of the std namespace
```c++
#include <iostream>
...
std::cout << "Hello, World!" << std::endl;
```
- To avoid writing `std::` repeatedly, you can use `using namespace std;`. However, importing std globally is discouraged in large programs due to potential naming conflicts.
</details>