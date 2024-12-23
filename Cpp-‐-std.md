## The Standard Library in C++
A collection of predefined classes, functions and templates.
It provides reusable functionality for common programming tasks, such as managing collections of data, handling input/output, working with strings, performing mathematical operations, ...

Several key components

### Containers (part of the STL - Standard Template Lib)
store and manage collections of data

- sequence containers: `std::vector` (dynamic size), `std:deque` (doubly-ended queue), `std::list` (doubly-linked list).
- associative containers: `std::map`, `std::set`, `std::multimap`, `std::multiset`
- unordered containers (hash-based key-value storage): `std::unordered_map`, `std::unordered_set`

### Algorithms
- search and sort: sort, binary_search
- modify: copy, reverse, shuffle
- utilities: accumulate, find

### Iterators
allowing sequential access to elements in containers.

- i/o iterators (read-only/write-only) 🌼
- bidirectional iterators: `std::list`
- random-access iterators: `std:vector`

### Strings
The class std::string is provided.
- concat: s1 + s2
- substr: `std::string::substr`
- search: `std::string::find`

### I/O streams
to handle input/output operations.
- Console i/o: `std::cin`, `std::cout`, `std::cerr`
- file i/o: `std::ifstream`, `std::ofstream`, `std::fstream` (both)


### Utilities
`std:pair`, `std:tuple`

### Math library
- arithmetic: pow, sqrt, abs
- trigonometric: sin, cos
- random: rand (c++98) and random (c++11)

### C++11+
- threading and concurrency
- smart pointers
- regex
- time and date 


