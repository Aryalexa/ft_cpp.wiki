overload of operators `<retType> [&]operator<Symbol>() [const]`
  - it can return a variable or a reference (&).
  - if the args should not change -> const (the arg)
  - if you don't need a copy of the args -> reference
  - if the operation should not change the obj calling -> const (the fn)

-----

### 🍁insertion operator `<<`
it inserts a representation into the output stream object passed as a parameter.
```c++
// overload 
std::ostream &operator<<(std::ostream &out, const MyClass &obj) const;
//  - it should return a reference: the modified ostream object. 
//  - the second parameter changes to what we want to use with <<.
```

## within a class

### 🍁comparison operators.
return a bool and should not change the calling object.
  - all operators should be implemented to be able to offer all comparisons.
  - we can define just a core set (`==`,`<`) and derive the rest `a!=b : !(a==b)` , ...
  - after defining <,>,>=,<= gives you can sort.


### 🍁arithmetic operators.
return the class type, and do not change the calling obj.
- increment and decrement operators -> change the calling obj.
  - pre and post increment have almost the same signature. 
    - pre has no params. Return Type: void or MyClass& (most commonly MyClass& to allow chaining of operations).
    - post returns an obj of the class, it has a dummy int as param to distinguish both.
  - pre: Increments the value before use. -> modifies the obj
  - post: Increments the value after returning the previous state. -> creates a temp copy, modifies the obj, returns the copy.

### 🍁min and max.
  - When overloading them, we need two versions for each. This way the object could be modifiable or not, min just choose the smaller.
  - They need to be static: it is a class function (no instance-related)
```c++
// non-const reference (args and return)
static Fixed &min(Fixed &o1, Fixed &o2);

// const reference (args and return)
static const Fixed &min(const Fixed &o1, const Fixed &o2);
// -  the fn works in read-only contexts
```