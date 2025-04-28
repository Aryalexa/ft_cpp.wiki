## Containers
- https://en.cppreference.com/w/cpp/container
- https://cplusplus.com/reference/stl/

The Containers library is a generic collection of class templates and algorithms that allow programmers to easily implement common data structures like queues, lists and stacks.
- They are data structures provided by the C++ Standard Template Library (STL). 
- They manage memory automatically and offer built-in operations like adding, removing, and iterating over elements.
- they are grouped so that each of which is designed to support a different set of operations.
-The container manages the storage space that is allocated for its elements and provides member functions to access them, either directly or through iterators (objects with properties similar to pointers)


### List of containers

#### 🧊 Sequence containers
Sequence containers implement data structures which can be accessed sequentially.

- `array` (C++11) - fixed-sized inplace contiguous array
- vector - resizable contiguous array (dynamic arrays)
- inplace_vector (C++26) - resizable, fixed capacity, inplace contiguous array
- hive (C++26) - collection that reuses erased elements' memory
- deque - double-ended queue
- forward_list (C++11) - singly-linked list
- list - doubly-linked list
 
#### 🧊 Associative containers
Associative containers implement sorted data structures that can be quickly searched (O(log n) complexity).

- set - collection of unique keys, sorted by keys (trees)
- map - collection of key-value pairs, sorted by keys, keys are unique (associative arrays)
- multiset - collection of keys, sorted by keys
- multimap - collection of key-value pairs, sorted by keys

#### 🧊 Unordered associative containers (since C++11)
Unordered associative containers implement unsorted (hashed) data structures that can be quickly searched (O(1) average, O(n) worst-case complexity).

- unordered_set (C++11) - collection of unique keys, hashed by keys
- unordered_map (C++11) - collection of key-value pairs, hashed by keys, keys are unique
- unordered_multiset (C++11) - collection of keys, hashed by keys
- unordered_multimap (C++11) - collection of key-value pairs, hashed by keys

#### 🧊 Container adaptors
Container adaptors provide a different interface for sequential containers.

- stack - adapts a container to provide stack (LIFO data structure)
- queue - adapts a container to provide queue (FIFO data structure)
- priority_queue - adapts a container to provide priority queue (heaps)
- flat_set (C++23) - adapts a container to provide a collection of unique keys, sorted by keys
- flat_map (C++23) - adapts two containers to provide a collection of key-value pairs, sorted by unique keys
- flat_multiset (C++23) - adapts a container to provide a collection of keys, sorted by keys
- flat_multimap (C++23) - adapts two containers to provide a collection of key-value pairs, sorted by keys

#### 🧊 Views (since C++20)
Views provide flexible facilities for interacting with one- or multi-dimensional views over a non-owning array of elements.

- span (C++20) - a non-owning view over a contiguous sequence of objects
- mdspan (C++23) - a multi-dimensional non-owning array view

### Use
> Seeing a performance table could be interesting

```
// Create a vector containing integers
std::vector<int> v; // = {8, 4, 5, 9}; //Brace initialization was introduced in C++11.
l.push_back(8);

// Create a deque containing integers
std::deque<int> d;
l.push_back(7);


// Create a list containing integers
std::list<int> l;
l.push_back(7);
l.push_back(5);
l.push_back(16);

// Insert an integer before 16 by searching (c++11+)
auto it = [std::find](http://en.cppreference.com/w/cpp/algorithm/find)(l.begin(), l.end(), 16);
if (it != l.end())
  l.insert(it, 42);
// Insert an integer before 16 by searching (c++98)
std::list<int>::iterator it = std::find(l.begin(), l.end(), 16);
if (it != l.end())
  l.insert(it, 42);


// op << for sets
template<typename T>
std::ostream& operator<<(std::ostream& out, const std::set<T>& set)
{
    if (set.empty())
        return out << "{}";

    typename std::set<T>::const_iterator it = set.begin();
    out << "{ " << *it;
    ++it;
    for (; it != set.end(); ++it)
    {
        out << ", " << *it;
    }
    return out << " }";
}
std::set<int> set;
set.insert(1);
std::cout << set << '\n';







```


## Containers Operations

Sequence containers common operations
- Iterators (begin(), end(), rbegin(), rend()).
- Capacity (size(), empty(), max_size(), resize()).
- Element access (at(), [] op, front(), back())
- Modifiers (assign, insert, erase, push_back, pop_back, push_front, pop_front, clear, swap).

Associative containers common operations
- Iterators (begin(), end(), rbegin(), rend()).
- Capacity (size(), empty(), max_size()).
- Element access ([] op for maps)
- Modifiers (insert, erase, clear, swap).
- more operations (count, find, equal_range, lower_bound, upper_bound)
- observers (get_allocator, key_comp, value_comp)

> Read-only methods never [invalidate](https://en.cppreference.com/w/cpp/iterator#Dereferceability_and_validity) iterators or references. Methods which modify the contents of a container may invalidate iterators and/or references.

Container-Specific Highlights
- std::vector: Dynamic resizing, random access, efficient traversal. (resize, reserve)
- std::list: Fast insertion/deletion at _any position_.
- std::map/std::set: efficient _searches_ (insert, find (by key), count (checker), erase)
- std::deque: Fast insertions/removals _at both ends_. push and pop for front and back

## Main containers
<details><summary> vector </summary>
`std::vector` - dynamic array with automatic resizing
  - contiguous memory (O(1) to insert/delete at the end, O(n) elsewhere)
  - random access ([] op, at()) (O(1) for random access)
- operators: capacity, reserve
</details>
<details><summary> list </summary>
`std::list` - doubly-linked list
  - no random access (O(n) to traverse)
  - efficient insertions/deletions (O(1)) at any position if you use an iterator 🌼
  - operators: splice, remove, remove_if, unique, merge, sort, reverse
</details>
<details><summary> xx </summary>
</details>
<details><summary> xx </summary>
</details>
<details><summary> xx </summary>
</details>





#include <algorithm> // for std::for_each
