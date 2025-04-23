## within a class

### comparison operators.
return a bool and should not change the calling object.
  - all operators should be implemented to be able to offer all comparisons.
  - we can define just a core set (`==`,`<`) and derive the rest `a!=b : !(a==b)` , ...
  - after defining <,>,>=,<= gives you can sort.


### arithmetic operators.
return the class type, and do not change the calling obj.
- increment and decrement operators -> change the calling obj.
  - pre and post increment have almost the same signature. 
    - pre has no params. Return Type: void or MyClass& (most commonly MyClass& to allow chaining of operations).
    - post returns an obj of the class, it has a dummy int as param to distinguish both.
  - pre: Increments the value before use. -> modifies the obj
  - post: Increments the value after returning the previous state. -> creates a temp copy, modifies the obj, returns the copy.

### min and max.
  - When overloading them, we need two versions for each. This way the object could be modifiable or not, min just choose the smaller.
  - They need to be static: it is a class function (no instance-related)
```c++
// non-const reference (args and return)
static Fixed &min(Fixed &o1, Fixed &o2);

// const reference (args and return)
static const Fixed &min(const Fixed &o1, const Fixed &o2);
// -  the fn works in read-only contexts
```