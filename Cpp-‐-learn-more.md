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