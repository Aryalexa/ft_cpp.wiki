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

# member variables

- **direct initialization** (with parentheses), which is a valid C++ style.


# member functions
- 🔮 `const` at the end of the function declaration
  - the function cannot modify the state of the object it belongs to.
  - It **promises** that this member function will not change any member variables of the class (except those explicitly marked as `mutable`).
  - The `const` applies to the object on which the function is called, ensuring it is read-only when this function executes.
  - Typical examples include:
    - Getter functions that simply return the values of member variables.
    - Utility functions that perform calculations based on member variables without altering them.



### Member-function pointers
- function related with an instance of a class
- used to store and invoke member functions of a class dynamically
- dynamically: based on certain conditions, for example, in event-driven systems, callbacks, or when implementing the Strategy Design Pattern.🌼
- unlike regular function pointers, member function pointers require an instance of the class (or a pointer to an instance) to call the function.

```c++
REVISAR - this is wrong ❌🧨🔴⚠️
// func is a member-function pointer
obj.func();
obj->func();
this->func();
```
#### using member-function pointers
```c++
// declare: <ReturnType (ClassName::*PointerName)(FunctionArgs);>
int (MyClass::*func)(string arg1); // now you can use func as a pointer.

// typedef + declare
typedef int (MyClass::*MyClassFunc)(string s);
MyClassFunc func;

// assign
func = &MyClass::funcA;

// call from and instance
(obj.*func)("as");

// call via a pointer of an instance
(objpointer->*func)("be");
```
#### use case: Callbacks or Strategy Patterns

Strategy Pattern example
- class Strategy
  - 3 public functions that execute 3 different strategies.
    - same structure
- class Character
  - Each character has a strategy: an private instance of Strategy
  - publicly defines the type "member function pointer" valid to point to any of the strategies functions from the Strategy class.
  - The character has a public function "attack" that receives as argument a member function pointer of the type we have just defined. 
- when we create an instance of a character, they can call the attack function with any strategy, using the strategies functions addresses.

