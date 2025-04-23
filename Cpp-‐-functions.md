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
### Auxiliar/helper functions inside classes
Best Practices
- Approaches: Static or Unnamed Namespace
  - Adding the static keyword to the helper function makes it file-local, meaning its scope is restricted to the .cpp file. This prevents name clashes with functions in other files.
  - Another way to restrict an auxiliary function to a single .cpp file is to use an unnamed namespace. This is considered more modern and idiomatic C++ compared to static.
- Keep the Interface Minimal: Only include in the .h file what is part of the class's public or protected API. The .h file focuses only on the public interface of the class, making it easier to read and maintain.
- Document: Even if the function is hidden in the .cpp file, document its purpose in comments to help maintainers understand its role.

Is it really a helper function? When to Avoid This Approach
- Reusability: If the auxiliary function needs to be reused in other .cpp files, you might need to declare it in a .h file or consider moving it to a utility namespace or class.
- Testing: If the function needs to be tested independently, it must be declared and defined in a way that allows external access.

### Passings arguments
General methods
- Pass by **value** `void function(Type arg);`
   - a copy is created, you don't want to change the original value.
- Pass by **reference** `void function(Type &arg);`
  - modify the original value
- Pass by **constant reference** `void function(const Type &arg);`
  - read-only. prevent modification without creating a copy.
- Pass by **pointer** `void function(Type *arg);`
  - null pointers are available, your logic asks for pointers.
- Pass by Rvalue Reference (C++11+) `void function(Type &&arg);`
  - for handling temporary objects efficiently

Best practices by type
- primitive types (int, float, char) 
  - pass by value
  - need to modify the original value? by pointer or reference
- Large objects (string, vector, custom classes)
  - read-only -> by const ref
  - modify -> by ref
  - avoid pass by value - copies are expensive
- Arrays - by pointer or ref (`int (&arr)[5]`). Consider std::vector or std::array.
- Functions - by pointer or use `std::function`

Scenarios
- Function doesn’t modify the argument -> Pass by constant reference (`const &`).
- Function modifies the argument -> Pass by reference (&) or pointer (*).
- Working with small, lightweight data types -> Pass by value.
- Working with large, expensive-to-copy types -> Pass by constant reference (`const &`).
- Handling temporary objects (C++11+) -> Pass by rvalue reference (&&).
- Accepting optional/nullable arguments -> Pass by pointer (*).
- Working with arrays -> Pass by pointer or reference.

