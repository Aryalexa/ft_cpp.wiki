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