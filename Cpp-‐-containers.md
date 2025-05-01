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
- 🌺`vector` - resizable contiguous array (dynamic arrays)
- `inplace_vector` (C++26) - resizable, fixed capacity, inplace contiguous array
- `hive` (C++26) - collection that reuses erased elements' memory
- 🌺`deque` - double-ended queue
- `forward_list` (C++11) - singly-linked list
- 🌺`list` - doubly-linked list
 
#### 🧊 Associative containers
Associative containers implement sorted data structures that can be quickly searched (O(log n) complexity).

- 🌺`set` - collection of unique keys, sorted by keys (trees)
- 🌺`map` - collection of key-value pairs, sorted by keys, keys are unique (associative arrays)
- 🌺`multiset` - collection of keys, sorted by keys
- 🌺`multimap` - collection of key-value pairs, sorted by keys

#### 🧊 Unordered associative containers (since C++11)
Unordered associative containers implement unsorted (hashed) data structures that can be quickly searched (O(1) average, O(n) worst-case complexity).

- `unordered_set` (C++11) - collection of unique keys, hashed by keys
- `unordered_map` (C++11) - collection of key-value pairs, hashed by keys, keys are unique
- `unordered_multiset` (C++11) - collection of keys, hashed by keys
- `unordered_multimap` (C++11) - collection of key-value pairs, hashed by keys

#### 🧊 Container adaptors
Container adaptors provide a different interface for sequential containers.

- 🌺`stack` - adapts a container to provide stack (LIFO data structure)
- 🌺`queue` - adapts a container to provide queue (FIFO data structure)
- 🌺`priority_queue` - adapts a container to provide priority queue (heaps)
- `flat_set` (C++23) - adapts a container to provide a collection of unique keys, sorted by keys
- `flat_map` (C++23) - adapts two containers to provide a collection of key-value pairs, sorted by unique keys
- `flat_multiset` (C++23) - adapts a container to provide a collection of keys, sorted by keys
- `flat_multimap` (C++23) - adapts two containers to provide a collection of key-value pairs, sorted by keys

#### 🧊 Views (since C++20)
Views provide flexible facilities for interacting with one- or multi-dimensional views over a non-owning array of elements.

- `span` (C++20) - a non-owning view over a contiguous sequence of objects
- `mdspan` (C++23) - a multi-dimensional non-owning array view

### Use
> Seeing a performance table could be interesting

```cpp
??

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


## Main containers

<details><summary> 🏔vector </summary>

`std::vector` - dynamic array with automatic resizing
  - highlight: Dynamic resizing, random access, efficient traversal. (resize, reserve)
  - contiguous memory (O(1) to insert/delete at the end, O(n) elsewhere)
  - random access ([] op, at()) (O(1) for random access)
- operators: capacity, reserve

Internal Structure
- Contiguous memory layout (like C arrays).
- Single memory block allocated on the heap.

Use vector when:
- You need fast random access.
- Frequent use of push_back().
- You don't need fast insertions/removals at the front.
- Cache performance is important (contiguous memory helps).

```cpp
// Create a vector containing integers
std::vector<int> v; // = {8, 4, 5, 9}; //Brace initialization was introduced in C++11.
l.push_back(8);
int arr[] = {1,8,5,6,3,4,0,9,7,2};
std::vector<int> vt(arr, arr + 10);
```
</details>

<details><summary> 🏔list </summary>

`std::list` - doubly-linked list
  - highlight: Fast insertion/deletion at _any position_.
  - no random access (O(n) to traverse)
  - efficient insertions/deletions (O(1)) at any position if you use an iterator 🌼
  - operators: splice, remove, remove_if, unique, merge, sort, reverse
```cpp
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
```
</details>

<details><summary> 🏔deque </summary>
Double-ended queue.
- highlight: Fast insertions/removals _at both ends_. push and pop for front and back.

Internal Structure
- Internally composed of multiple memory blocks (segments).
- Supports fast insertion/removal from both ends.

Use `deque` when:
- You need fast push/pop at both ends.
- Memory allocation overhead at front/back is important.
- You don’t care about slight random-access performance penalty.

```cpp

// Create a deque containing integers
std::deque<int> d;
l.push_back(7);

```
</details>

<details><summary> 🏔map/set </summary>

- highlight: efficient _searches_ (insert, find (by key), count (checker), erase)
```cpp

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


// print maps
void print_map(const std::string& comment, const std::map<std::string, int>& m)
{
    std::cout << comment;
    for (std::map<std::string, int>::const_iterator it = m.begin(); it != m.end(); ++it)
        std::cout << "[" << it->first << "] = " << it->second << "; ";
    std::cout << '\n';
}
std::map<std::string, int> m;
m["CPU"] = 10;
m["GPU"] = 15;
m["RAM"] = 20;
print_map("1) Initial map: ", m);
m["CPU"] = 25;
m["SSD"] = 30;
print_map("2) Updated map: ", m);
std::cout << "3) m[UPS] = " << m["UPS"] << '\n'; // new key
print_map("4) Updated map: ", m);
m.erase("GPU");
print_map("5) After erase: ", m);
// No erase_if in C++98; manual erase:
for (std::map<std::string, int>::iterator it = m.begin(); it != m.end(); )
{
  if (it->second > 25)
    m.erase(it++);
  else
    ++it;
}
print_map("6) After manual erase: ", m);
std::cout << "7) m.size() = " << m.size() << '\n';
m.clear();
std::cout << "8) Map is empty: " << (m.empty() ? "true" : "false") << '\n';

```
</details>

<details><summary> 🏔stack </summary>

`std::stack` is a container adaptor, which:
- Does not expose iterators.
- Uses an underlying container like std::deque or std::vector.

Very easy:
- .push() → add element
- .pop() → remove top element
- .top() → access top element
- .empty() → check if stack is empty

```cpp
// stack
std::stack<int> s;
s.push(10);
s.push(20);
s.push(30);
while (!s.empty())
{
  std::cout << "Top: " << s.top() << "\n";
  s.pop();
}
```
</details>

<details><summary> 🏔queue </summary>

```cpp
//queue
#include <cassert>

std::queue<int> q;
q.push(0);
q.push(1);
q.push(2);
q.push(3);
assert(q.front() == 0);
assert(q.back() == 3);
assert(q.size() == 4);
q.pop();
assert(q.size() == 3);
std::cout << "q: ";
while (!q.empty())
{
  std::cout << q.front() << " ";
  q.pop();
}
std::cout << '\n';
assert(q.size() == 0);
```
</details>

<details><summary> 🏔priority queue </summary>

```cpp
// pq 
#include <queue>
#include <vector>
#include <functional> // for std::greater

struct CustomLess
{
    bool operator()(int l, int r) const { return l > r; }
};
int arr[] = {1,8,5,6,3,4,0,9,7,2};
std::vector<int> data(arr, arr + 10);

std::priority_queue<int> max_pq(data.begin(), data.end());
std::cout << "Max priority queue: ";
while (!max_pq.empty())
{
  std::cout << max_pq.top() << " ";
  max_pq.pop();
}
std::cout << "\n";

std::priority_queue<int, std::vector<int>, std::greater<int> > min_pq(data.begin(), data.end());
std::cout << "Min priority queue: ";
while (!min_pq.empty())
{
  std::cout << min_pq.top() << " ";
  min_pq.pop();
}
std::cout << "\n";

std::priority_queue<int, std::vector<int>, CustomLess> custom_pq(data.begin(), data.end());
std::cout << "Custom priority queue: ";
while (!custom_pq.empty())
{
  std::cout << custom_pq.top() << " ";
  custom_pq.pop();
}
std::cout << "\n";
```
</details>

## Iterating Containers

🍅 What Makes a Container Iterable?

A container is iterable if it provides:
- An iterator type that supports traversal (e.g., forward, bidirectional)
  - We can do `container::iterator`.
- begin() and end() member functions
  - they return an iterator for the container.

...

---

```cpp
#include <algorithm> // for std::for_each
```