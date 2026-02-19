### Data Structures and Algorithms - National Exit Exam Prep Materials
**Theme:** Programming & Algorithms (Blueprint Theme 2)

---

### **Strategic Summaries**

**Lecture 1: Introduction to Data Structures & Algorithm Analysis**
*   **Core Competency:** Ability to mathematically analyze code efficiency to choose the optimal solution for a specific problem context.
*   **Summary:**
    *   **ADT vs. Data Structure:** An ADT is the logical model (what it does, e.g., "Stack stores items LIFO"), while a Data Structure is the implementation (how it does it, e.g., "Array" or "Linked List").
    *   **Asymptotic Analysis:** We ignore constants and lower-order terms. Focus on the growth rate as $n \to \infty$.
    *   **Big O ($O$):** Upper bound (Worst Case). The standard guarantee that the algorithm won't take longer than this.
    *   **Big Omega ($\Omega$):** Lower bound (Best Case).
    *   **Theta ($\Theta$):** Tight bound (Exact growth rate).
    *   **Calculation Rules:**
        *   Sequential statements: Add complexities ($O(f(n)) + O(g(n))$).
        *   Loops: $O(iterations) \times O(body)$.
        *   Nested Loops: Multiply the counts ($O(n) \times O(n) = O(n^2)$).
*   **Exit Exam Tip:** If you see nested loops where the inner loop depends on $i$ (e.g., `for i=0 to n; for j=0 to i`), the complexity is still $O(n^2)$ because it's an arithmetic series sum ($n(n+1)/2$). Don't be fooled into thinking it's $O(n \log n)$.

**Lecture 2: Simple Sorting and Searching**
*   **Core Competency:** Understanding fundamental manipulation of arrays and trade-offs between simple and complex algorithms.
*   **Summary:**
    *   **Linear Search:** $O(n)$. Works on unsorted data.
    *   **Binary Search:** $O(\log n)$. **Requires sorted data.** Uses divide and conquer.
    *   **Bubble Sort:** Swaps adjacent elements. "Bubbles" largest to the top. Best case $O(n)$ (if flag used), Worst $O(n^2)$.
    *   **Selection Sort:** Finds minimum, swaps with current position. Always $O(n^2)$ (even if sorted). Minimizes swaps but maximizes comparisons.
    *   **Insertion Sort:** Builds sorted list one by one. Best for **small** or **nearly sorted** lists. Best case $O(n)$, Worst $O(n^2)$.
*   **Exit Exam Tip:** Memorize that Binary Search *only* works on sorted arrays. If a question asks for the best sort for a list that is "almost sorted," the answer is **Insertion Sort**.

**Lecture 3: Linked Lists**
*   **Core Competency:** Dynamic memory management and pointer manipulation.
*   **Summary:**
    *   **Vs. Arrays:** Arrays are static (fixed size) and contiguous (fast access $O(1)$). Linked Lists are dynamic and non-contiguous (slow access $O(n)$).
    *   **Singly Linked List:** Node contains `Data` and `*Next`. Traversal is one-way.
    *   **Doubly Linked List:** Node contains `*Prev`, `Data`, `*Next`. Easier deletion (don't need a separate pointer to the previous node) but higher memory overhead.
    *   **Insertion/Deletion:** $O(1)$ if you have the pointer to the location. $O(n)$ if you have to search for the location first.
    *   **Critical Code:** Always check for `NULL` (or `nullptr`) before accessing `->next` to avoid segmentation faults.
*   **Exit Exam Tip:** Draw the boxes and arrows! Many exam questions ask "What does this code do?" regarding `temp->next = head->next`. Visualizing the broken/reconnected links is the only way to be 100% sure.

**Lecture 4: Stacks and Queues**
*   **Core Competency:** Managing data flow and restricting access patterns (LIFO/FIFO).
*   **Summary:**
    *   **Stack:** LIFO (Last In, First Out). Operations: `Push`, `Pop`, `Peek`. Implemented via Array or Linked List. Used in **Recursion**, Function Calls, Expression Evaluation (Postfix).
    *   **Queue:** FIFO (First In, First Out). Operations: `Enqueue` (Rear), `Dequeue` (Front). Used in **Job Scheduling**, Printer Spools, BFS.
    *   **Circular Queue:** Solves the "false overflow" problem in array-based queues using modulo arithmetic: `(rear + 1) % size`.
    *   **Priority Queue:** Elements dequeued based on priority, not arrival time.
*   **Exit Exam Tip:** Know the applications. If a question mentions "Back button in a browser" or "Undo function," it's a **Stack**. If it mentions "CPU Scheduling" or "Printer," it's a **Queue**.

**Lecture 5: Trees**
*   **Core Competency:** Hierarchical data representation and optimized searching.
*   **Summary:**
    *   **Binary Search Tree (BST):** Left Child < Parent < Right Child.
    *   **Traversals:**
        *   *Inorder:* Left-Root-Right (Result is **Sorted** in ascending order).
        *   *Preorder:* Root-Left-Right (Good for copying trees).
        *   *Postorder:* Left-Right-Root (Good for deleting trees or postfix evaluation).
    *   **Complexity:** Search/Insert/Delete is $O(h)$ where $h$ is height.
        *   Balanced Tree: $O(\log n)$.
        *   Skewed Tree (Worst case): $O(n)$.
*   **Exit Exam Tip:** If asked to delete a node with two children in a BST, you replace it with either the **Inorder Predecessor** (max of left subtree) or **Inorder Successor** (min of right subtree).

**Lecture 6: Advanced Sorting**
*   **Core Competency:** High-efficiency algorithms ($O(n \log n)$) for large datasets.
*   **Summary:**
    *   **Shell Sort:** Optimized Insertion Sort using "gaps". Complexity depends on gap sequence ($O(n^{1.5})$).
    *   **Merge Sort:** Divide and Conquer. Splits list in half, sorts, merges. Always $O(n \log n)$. Stable. Uses extra space $O(n)$.
    *   **Quick Sort:** Divide and Conquer. Uses a **Pivot**. Partitioning places pivot in correct spot. Avg $O(n \log n)$, Worst $O(n^2)$ (if list already sorted and bad pivot). In-place (low memory).
    *   **Heap Sort:** Uses a Binary Heap (Priority Queue). Build Heap ($O(n)$), then delete max $n$ times ($O(n \log n)$).
*   **Exit Exam Tip:** Quick Sort is generally the fastest in practice (C++ `std::sort`), but has a bad worst-case. Merge Sort is preferred for Linked Lists or when stability is required.

---

### **Mock Exit Exam (N=100)**

**Section 1: Algorithm Analysis (Big O)**

1.  What is the time complexity of the following code snippet?
    ```cpp
    for(int i = 0; i < n; i++)
       for(int j = 0; j < i; j++)
          cout << i * j;
    ```
    *   A. $O(n)$
    *   B. $O(n \log n)$
    *   C. $O(n^2)$
    *   D. $O(1)$

2.  Which of the following growth rates represents the most efficient algorithm for very large inputs?
    *   A. $O(n \log n)$
    *   B. $O(n^2)$
    *   C. $O(n)$
    *   D. $O(\log n)$

3.  If an algorithm takes $T(n) = 3n^3 + 20n^2 + 5$ operations, what is its Big-O complexity?
    *   A. $O(n^2)$
    *   B. $O(n^3)$
    *   C. $O(n)$
    *   D. $O(3n^3)$

4.  The space complexity of a recursive function is determined primarily by:
    *   A. The number of variables in the function
    *   B. The maximum depth of the recursion stack
    *   C. The size of the input array
    *   D. The number of iterations in the loop

5.  Which notation represents the "tight bound" (both upper and lower) of an algorithm?
    *   A. Big-Oh ($O$)
    *   B. Big-Omega ($\Omega$)
    *   C. Theta ($\Theta$)
    *   D. Little-oh ($o$)

6.  What is the time complexity of accessing the $i$-th element in a standard array?
    *   A. $O(1)$
    *   B. $O(n)$
    *   C. $O(\log n)$
    *   D. $O(i)$

7.  A function `f(n)` is $O(g(n))$ if there exist positive constants $c$ and $k$ such that:
    *   A. $f(n) \ge c \cdot g(n)$ for all $n \ge k$
    *   B. $f(n) \le c \cdot g(n)$ for all $n \ge k$
    *   C. $f(n) = c \cdot g(n)$ for all $n \ge k$
    *   D. $f(n) > c \cdot g(n)$ for all $n < k$

8.  What is the complexity of the following loop?
    ```cpp
    int i = 1;
    while (i < n) {
        i = i * 2;
    }
    ```
    *   A. $O(n)$
    *   B. $O(n^2)$
    *   C. $O(\log n)$
    *   D. $O(1)$

9.  Which pair of complexities correctly describes the Average and Worst case for Linear Search?
    *   A. Avg: $O(1)$, Worst: $O(n)$
    *   B. Avg: $O(n)$, Worst: $O(n^2)$
    *   C. Avg: $O(n)$, Worst: $O(n)$
    *   D. Avg: $O(\log n)$, Worst: $O(n)$

10. If an algorithm processes an input of size $n=16$ in 4ms and size $n=32$ in 8ms, its complexity is likely:
    *   A. $O(1)$
    *   B. $O(\log n)$
    *   C. $O(n)$
    *   D. $O(n^2)$

11. Why do we usually focus on Worst Case analysis?
    *   A. It occurs most frequently.
    *   B. It provides a guarantee that the algorithm will never take longer than this limit.
    *   C. It is easiest to calculate.
    *   D. It represents the average user experience.

12. Arrange the following complexities from fastest to slowest: $O(n!)$, $O(n)$, $O(1)$, $O(n \log n)$.
    *   A. $O(1), O(n), O(n \log n), O(n!)$
    *   B. $O(1), O(n \log n), O(n), O(n!)$
    *   C. $O(n), O(1), O(n \log n), O(n!)$
    *   D. $O(1), O(n), O(n!), O(n \log n)$

13. The complexity $O(2^n)$ is typically associated with:
    *   A. Binary Search
    *   B. Merge Sort
    *   C. Naive Recursive Fibonacci
    *   D. Linear Search

14. What is the time complexity of the following code?
    ```cpp
    for(i=0; i<n; i++)
       func(i); // func takes O(1) time
    ```
    *   A. $O(1)$
    *   B. $O(n)$
    *   C. $O(n^2)$
    *   D. $O(\log n)$

15. "Little-o" notation $f(n) = o(g(n))$ implies that:
    *   A. $f(n)$ grows strictly slower than $g(n)$
    *   B. $f(n)$ grows strictly faster than $g(n)$
    *   C. $f(n)$ grows at the same rate as $g(n)$
    *   D. $f(n)$ is a tight bound of $g(n)$

**Section 2: Simple Sorting & Searching**

16. What is the main prerequisite for performing a Binary Search?
    *   A. The list must be implemented as a Linked List.
    *   B. The list must be small.
    *   C. The list must be sorted.
    *   D. The list must contain integers only.

17. Which sorting algorithm is known to be the most efficient for very small datasets (e.g., $n < 10$)?
    *   A. Merge Sort
    *   B. Quick Sort
    *   C. Insertion Sort
    *   D. Heap Sort

18. In the worst-case scenario, how many comparisons does Bubble Sort make?
    *   A. $n$
    *   B. $n^2$
    *   C. $n \log n$
    *   D. $n(n-1)/2$

19. Given the array `[5, 1, 4, 2, 8]`, what is the state of the array after the *first pass* of Bubble Sort?
    *   A. `[1, 5, 4, 2, 8]`
    *   B. `[1, 2, 4, 5, 8]`
    *   C. `[1, 5, 2, 4, 8]`
    *   D. `[1, 4, 2, 5, 8]`

20. Which simple sorting algorithm minimizes the number of data swaps (writes)?
    *   A. Bubble Sort
    *   B. Selection Sort
    *   C. Insertion Sort
    *   D. All are equal

21. What is the best-case time complexity of Insertion Sort?
    *   A. $O(n^2)$
    *   B. $O(n \log n)$
    *   C. $O(n)$ (when already sorted)
    *   D. $O(1)$

22. In Binary Search, if the target is larger than the middle element, the search continues in:
    *   A. The left sub-array
    *   B. The right sub-array
    *   C. Both sub-arrays
    *   D. The algorithm terminates

23. Which sorting algorithm mimics the way people sort playing cards in their hands?
    *   A. Selection Sort
    *   B. Bubble Sort
    *   C. Insertion Sort
    *   D. Merge Sort

24. A sentinel value is sometimes used in Linear Search to:
    *   A. Eliminate the check for the end of the array in the loop
    *   B. Sort the array
    *   C. Find the median value
    *   D. Decrease memory usage

25. Selection sort is considered:
    *   A. Stable and fast
    *   B. Unstable (usually) and slow ($O(n^2)$)
    *   C. Recursive
    *   D. Better than Quick Sort for large data

**Section 3: Linked Lists**

26. Which of the following is a disadvantage of a Singly Linked List compared to an Array?
    *   A. Fixed size
    *   B. Memory waste due to pointers
    *   C. Slow insertion at the beginning
    *   D. Cannot store integers

27. In a Singly Linked List, what does the pointer of the last node point to?
    *   A. The Head node
    *   B. The previous node
    *   C. NULL
    *   D. A random memory address

28. Given a pointer `p` to a node in a Singly Linked List, what is the statement to move the pointer to the next node?
    *   A. `p++`
    *   B. `p = p + 1`
    *   C. `p = p->next`
    *   D. `p->next = p`

29. To delete a node pointed to by `temp` from a doubly linked list, which step is NOT required?
    *   A. `temp->prev->next = temp->next`
    *   B. `temp->next->prev = temp->prev`
    *   C. `delete temp`
    *   D. Shift all subsequent elements up by one index

30. Which data structure is best for a system where you frequently need to insert/delete items from the middle of the list?
    *   A. Array
    *   B. Linked List
    *   C. Stack
    *   D. Queue

31. A "memory leak" in a Linked List implementation occurs when:
    *   A. You create a node but fail to delete it after removing it from the list
    *   B. The list is empty
    *   C. You use a `struct` instead of a `class`
    *   D. You set `head = NULL`

32. Which scenario requires a Doubly Linked List instead of a Singly Linked List?
    *   A. Implementing a Stack
    *   B. Backward navigation (Undo functionality)
    *   C. Printing the list
    *   D. Finding the max value

33. In a Circular Linked List:
    *   A. The last node points to NULL
    *   B. The last node points to the first node
    *   C. There are no pointers
    *   D. You cannot traverse it

34. What is the time complexity to insert a node at the **beginning** of a Singly Linked List (given the head pointer)?
    *   A. $O(1)$
    *   B. $O(n)$
    *   C. $O(\log n)$
    *   D. $O(n^2)$

35. Given the code: `temp->next = new_node; new_node->next = temp->next;` intended to insert `new_node` after `temp`. What is the error?
    *   A. No error.
    *   B. The link to the rest of the list is lost before connecting `new_node`.
    *   C. It creates a circular loop immediately.
    *   D. It deletes `temp`.

36. A self-referential structure is:
    *   A. A structure that contains a pointer to a structure of the same type
    *   B. A structure that contains an integer
    *   C. An array of structures
    *   D. A loop

37. If `head` is NULL, the Linked List is:
    *   A. Full
    *   B. Empty
    *   C. Corrupted
    *   D. Initialized to 0

38. To traverse a linked list to print all elements, the condition in the `while` loop should be:
    *   A. `while(curr->next != NULL)`
    *   B. `while(curr != NULL)`
    *   C. `while(curr == NULL)`
    *   D. `while(curr->data != 0)`

39. In a C++ struct for a Linked List node, the `next` pointer is usually of type:
    *   A. `int*`
    *   B. `void*`
    *   C. `Node`
    *   D. `Node*`

40. Accessing the $k$-th element in a Linked List takes:
    *   A. $O(1)$
    *   B. $O(k)$
    *   C. $O(\log k)$
    *   D. $O(n^2)$

41. Which operation is generally faster in a Linked List than in an Array?
    *   A. Random Access (e.g., get the 50th item)
    *   B. Insertion at the beginning
    *   C. Sorting
    *   D. Binary Search

42. What happens if you try to access `head->next` when `head` is NULL?
    *   A. Returns 0
    *   B. Returns garbage value
    *   C. Runtime Error (Segmentation Fault)
    *   D. Compiler Error

43. In a circular doubly linked list, the `prev` pointer of the `head` points to:
    *   A. NULL
    *   B. The `head` itself
    *   C. The last node (tail)
    *   D. The second node

44. Merging two sorted Linked Lists of size $m$ and $n$ into a new sorted list takes:
    *   A. $O(1)$
    *   B. $O(m \times n)$
    *   C. $O(m + n)$
    *   D. $O(\log n)$

45. To reverse a Singly Linked List, you need:
    *   A. 1 pointer
    *   B. 2 pointers (curr, next)
    *   C. 3 pointers (prev, curr, next)
    *   D. It cannot be done

**Section 4: Stacks and Queues**

46. A Stack follows which principle?
    *   A. FIFO
    *   B. LIFO
    *   C. LILO
    *   D. Random Access

47. Attempting to pop from an empty stack causes:
    *   A. Overflow
    *   B. Underflow
    *   C. Garbage Collection
    *   D. Compilation Error

48. Which data structure is implicitly used by the system during recursive function calls?
    *   A. Queue
    *   B. Tree
    *   C. Stack
    *   D. Graph

49. In an array-based implementation of a Queue, the condition `rear == MAX_SIZE - 1` indicates:
    *   A. The queue is empty
    *   B. The queue is definitely full (in a linear array)
    *   C. The element is at the front
    *   D. Underflow

50. The Circular Queue solves which problem of the Linear Array Queue?
    *   A. Slow access speed
    *   B. Complexity of code
    *   C. Unused memory slots at the beginning after dequeues (False Overflow)
    *   D. Cannot store negative numbers

51. To implement a Queue using Linked Lists, where is the most efficient place to Enqueue and Dequeue?
    *   A. Enqueue at Head, Dequeue at Head
    *   B. Enqueue at Tail, Dequeue at Tail
    *   C. Enqueue at Tail, Dequeue at Head
    *   D. Enqueue at Head, Dequeue at Tail

52. Evaluating the postfix expression `5 3 + 2 *` using a stack results in:
    *   A. 10
    *   B. 16
    *   C. 13
    *   D. 25

53. Which operation is NOT $O(1)$ for a Stack implemented with a Linked List (assuming a `top` pointer is kept)?
    *   A. Push
    *   B. Pop
    *   C. Peek (Top)
    *   D. Find Minimum Element

54. A Deque (Double Ended Queue) allows:
    *   A. Insertion/Deletion only at one end
    *   B. Insertion at both ends, Deletion at one end
    *   C. Insertion and Deletion at both ends
    *   D. Insertion in middle

55. In a Priority Queue, the Dequeue operation always removes:
    *   A. The oldest item
    *   B. The newest item
    *   C. The item with the highest priority
    *   D. A random item

56. Converting Infix notation `A + B` to Postfix results in:
    *   A. `+ A B`
    *   B. `A B +`
    *   C. `A + B`
    *   D. `+ B A`

57. The formula to calculate the next position in a Circular Queue of size $N$ is:
    *   A. `(pos + 1) * N`
    *   B. `pos + 1`
    *   C. `(pos + 1) % N`
    *   D. `pos % N`

58. Which scenario is a perfect use case for a Queue?
    *   A. Checking for balanced parentheses `((()))`
    *   B. Print Job Spooling (First come, First served)
    *   C. Reversing a string
    *   D. Depth First Search (DFS)

59. If `front == rear` in a standard Queue implementation (depending on specific logic), it usually means:
    *   A. The queue is full
    *   B. The queue is empty
    *   C. The queue has 1 element
    *   D. Error

60. To simulate a Queue using two Stacks, you need to:
    *   A. Push to Stack1, Pop from Stack1
    *   B. Push to Stack1, Pop from Stack2 (move elements S1->S2 if S2 empty)
    *   C. It is impossible
    *   D. Use recursion

**Section 5: Trees**

61. The maximum number of nodes in a binary tree of height $h$ is:
    *   A. $2h$
    *   B. $2^{h+1} - 1$
    *   C. $2^h$
    *   D. $h^2$

62. In a Binary Search Tree (BST), for every node $N$:
    *   A. Left child > $N$
    *   B. Right child < $N$
    *   C. Left child < $N$ < Right child
    *   D. Children are randomly arranged

63. Which traversal of a BST yields the values in ascending sorted order?
    *   A. Preorder
    *   B. Postorder
    *   C. Inorder
    *   D. Level-order

64. What is the time complexity to search in a *balanced* BST?
    *   A. $O(n)$
    *   B. $O(\log n)$
    *   C. $O(n \log n)$
    *   D. $O(1)$

65. A "Leaf" node in a tree is defined as:
    *   A. The top node
    *   B. A node with no children
    *   C. A node with 1 child
    *   D. A node with no parent

66. Preorder traversal follows the sequence:
    *   A. Left, Root, Right
    *   B. Root, Left, Right
    *   C. Left, Right, Root
    *   D. Right, Root, Left

67. If a BST becomes "skewed" (like a linked list), the worst-case search complexity becomes:
    *   A. $O(1)$
    *   B. $O(\log n)$
    *   C. $O(n)$
    *   D. $O(n^2)$

68. To delete a node with two children in a BST, you replace it with:
    *   A. Its left child
    *   B. Its right child
    *   C. Its Inorder Successor (or Predecessor)
    *   D. NULL

69. In a Max-Heap, the root node always contains:
    *   A. The smallest value
    *   B. The largest value
    *   C. The median value
    *   D. A random value

70. Which array index represents the Left Child of the node at index $i$ (1-based index)?
    *   A. $2i$
    *   B. $2i + 1$
    *   C. $i / 2$
    *   D. $i + 1$

71. A "Complete Binary Tree" requires that:
    *   A. Every node has 0 or 2 children
    *   B. All levels are full, except possibly the last, which is filled left-to-right
    *   C. All leaf nodes are at the same level
    *   D. It is a BST

72. Postorder traversal is useful for:
    *   A. Creating a copy of the tree
    *   B. Sorting the data
    *   C. Deleting the tree (delete children before parent)
    *   D. Searching

73. The "Height" of a tree is:
    *   A. The total number of nodes
    *   B. The number of edges on the longest path from root to leaf
    *   C. The number of leaves
    *   D. The number of internal nodes

74. A Full Binary Tree is one where:
    *   A. Every node has exactly 2 children
    *   B. Every node has 0 or 2 children
    *   C. The last level is full
    *   D. It is balanced

75. What is the result of Preorder traversal on the tree: Root=A, Left=B, Right=C?
    *   A. B A C
    *   B. A B C
    *   C. B C A
    *   D. C B A

76. In Heapsort, the first step is to:
    *   A. Sort the array
    *   B. Build a Heap (Heapify)
    *   C. Find the median
    *   D. Partition the array

77. An expression tree for `(A + B) * C` would have the root node:
    *   A. A
    *   B. B
    *   C. +
    *   D. *

78. Which of the following is NOT true about a BST?
    *   A. Duplicate keys are usually not allowed (or handled specifically)
    *   B. It can be implemented using pointers
    *   C. It guarantees $O(1)$ search time
    *   D. Its structure depends on the order of insertion

79. The depth of the root node is:
    *   A. 0
    *   B. 1
    *   C. Undefined
    *   D. Height of tree

80. A binary tree with $N$ nodes has exactly how many edges?
    *   A. $N$
    *   B. $N - 1$
    *   C. $N + 1$
    *   D. $2N$

**Section 6: Advanced Sorting & Searching**

81. Quick Sort uses which algorithmic strategy?
    *   A. Dynamic Programming
    *   B. Greedy Approach
    *   C. Divide and Conquer
    *   D. Backtracking

82. What is the average time complexity of Quick Sort?
    *   A. $O(n^2)$
    *   B. $O(n \log n)$
    *   C. $O(n)$
    *   D. $O(\log n)$

83. The worst-case complexity of Quick Sort occurs when:
    *   A. The input is random
    *   B. The input is already sorted (and pivot is first/last)
    *   C. The input contains all same values
    *   D. The list is small

84. Merge Sort requires $O(n)$ auxiliary space because:
    *   A. It needs a stack for recursion
    *   B. It needs a temporary array to merge sorted subarrays
    *   C. It uses a Linked List
    *   D. It stores the pivot

85. Which sorting algorithm is "Stable" (preserves order of equal elements)?
    *   A. Quick Sort
    *   B. Heap Sort
    *   C. Merge Sort
    *   D. Selection Sort

86. Shell Sort is an optimized version of:
    *   A. Bubble Sort
    *   B. Insertion Sort
    *   C. Selection Sort
    *   D. Merge Sort

87. In Quick Sort, the "Pivot" is:
    *   A. The smallest element
    *   B. The element used to partition the array
    *   C. The middle index
    *   D. The largest element

88. Heap Sort has a time complexity of:
    *   A. $O(n^2)$
    *   B. $O(n)$
    *   C. $O(n \log n)$ (Always)
    *   D. $O(n!)$

89. Hashing provides a search time complexity of (on average):
    *   A. $O(n)$
    *   B. $O(\log n)$
    *   C. $O(1)$
    *   D. $O(n^2)$

90. A collision in hashing occurs when:
    *   A. The hash table is full
    *   B. Two different keys map to the same index
    *   C. The key is null
    *   D. The function divides by zero

91. The "gap" sequence is a critical component of:
    *   A. Merge Sort
    *   B. Shell Sort
    *   C. Heap Sort
    *   D. Quick Sort

92. Which sorting algorithm is generally preferred for sorting Linked Lists?
    *   A. Quick Sort
    *   B. Merge Sort (due to no random access requirement)
    *   C. Heap Sort
    *   D. Shell Sort

93. The `sift down` or `adjust` operation in Heap Sort takes:
    *   A. $O(1)$
    *   B. $O(\log n)$
    *   C. $O(n)$
    *   D. $O(n \log n)$

94. If you need to sort 100GB of data with only 4GB of RAM, you would use:
    *   A. Quick Sort
    *   B. External Merge Sort
    *   C. Bubble Sort
    *   D. Insertion Sort

95. In the partition step of Quick Sort, elements smaller than the pivot are moved:
    *   A. To the right of the pivot
    *   B. To the left of the pivot
    *   C. To the end of the array
    *   D. Nowhere

96. Which algorithm transforms the array into a specific tree structure before sorting?
    *   A. Merge Sort
    *   B. Heap Sort
    *   C. Shell Sort
    *   D. Quick Sort

97. An advantage of Quick Sort over Merge Sort is:
    *   A. It is stable
    *   B. It is worst-case $O(n \log n)$
    *   C. It is in-place (requires minimal extra memory)
    *   D. It works well on Linked Lists

98. Binary Search is applied to `[10, 20, 30, 40, 50]`. Target=40. Elements compared are:
    *   A. 10, 20, 30, 40
    *   B. 30, 40
    *   C. 30, 50, 40
    *   D. 30, 10, 40

99. The "Divide and Conquer" strategy is used by:
    *   A. Bubble Sort & Selection Sort
    *   B. Merge Sort & Quick Sort
    *   C. Insertion Sort & Shell Sort
    *   D. Heap Sort

100. If `h(k) = k % 10` is the hash function, where is key 14 stored?
    *   A. Index 1
    *   B. Index 4
    *   C. Index 14
    *   D. Index 0

---

### **Answer Key**
1. C (Nested loops to n and i are $O(n^2)$)
2. D ($O(\log n)$ is the fastest growth rate listed)
3. B (Highest degree term dominates)
4. B (Recursion depth determines stack space)
5. C (Theta is tight bound)
6. A (Arrays have random access)
7. B (Big-O is upper bound)
8. C (Loop variable doubles: logarithmic)
9. C (Linear search is always $O(n)$ avg/worst)
10. C (Time doubles as n doubles: linear)
11. B (Guarantee of performance limits)
12. A (Correct order from fast to slow)
13. C (Recursive Fibonacci is exponential)
14. B (Loop runs n times)
15. A (Strictly slower growth)
16. C (Sorted data is mandatory)
17. C (Insertion sort is fast for tiny N)
18. B ($O(n^2)$ comparisons)
19. C (Largest element 8 bubbles to end)
20. B (Selection sort does Max N swaps)
21. C (Insertion sort on sorted list is $O(n)$)
22. B (Target > Mid, look right)
23. C (Insertion Sort)
24. A (Avoids boundary check every iteration)
25. B (Unstable, quadratic)
26. B (Pointer overhead)
27. C (NULL terminator)
28. C (p = p->next)
29. D (No shifting needed in LL)
30. B (LL allows $O(1)$ insert if ptr known)
31. A (Deleting node without freeing memory)
32. B (Needs `prev` pointer)
33. B (Tail points to Head)
34. A (Update head pointer only)
35. B (Must connect new_node to rest first)
36. A (Struct containing pointer to itself)
37. B (Empty list)
38. B (Check if node itself is valid)
39. D (Pointer to Node)
40. B (Must traverse k steps)
41. B (Insert at head is $O(1)$)
42. C (Segfault/Crash)
43. C (Head->prev points to Tail)
44. C (Traverse both lists once)
45. C (Prev, Curr, Next needed)
46. B (Last In First Out)
47. B (Underflow)
48. C (Call Stack)
49. B (Assuming linear array implementation)
50. C (Reuses empty front slots)
51. C (Enqueue Tail, Dequeue Head is efficient)
52. B ($5+3=8$, $8*2=16$)
53. D (Searching is linear)
54. C (Both ends)
55. C (Highest priority)
56. B (AB+)
57. C (Modulo operator)
58. B (Printer spool)
59. C (Or Empty depending on logic, usually 1 item or reset)
60. B (Standard 2-stack queue algo)
61. B ($2^{h+1}-1$)
62. C (BST property)
63. C (Inorder)
64. B ($O(\log n)$)
65. B (No children)
66. B (Root, Left, Right)
67. C ($O(n)$ like a list)
68. C (Min of right subtree)
69. B (Max value)
70. A ($2i$)
71. B (Filled left to right)
72. C (Delete children first)
73. B (Longest path edges)
74. B (0 or 2 children)
75. B (Root first)
76. B (Build Heap)
77. D (Multiplication is last operation)
78. C (BST is not $O(1)$)
79. A (Depth 0)
80. B ($N-1$ edges)
81. C (Divide & Conquer)
82. B ($O(n \log n)$)
83. B (Sorted input, bad pivot)
84. B (Auxiliary array)
85. C (Merge sort is stable)
86. B (Insertion sort with gaps)
87. B (Partition element)
88. C (Always $O(n \log n)$)
89. C ($O(1)$ average)
90. B (Two keys, one index)
91. B (Shell Sort)
92. B (Merge Sort)
93. B ($O(\log n)$ - height of tree)
94. B (External Merge Sort for disk)
95. B (Left of pivot)
96. B (Heap)
97. C (In-place)
98. B (Mid is 30, Right is 40)
99. B (Merge & Quick)
100. B ($14 \% 10 = 4$)
