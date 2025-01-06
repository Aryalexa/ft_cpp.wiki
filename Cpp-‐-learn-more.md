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

- You can access namespaces
```c++
myNamespace::myfunction();
```

- the `using` keyword. It can import an element from the namespace or the entire namespace.
```c++
using myNamespace::value; // now use just value
std::cout << value << std::endl;

using namespace myNamespace; // now you can use its elements without `myNamespace::`
myfunction();
```
- Use namespaces (`std`, custom) for code organization and to avoid name conflicts.
- Avoid `using namespace` in headers or global scope for larger projects.

#### std lib's header files
Example
- `<cctype>` is part of the C++ Standard Library. 
- It’s a C++ wrapper for the C <ctype.h> header, which provides similar functionality.
- `<cctype>` belongs to the Standard Library's header files for character handling.
- If you include `<ctype.h>` instead of `<cctype>`, the functions are in the global namespace.

#### the `std` namespace
All standard library features are part of the std namespace
```c++
#include <iostream>
...
std::cout << "Hello, World!" << std::endl;
```
- To avoid writing std:: repeatedly, you can use `using namespace std;`. However, importing std globally is discouraged in large programs due to potential naming conflicts.

### Iterators: when to use them
use them when
1. Container Doesn't Support Indexing
- Containers like list, map, set does not, the only way to traverse them efficiently is with iterators.
- For containers like std::vector or std::deque, **index**-based loops are often simpler and more readable.

2. Performing Reverse Iteration
- using reverse iterators `rbegin()` and `rend()`
3. Algorithm integration
- Many STL algorithms (e.g., std::sort, std::find) accept iterators as input. 
```c++
std::vector<int> vec = {3, 1, 4, 1, 5};
std::sort(vec.begin(), vec.end());  // Sorts the vector using iterators
```



### Iterators: `++it` is more efficient than `it++`
- `++it` (Pre-Increment): Increments the iterator and returns the incremented iterator.
- `it++` (Post-Increment): Increments the iterator but returns a copy of the iterator before incrementing.
- creating a temporary copy for iterators (especially for containers like `std::list` or `std::map`) is expensive and unnecessary.
- For simple data types like integers, there's no noticeable performance difference.

```c++
std::list<int> lst = {1, 2, 3};
for (std::list<int>::iterator it = lst.begin(); it != lst.end(); ++it) {
    std::cout << *it << " ";  // Outputs: 1 2 3
}
```
- For containers where iterators involve complex operations (e.g., `std::map` or `std::set`), always prefer `++it` over `it++` unless you specifically need the behavior of post-increment (i.e., a copy of the iterator before incrementing).




### default function args
C++ allows default arguments in function declarations (not allowed in C)

```c++
#include <iostream>
void greet(const std::string& name = "Guest") {
    std::cout << "Hello, " << name << "!" << std::endl;
}

int main() {
    greet();            // Outputs: Hello, Guest!
    greet("Alice");     // Outputs: Hello, Alice!
    return 0;
}
```

### Function Overloading
In C++, you can have multiple functions with the same name, provided they have different parameter types or numbers.
```
void print(int x) { ... }
void print(double x) { ... }
int main() {
    print(10);    // Calls the int version
    print(3.14);  // Calls the double version
    return 0;
}
```
