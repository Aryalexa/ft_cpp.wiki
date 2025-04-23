## 📗 I/O streams
to handle input/output operations.

- Console i/o: `std::cin`, `std::cout`, `std::cerr`
- file i/o: std::ifstream, std::ofstream, std::fstream (both)

> `std::cout` vs `printf`

### console i/o

C++ uses the iostream library for input/output (instead of `printf` and `scanf`).

```c++
#include <iostream>

int x;
std::cout << "Enter a number: ";
std::cin >> x;
std::cout << "You entered: " << x << std::endl;
```
- they are type-safe and more readable, no need for format specifiers

#### input

- `std::cin` reads until first whitespace
- `std::getline` (from string lib) reads until new line.
- reading a number with `std::cin`:
```c++
cout << "Enter a positive number: ";
while (!(cin >> number) || number <= 0) { // check input and positive
    cin.clear(); // reset error state of std::in
    cin.ignore(1000, '\n'); //discard invalid chars in the input buffer..
    // ..up to a newline, preventing an infinite loop
    cout << "Invalid input. Please enter a positive number: ";
}
```
<details><summary>
Cleaning the input buffer
</summary>

Use `std::cin.ignore()`/`std::cin.ignore(n, delim)`.
- it skips characters in the input buffer.
- it discards invalid chars in the input buffer up to a newline, preventing an infinite loop.
- n: Maximum number of characters to ignore.
- delim: Delimiter where it stops ignoring (default is '\n').

Common uses
- discard the remaining input on the current line
```c++
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
```
- If you switch between different input methods (e.g., cin/getline), you must clean the buffer to prevent leftover input from interfering.
- If an invalid input is encountered (e.g., non-numeric input for an int), clear the error state with std::cin.clear() and clean the buffer
```c++
cin.clear();
cin.ignore(numeric_limits<streamsize>::max(), '\n');
```

> ⚠ be careful with the EOF as input (ctr-D)

</details>

#### output
##### output format manipulation
```c++
#include <iomanip>  // For manipulators

std::cout << std::fixed << std::setprecision(2) << 3.14159 << std::endl;  // Outputs 3.14
```


### File i/o

- open, close, read and write files.

```c++
#include <fstream>

// open to read
ifstream fin;
fin.open("file.txt", ios::in); // or just ifstream fin("file.txt", ios::in);
if (!fin) cout << "file not found!" << endl;
else
{
  fin >> var;
  while (cin >> var) ...
  // Or check for EOF: fin.eof()
}
fin.close();
  
// open to write
ofstream fout; // or just ofstream fout("file.txt", ios::out | ios::trunc);
fout.open("file.txt", ios::out | ios::trunc); //ios::app for append
if (!fout) cout << "file failed to be created" << endl;
else
{
  fout << "writing in file" << endl;
}
fout.close();
```
- we can read chars (`char c; cin >> c;`), words (`string w; cin >> w;`) or lines (`string l; getline(cin, l);`)
- string function members: find, substr, append, ...
- "sed" (stream editor) refers to the Unix/Linux tool that replaces strings.
- tests: bash tests, diff command, ..
```sh
# if program or command returns 0, then success!
if ./prog arg1; then
  echo "ok";
else
  echo "fail";
fi
```