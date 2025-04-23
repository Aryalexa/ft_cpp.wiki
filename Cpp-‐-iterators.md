## Iterators
allowing sequential access to elements in containers.

- i/o iterators (read-only/write-only) 🌼
- bidirectional iterators: `std::list`
- random-access iterators: `std:vector`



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

