## Exceptions
mechanism used to handle runtime errors or exceptional circumstances in a program.
- Instead of crashing, the program can "throw" an exception, allowing it to be "caught" and handled gracefully.
- They separate error-handling code from regular code.
- They improve program robustness by handling unexpected cases.

### Keywords
- `try` block: Encapsulates code that may throw exceptions.
- `throw` keyword: Used to signal that an exception has occurred.
- `catch` block: Captures and handles the exception.
```c++
try {
    // Code that might throw an exception
    throw 42;
} catch (int error) {
    // Code to handle the exception
    std::cout << "Caught an exception: " << error << std::endl;
}
```

### Types of Exceptions
You can throw and catch any data type in C++, such as:
- Built-in types: int, double, char, etc.
- User-defined types: Classes, structs, or objects.
- Standard library exceptions: Like `std::exception`.

#### Best Practices
- Use standard exceptions: Use the standard library std::exception hierarchy when possible for consistency.
- Catch by reference: Catch exceptions as `const T&` to avoid unnecessary copying. Catching exceptions by value can lead to object slicing or inefficient copies.
- Functions could declare exceptions using `throw(type1, type2, ...)`, but this was not mandatory. Avoid declaring exceptions in C++98-style. It complicates code and is no longer supported in modern C++.
- you can declare custom exceptions inside your classes as nested types if they are specific to that class.

#### Common exceptions
- `std::exception`: Base class for all standard exceptions.
- `std::runtime_error`: For runtime errors.
- `std::logic_error`: For logic-related errors.
- `std::out_of_range`: Thrown when accessing invalid container indices.

### Using `std::exception` as a Base Class
1. Derive your custom exception class from `std::exception`.
2. Override the `what()` method, which returns a `const char*` describing the exception.
```c++
#include <iostream>
#include <exception>

class CustomException : public std::exception {
public:
    const char* what() const noexcept override {
        return "Custom exception occurred!";
    }
};

int main() {
    try {
        throw CustomException();
    } catch (const std::exception& e) {
        std::cout << e.what() << std::endl;
    }
    return 0;
}
```
We can pass an argument (like a message) to the constructor for the class to use it when convenient.
```c++
class MyException : public std::exception {
    private:
        const char* message;
    public:
        explicit MyException(const char* msg) : message(msg) {}

        const char* what() const noexcept override {
            return message;
        }
    };
```
