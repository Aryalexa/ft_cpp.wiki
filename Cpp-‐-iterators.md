## Iterators
Iterators are used to access and iterate through elements of data structures (vectors, sets, etc.), by "pointing" to them.

Example "iterate through a vector"
```cpp
// Create a vector called cars that will store strings
vector<string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

// Create a vector<string> iterator
vector<string>::iterator it;

// Loop through the vector with the iterator
for (it = cars.begin(); it != cars.end(); ++it) {
  cout << *it << "\n";
}
```
- we create a "vector iterator" called `it`, that we will use to loop through the vector.
- we have to explicitly declare and specify the type of the iterator (c++98). Use 'typename' prior to dependent type names like `T::iterator`
- `begin()` and `end()` are functions that belong to data structures
  - `begin()` returns an iterator that points to the first element of the data structure.
  - `end()` returns an iterator that points to one position after the last element. (`it = cars.end() - 1; // last elem`)
- The dereference operator `(*it)` accesses the element the iterator points to.


Iterators allow sequential access to elements in containers.
- i/o iterators (read-only/write-only) 🌼
- bidirectional iterators: `std::list`
- random-access iterators: `std:vector`



### Iterators: when to use them

> different data structures support iterators (vector, list, deque, map and set), while stacks and queues do not.


use them when
- 🍍 Container Doesn't Support Indexing
  - Containers like `list`, `map`, `set` does not, the only way to traverse them efficiently is with iterators.
  - For containers like `std::vector` or `std::deque`, **index**-based loops are often simpler and more readable.
  > When you are just reading the elements, and don't need to modify them, the for-each loop is much simpler and cleaner than iterators.
  > However, when you need to add, modify, or remove elements during iteration, iterate in reverse, or skip elements, you should use iterators.

- 🍍 Performing Reverse Iteration
  - using reverse iterators `rbegin()` and `rend()`

- 🍍 Algorithm integration
  - Many STL algorithms (e.g., `std::sort`, `std::find`) accept iterators as input. 
  - For example, the `sort()` function takes iterators (typically returned by `begin()` and `end()`) as parameters to sort elements in a data structure from the beginning to the end.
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

