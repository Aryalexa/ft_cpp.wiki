- templates - generic code for multiple data types
- they go in the header files

## Function templates

```c++
template <typename T>
T add (T a, T b) {
  return a + b;
}
```
- remember to use const references when a copy is not necessary, for strings and other objects specially.

Use
```c++
add(2, 3);
add("hi", "bye");
```

### functions as parameters: Function Pointer vs. Callable
We are comparing:
```c++
// 1 - Function Pointer
template <typename T, typename V>
void some_func(V (*func)(T));
// vs
// 2 - Callable Object Style (Generic Functor)
template <typename Func>
void some_func(Func func)
```

<details><summary>
🔹 1. Function Pointer Style
</summary>

✅ Characteristics:
- Accepts only function pointers with exact signature V func(T).
- Does not support functors, lambdas (in C++11+), or binded parameters.
- Type deduction is limited: must match argument and return type exactly.

🔒 Limitations:
- No functors (structs/classes with operator()).
- Can’t easily pass functions that take additional/bound arguments.
- Signature must be precise. You can’t omit parameters or use overloads.
</details>

<details><summary>
🔹 2. Callable Object Style (Generic Functor)
</summary>

✅ Characteristics:
- Accepts anything callable with signature-compatible usage:
  - Function pointer ✅
  - Functor (object with operator()) ✅
  - Instantiated function objects ✅
- Much more flexible. Works well with templates and binding techniques.

🔥 Bonus (even in C++98):
You can create your own "functor structs" for dynamic behavior:

```cpp
struct Double {
    int operator()(int x) const { return x * 2; }
};
some_func<int>(Double()); // Totally valid
```
</details>

## Class templates
You can define your templates in the header files as usual. Or, if you want to, you
can write your template declarations in the header files and write their implementations
in `.tpp` files.

```c++
template <typename T>
class MyClass
{
private:
  T c;
...
}
```

Use:

```cpp
MyClass<int> obj_i(param);
MyClass<std::string> obj_s(param);

...
```

