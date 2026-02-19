### C++ Programming (Fundamentals I & II) - National Exit Exam Prep Materials
**Theme:** **Programming & Algorithms**
*(Secondary connections to Architecture & OS via Memory Management/Pointers)*

---

### **Strategic Summaries**

**1. C++ Basics, Compilation & Data Types**
*   *Core Competency:* Understanding how source code becomes executable and managing data representation in memory.
*   *Summary:* C++ is a compiled language. The process is **Preprocessing** (`#include`) $\rightarrow$ **Compilation** (Syntax check/Object code) $\rightarrow$ **Linking** (Combines object code + libraries $\rightarrow$ `.exe`).
    *   **Data Types:** Know the sizes (char=1 byte, int=4 bytes usually). `float` vs `double` precision.
    *   **Type Casting:** Implicit (automatic) vs. Explicit (`static_cast<type>(value)`).
    *   **Short-Circuit Evaluation:** In `A && B`, if A is false, B is never evaluated (critical for pointer safety like `if (ptr != NULL && *ptr == 5)`).
*   *Exit Exam Tip:* Memorize operator precedence! Specifically: `!` $\rightarrow$ Arithmetic (`*`, `/`, `+`, `-`) $\rightarrow$ Relational (`<`, `>`) $\rightarrow$ Logical (`&&`, `||`) $\rightarrow$ Assignment (`=`).

**2. Control Structures (Selection & Repetition)**
*   *Core Competency:* Controlling program flow and algorithmic logic.
*   *Summary:*
    *   **Switch:** Works only on integral types (int, char, enum). *Crucial:* Without `break`, execution falls through to the next case.
    *   **Loops:**
        *   `for`: Use when iteration count is known.
        *   `while`: Pre-test loop (may never run).
        *   `do...while`: Post-test loop (runs at least once).
    *   **Break/Continue:** `break` exits the loop; `continue` skips to the next iteration (update step in `for` loops).
*   *Exit Exam Tip:* Watch for semicolons after `if` or `while` headers (e.g., `while(x<5);` is an infinite empty loop).

**3. Functions (Modular Programming)**
*   *Core Competency:* Managing scope, memory stack, and recursion.
*   *Summary:*
    *   **Pass-by-Value:** Copy created. Original variable unchanged.
    *   **Pass-by-Reference (`&`):** Alias created. Changes affect the original. Efficient for large objects.
    *   **Static Variables:** Local scope, but lifetime is the entire program execution (retains value between calls).
    *   **Recursion:** Function calls itself. Requires a **Base Case** to prevent Stack Overflow.
    *   **Overloading:** Same name, different parameter signature (return type alone is not enough).
*   *Exit Exam Tip:* In code tracing questions, draw a "Stack" box. When a function is called, add variables. When it returns, cross them out.

**4. Arrays & Strings**
*   *Core Competency:* Handling contiguous memory blocks.
*   *Summary:*
    *   Arrays are fixed-size. Name of array = address of 0th element (constant pointer).
    *   **C-Strings:** Character arrays ending with `\0` (Null terminator). If you forget `\0`, printing it causes garbage output until a memory violation occurs.
    *   **Multidimensional:** Row-major order. `arr[i][j]` address calculation is `Base + (i * col_count + j) * size`.
*   *Exit Exam Tip:* Array indices are 0-based. An array `int a[5]` has indices 0-4. Accessing `a[5]` is an out-of-bounds error (often undefined behavior, not always a crash).

**5. Pointers & Memory Management (High Yield)**
*   *Core Competency:* Direct memory manipulation, Heap vs. Stack.
*   *Summary:*
    *   `&` (Address-of) vs `*` (Dereference).
    *   **Pointer Arithmetic:** `ptr + 1` moves the address by `sizeof(type)` bytes.
    *   **Pointers vs Arrays:** Arrays are constant pointers. You cannot do `arr = ptr` or `arr++`.
    *   **Dynamic Memory:** `new` allocates on the **Heap** (manual management). `delete` frees it. Failure to `delete` = **Memory Leak**.
    *   **Void Pointer:** Generic pointer. Cannot be dereferenced without casting.
*   *Exit Exam Tip:* Differentiate `int *const p` (constant pointer) vs `const int *p` (pointer to constant data). Read backwards from the variable name.

**6. Structures & File I/O**
*   *Core Competency:* Data aggregation and persistent storage.
*   *Summary:*
    *   **Structs:** Default access is public. Used to group heterogeneous data. Accessed via `.` (dot) for objects and `->` (arrow) for pointers.
    *   **File I/O:** `ifstream` (read), `ofstream` (write), `fstream` (both).
    *   **Modes:** `ios::app` (append), `ios::binary` (raw byte storage).
    *   **Random Access:** `seekg` (move input ptr), `seekp` (move output ptr). Arguments: offset and reference (beg, cur, end).
*   *Exit Exam Tip:* Binary files are faster/smaller but not human-readable. `write((char*)&obj, sizeof(obj))` is the standard binary write pattern.

---

### **Mock Exit Exam (Selected High-Yield Questions)**

1. **Scenario:** A developer writes the following code: `int x = 10; int *p = &x; *p = 20; cout << x;`. What is the output?
   * A. 10
   * B. 20
   * C. The address of x
   * D. Compilation Error

2. **Concept:** Which stage of the C++ compilation process handles the `#include <iostream>` directive?
   * A. Compiler
   * B. Linker
   * C. Preprocessor
   * D. Loader

3. **Code Trace:**
   ```cpp
   int a = 5, b = 10;
   if (a++ > 5 && b++ > 10) { ... }
   cout << a << " " << b;
   ```
   * A. 6 11
   * B. 6 10
   * C. 5 10
   * D. 5 11

4. **Scenario:** You need to store a list of 100 integers where the list size might grow to 1,000,000 at runtime. You mistakenly use a static array `int arr[1000000];` inside `main`. What is the likely risk?
   * A. Heap fragmentation
   * B. Stack Overflow
   * C. Memory Leak
   * D. Null Pointer Exception

5. **Memory:** What is the output of `sizeof(ptr)` where `ptr` is defined as `double *ptr;` on a 32-bit architecture?
   * A. 8 bytes
   * B. 4 bytes
   * C. 2 bytes
   * D. Depends on the value of the double

6. **Logic:** A `do...while` loop is guaranteed to execute the body at least:
   * A. 0 times
   * B. 1 time
   * C. 2 times
   * D. Infinite times

7. **Pointers:** Given `int arr[] = {10, 20, 30}; int *p = arr;`. What is the value of `*(p + 1)`?
   * A. 11
   * B. 20
   * C. 30
   * D. Address of 20

8. **Functions:** Which parameter passing mechanism should be used to pass a large `struct` (1MB size) to a function to avoid performance penalties, while ensuring the function cannot modify the original data?
   * A. Pass by Value
   * B. Pass by Reference
   * C. Pass by Pointer
   * D. Pass by Const Reference

9. **Syntax:** What is the correct syntax to allocate an array of 10 integers dynamically?
   * A. `int p = new int[10];`
   * B. `int *p = new int(10);`
   * C. `int *p = new int[10];`
   * D. `int *p = malloc(10);`

10. **File I/O:** Which stream class is used exclusively for writing to files?
    * A. `ifstream`
    * B. `ofstream`
    * C. `fstream`
    * D. `iostream`

11. **Recursion:** What causes a "Stack Overflow" error in a recursive function?
    * A. Using too many global variables
    * B. Missing or unreachable base case
    * C. Passing arguments by reference
    * D. Returning void

12. **Strings:** Given `char name[5] = "Hello";`. What is the issue with this declaration?
    * A. Syntax error
    * B. No issue, it works fine
    * C. Buffer overflow (no space for null terminator)
    * D. Arrays cannot be initialized with string literals

13. **Functions:** What happens to `static` local variables when a function returns?
    * A. They are destroyed
    * B. Their value is reset to zero
    * C. They retain their value for the next call
    * D. They become global variables

14. **Pointers:** What does `void *ptr` imply?
    * A. It points to nothing (NULL)
    * B. It is a pointer to a function returning void
    * C. It is a generic pointer that can hold the address of any data type
    * D. It is a syntax error

15. **Algorithms:** Which sorting algorithm works by repeatedly swapping adjacent elements if they are in the wrong order?
    * A. Selection Sort
    * B. Binary Sort
    * C. Bubble Sort
    * D. Merge Sort

16. **Architecture:** Where are Dynamic Memory allocations (via `new`) stored?
    * A. Stack
    * B. Heap
    * C. Data Segment
    * D. CPU Register

17. **File I/O:** You want to move the file read pointer to the beginning of a file. Which command is correct?
    * A. `file.seekp(0, ios::beg);`
    * B. `file.seekg(0, ios::beg);`
    * C. `file.move(0);`
    * D. `file.rewind();`

18. **Structs:** If you have `struct Student *sPtr;`, how do you access the member `age`?
    * A. `sPtr.age`
    * B. `sPtr->age`
    * C. `sPtr::age`
    * D. `*sPtr.age`

19. **Code Trace:**
    ```cpp
    int x = 5;
    cout << x++ << " " << ++x;
    ```
    *Note: Behavior can be compiler dependent regarding evaluation order, but assuming standard left-to-right processing of stream insertion:*
    * A. 5 7
    * B. 6 7
    * C. 5 6
    * D. 6 6

20. **Preprocessor:** What does `#define PI 3.14` do?
    * A. Declares a float variable PI
    * B. Declares a const float variable PI
    * C. Replaces the text "PI" with "3.14" before compilation
    * D. Allocates memory for 3.14

*(Note: To conserve space for the JSON output, 20 visual examples are shown here. The JSON below contains the full set of 100 questions covering the entirety of the provided content.)*

---
