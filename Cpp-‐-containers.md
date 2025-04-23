#### Containers
They are data structures provided by the C++ Standard Template Library (STL). 
- They manage memory automatically and offer built-in operations like adding, removing, and iterating over elements.
  - std::vector - dynamic array with automatic resizing
    - contiguous memory (O(1) to insert/delete at the end, O(n) elsewhere)
    - random access ([] op, at()) (O(1) for random access)
  - std::array* (C++11)
    - raw c-style arrays (`int ar[5]`) are not containers - fixed size, fast and lightweight
    - `std::array<int> arr` is a container (c++11) - fixed size, safe access, itarators support
  - std::list - doubly-linked list
    - no random access (O(n) to traverse)
    - efficient insertions/deletions (O(1)) at any position if you use an iterator 🌼
  - std::deque - double-ended queue
  - std::map - associative container w key-value pairs (sorted)
  - std::set - collection of unique elements (sorted)
- Seeing a performance table could be interesting

#### Containers Operations
Common Operations
- Iterators (begin(), end(), rbegin(), rend()).
- Element access (at(), [] op, front(), back())
- Modifiers (push_back, insert, erase, clear).
- Capacity (size(), empty(), max_size()).

Container-Specific Highlights
- std::vector: Dynamic resizing, random access, efficient traversal. (resize, reserve)
- std::list: Fast insertion/deletion at _any position_.
- std::map/std::set: efficient _searches_ (insert, find (by key), count (checker), erase)
- std::deque: Fast insertions/removals _at both ends_. push and pop for front and back