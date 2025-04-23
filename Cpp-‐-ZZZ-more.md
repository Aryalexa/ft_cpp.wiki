
## variables
- private static const for MAX_N
- `uintptr_t` in C++

`uintptr_t` is an unsigned integer type 
- guaranteed to be large enough to hold a pointer. 
- It is defined in `<cstdint>`
- Stores memory addresses as integers
- used for pointer arithmetic or bitwise operations on pointers safely
- ensures ptr/int safe conversion, without truncation issues.

```cpp
int x = 42;
int* ptr = &x;  // Pointer to an integer

// Convert pointer to integer
uintptr_t int_address = reinterpret_cast<uintptr_t>(ptr);

// Convert back to pointer
int* ptr_again = reinterpret_cast<int*>(int_address);
```

....




#### BSP (binary space partitioning)

<details><summary>...</summary>

> How are you given each side of the triangle? If you are given the vertices of the triangle you can write the line between two points in the form ax+ by+ c= 0. 
> If a point is on one side of that line, ax+ by+ c will be larger than 0, if on the other, less than 0. For each line, check to see if the given point is on the same side as the third vertex. (check to see if ax+ by+ c has the same sign for both.) 
> If the given point is on the same side of the line given by each pair of vertices as the third vertex, the the point is inside the triangle.

Reference: https://www.physicsforums.com/threads/calculating-if-a-point-is-inside-outside-a-triangle-in-2d.158248/

I changed the equation of the line from ax+by+c=0 to mx+n-y=0 and it works.

More direct: https://stackoverflow.com/questions/2049582/how-to-determine-if-a-point-is-in-a-2d-triangle + https://math.stackexchange.com/questions/51326/determining-if-an-arbitrary-point-lies-inside-a-triangle-defined-by-three-points

</details>

