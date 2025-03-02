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

## randomness
- `rand()` - Generates a pseudo-random number between 0 and RAND_MAX (default 32767, generally). `rand()` is deterministic and behaves based on its internal state.
- `rand() % N` - Limits random values to 0 to N-1.

🔅 Using only `rand()` will always get the same sequence of numbers every time the program runs.

- `srand(seed)` sets the seed to control the sequence of random numbers.
  - `rand()` produces a deterministic sequence from the same seed.
  - `srand(time(0))` is usually used, so it depends on the second the instruction is executed.

🔅 The state of rand() progresses independently of the time, but how quickly the program executes between rand() calls can affect which part of the sequence you're on.
- Now, if you repeatedly call rand() with very little time between calls (like in a tight loop), the internal state may not change enough to produce new, diverse values. You essentially stay within the same "area" of the sequence, meaning you might keep getting the same values or predictable patterns.
- By introducing sleep(1) between calls, you're slowing down the execution, which means:
  - The internal state of rand() has more time to evolve.
  - By the time you call rand() again, you're further along in the sequence and likely getting a new value.
- The internal state is updated with each call to rand(), but if the calls are too close together, you're more likely to see patterns due to insufficient state progression. Delays simply give the state more time to evolve and produce different results.





