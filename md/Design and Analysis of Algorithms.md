### Analysis of Algorithms - National Exit Exam Prep Materials
**Theme:** Programming & Algorithms (Specific Focus: Design & Analysis of Algorithms)

This material covers the core "Analysis of Algorithms" competency area of the MoE Harmonized Curriculum. The focus is on selecting the right algorithm for a specific problem (Greedy vs. DP vs. Backtracking) and understanding the computational cost.

---

### **Strategic Summaries**

**1. Graph Fundamentals & Traversals (DFS/BFS)**
*   **Core Competency:** Graph representation and traversing structures to find connectivity or paths.
*   **Summary:**
    *   **Structures:** Graphs consist of Vertices ($V$) and Edges ($E$). Can be Directed/Undirected, Weighted/Unweighted.
    *   **BFS (Breadth-First Search):** Uses a **Queue** (FIFO). Explores neighbors layer-by-layer. **Crucial:** Finds the Shortest Path in unweighted graphs. Time Complexity: $O(V+E)$.
    *   **DFS (Depth-First Search):** Uses a **Stack** (LIFO) or Recursion. Plunges deep into a branch before backtracking. Basis for topological sorting and cycle detection. Time Complexity: $O(V+E)$.
*   **Exit Exam Tip:** Remember the Data Structures! BFS = Queue, DFS = Stack. If the question asks for the "shortest path" in a maze/network with *equal* weights, the answer is BFS.

**2. Greedy Methods (Optimization)**
*   **Core Competency:** Solving optimization problems by making the locally optimal choice at each step to find the global optimum.
*   **Summary:**
    *   **Job Sequencing:** Orders jobs by profit within deadlines. Fills slots from the deadline backwards.
    *   **Optimal Merge Patterns:** Merges smallest files first to minimize total movement (Huffman coding logic).
    *   **MST (Minimum Spanning Tree):** Connects all nodes with minimum total weight, no cycles.
        *   *Prim's:* Node-based. Grows a single tree. Best for dense graphs.
        *   *Kruskal's:* Edge-based. Sorts edges, adds if no cycle. Best for sparse graphs.
    *   **Dijkstra:** Single Source Shortest Path. **limitation:** Fails with negative edge weights.
*   **Exit Exam Tip:** If a scenario mentions "Negative Edge Weights," **Dijkstra** is the wrong answer (use Bellman-Ford). If the problem allows "fractional" items (taking 50% of gold), it's Greedy. If items must be whole, it's Dynamic Programming.

**3. Dynamic Programming (DP)**
*   **Core Competency:** Solving complex problems by breaking them into overlapping subproblems and storing results (memoization/tabulation).
*   **Summary:**
    *   **Bellman-Ford:** Shortest path that *can* handle negative edges (unlike Dijkstra). Detects negative cycles. Complexity $O(V \times E)$.
    *   **0/1 Knapsack:** Items are "all or nothing." Uses a table $V[i, w]$.
    *   **Optimal Binary Search Tree (OBST):** Arranges keys based on search probability to minimize average search cost. Complexity $O(n^3)$.
    *   **Multistage Graphs:** Uses forward/backward reasoning to find the path with min cost.
*   **Exit Exam Tip:** Look for keywords "Overlapping Subproblems" or "Optimal Substructure." Differentiate 0/1 Knapsack (DP) from Fractional Knapsack (Greedy).

**4. Backtracking**
*   **Core Competency:** Solving constraint satisfaction problems by trying paths and "undoing" (backtracking) if they fail.
*   **Summary:**
    *   **Mechanism:** Depth-First Search on a State Space Tree.
    *   **N-Queens Problem:** Placing $N$ queens so none attack. Places Queen, checks safety; if unsafe, moves back.
    *   **Pruning:** Stopping a path early if constraints are violated.
*   **Exit Exam Tip:** Backtracking is for "Finding *a* valid solution" or "Finding *all* solutions" (Satisfaction), whereas Branch & Bound is for "Finding the *best* solution" (Optimization).

**5. Branch and Bound (TSP)**
*   **Core Competency:** Solving combinatorial optimization problems (like TSP) faster than brute force by pruning branches that cannot beat the current best solution.
*   **Summary:**
    *   **TSP (Traveling Salesman):** Visit every city once and return to start with min cost. NP-Hard.
    *   **Matrix Reduction Method:** Calculates a "Lower Bound" (Cost) for a node by reducing rows/cols (subtracting min values).
    *   **Strategy:** Explore the node with the lowest cost (Live Node). If a node's lower bound > current best solution, kill (prune) that node.
*   **Exit Exam Tip:** Understand "Reduced Matrix." The cost of a node = (Parent Cost) + (Edge Cost) + (Reduction Cost of new matrix).

---

### **Mock Exit Exam (N=100)**

**Section 1: Graphs & Traversals**
1. Which data structure is primarily used to implement Breadth-First Search (BFS)?
   * A. Stack
   * B. Queue
   * C. Priority Queue
   * D. Hash Map

2. In a Depth-First Search (DFS), when a vertex has no unvisited adjacent vertices, the algorithm performs which action?
   * A. Relaxation
   * B. Rotation
   * C. Backtracking
   * D. Pruning

3. Which algorithm guarantees the shortest path in an unweighted graph?
   * A. DFS
   * B. BFS
   * C. Prim's
   * D. Backtracking

4. A graph with $N$ vertices and $N-1$ edges that is connected and has no cycles is known as:
   * A. Strongly Connected Component
   * B. Tree
   * C. Complete Graph
   * D. Bipartite Graph

5. What is the time complexity of BFS on a graph represented by an Adjacency List?
   * A. $O(V)$
   * B. $O(E)$
   * C. $O(V + E)$
   * D. $O(V^2)$

6. If a graph contains a cycle, which traversal is most easily adapted to detect it during the process?
   * A. BFS
   * B. DFS
   * C. Level Order
   * D. Dijkstra

7. In the context of graph theory, the "degree" of a vertex in an undirected graph is:
   * A. The number of paths through it
   * B. The cost of edges connected to it
   * C. The number of edges touching it
   * D. The distance from the source

8. Which of the following is TRUE regarding adjacency matrices vs. adjacency lists?
   * A. Matrices save space for sparse graphs
   * B. Lists are faster for checking if edge $(u,v)$ exists
   * C. Lists save space for sparse graphs
   * D. Matrices are $O(V)$ space

9. What is the maximum number of edges in a directed graph with $V$ vertices (allowing self-loops)?
   * A. $V$
   * B. $V(V-1)/2$
   * C. $V^2$
   * D. $2V$

10. Which algorithm would you use to find the topological sort of a Directed Acyclic Graph (DAG)?
    * A. DFS
    * B. Prim's
    * C. Kruskal's
    * D. Bellman-Ford

**Section 2: Greedy Methods (MST, Dijkstra, Job Sequencing)**
11. Which property must a problem satisfy for the Greedy method to work?
    * A. Overlapping Subproblems
    * B. Local Optimum leads to Global Optimum
    * C. Recursive Backtracking
    * D. High Space Complexity

12. In the 0/1 Knapsack problem, why does the Greedy method (taking highest value/weight ratio) fail?
    * A. It takes too long to sort
    * B. It cannot split items, leaving empty space that could be better filled
    * C. It only works for negative weights
    * D. It violates the FIFO principle

13. Kruskal’s algorithm for Minimum Spanning Trees (MST) sorts edges by:
    * A. Decreasing weight
    * B. Increasing weight
    * C. Connection degree
    * D. Order of input

14. Prim’s algorithm uses which data structure to efficiently select the next minimum weight edge?
    * A. Stack
    * B. Queue
    * C. Priority Queue (Min-Heap)
    * D. Hash Table

15. What is the main limitation of Dijkstra’s Algorithm?
    * A. It is slower than Bellman-Ford
    * B. It cannot handle negative edge weights
    * C. It cannot handle cycles
    * D. It only works on trees

16. In Job Sequencing with Deadlines, if we have slots $[1, 2, 3, 4, 5]$, and a job has a deadline of 3, where do we attempt to place it first to maximize profit?
    * A. Slot 1
    * B. Slot 5
    * C. Slot 3 (latest possible)
    * D. Slot 2

17. Given three files with sizes 10, 20, and 30. Using Optimal Merge Patterns, what is the minimum cost to merge them?
    * A. 60
    * B. 90
    * C. 100
    * D. 50

18. Both Prim’s and Kruskal’s algorithms guarantee:
    * A. The shortest path between two specific nodes
    * B. A Minimum Spanning Tree (same total weight)
    * C. The exact same set of edges in the solution
    * D. A topological sort

19. In Dijkstra’s algorithm, if the distance to a node is updated (relaxed), what happens to its position in the priority queue?
    * A. It is removed
    * B. Its priority (key) is decreased
    * C. Its priority is increased
    * D. Nothing changes

20. Which algorithm is best suited for finding the MST of a dense graph (many edges)?
    * A. Kruskal’s
    * B. Prim’s
    * C. Boruvka’s
    * D. DFS

21. In the Huffman coding (similar to Optimal Merge Patterns), the items with the lowest frequencies are placed:
    * A. At the root of the tree
    * B. Near the root
    * C. At the deepest leaves
    * D. In the middle

22. A "Spanning Tree" of a connected graph with $V$ vertices must have exactly how many edges?
    * A. $V$
    * B. $V+1$
    * C. $V-1$
    * D. $V/2$

23. Which of the following is NOT an application of the Greedy approach?
    * A. 0/1 Knapsack
    * B. Fractional Knapsack
    * C. Huffman Coding
    * D. Prim's Algorithm

24. In Dijkstra’s algorithm, the distance to the source vertex is initialized to:
    * A. Infinity
    * B. 1
    * C. 0
    * D. -1

25. The complexity of Kruskal’s algorithm is dominated by:
    * A. BFS traversal
    * B. Sorting the edges
    * C. Initializing the array
    * D. Matrix multiplication

**Section 3: Dynamic Programming**
26. Dynamic Programming is distinct from Divide and Conquer because DP:
    * A. Uses recursion
    * B. Solves non-overlapping subproblems
    * C. Solves overlapping subproblems and uses memoization
    * D. Uses random sampling

27. The Bellman-Ford algorithm is used to find:
    * A. MST
    * B. Single-source shortest paths with potential negative weights
    * C. All-pairs shortest paths
    * D. Network Flow

28. If Bellman-Ford is run on a graph with $V$ vertices, how many iterations of edge relaxation are required?
    * A. $V$
    * B. $V-1$
    * C. $E$
    * D. $V^2$

29. If Bellman-Ford can still relax an edge after $V-1$ iterations, what does this indicate?
    * A. The graph is disconnected
    * B. The graph is a tree
    * C. The graph contains a negative weight cycle
    * D. The algorithm has converged

30. In the 0/1 Knapsack DP formula $V[i, w] = \max(V[i-1, w], \dots)$, what does the second term represent?
    * A. Excluding item $i$
    * B. Including item $i$ and adding its value to the remaining capacity
    * C. Taking a fraction of item $i$
    * D. Resetting the knapsack

31. What is the time complexity of the standard DP solution for the 0/1 Knapsack problem with $n$ items and capacity $W$?
    * A. $O(n)$
    * B. $O(nW)$
    * C. $O(2^n)$
    * D. $O(n \log n)$

32. Which problem is solved using the Principle of Optimality (Optimal Substructure)?
    * A. N-Queens
    * B. Matrix Chain Multiplication / OBST
    * C. DFS
    * D. Linear Search

33. In Multistage Graphs using DP, the "Backward Approach" calculates the cost starting from:
    * A. The source to the sink
    * B. The sink to the source
    * C. The middle layer
    * D. Random nodes

34. For an Optimal Binary Search Tree (OBST), if we have keys with associated search probabilities, we aim to minimize:
    * A. The height of the tree
    * B. The total number of nodes
    * C. The weighted average search cost
    * D. The worst-case search time

35. The recurrence relation for OBST cost $w(i, j)$ includes $p_k$ (successful search) and $q_k$ (unsuccessful search). $q_k$ represents:
    * A. Internal nodes
    * B. External (failure) nodes
    * C. The root node
    * D. Edges

36. In the Bellman-Ford example provided, initial distances to all nodes except source are set to:
    * A. 0
    * B. -1
    * C. Infinity
    * D. Their edge weights

37. Which logic is used to construct the solution in the Multistage Graph problem?
    * A. $Cost(i, j) = \min( c(j, l) + Cost(i+1, l) )$
    * B. $Cost(i, j) = c(j, l) - Cost(i, l)$
    * C. $Cost(i, j) = \max( c(j, l) )$
    * D. Greedy choice only

38. The "Principle of Optimality" states that:
    * A. A greedy choice always works
    * B. An optimal solution has optimal substructures
    * C. Backtracking is never needed
    * D. Sorting is required

39. In the 0/1 Knapsack table, if $w_i > w$ (item weight > current capacity), what is the value?
    * A. $0$
    * B. Infinity
    * C. $V[i-1, w]$ (Value without this item)
    * D. $V[i, w-1]$

40. How many times are edges relaxed in Bellman-Ford for a graph with 5 vertices?
    * A. 3
    * B. 4
    * C. 5
    * D. 10

**Section 4: Backtracking**
41. Backtracking is best described as:
    * A. Breadth-First Search on the state space tree
    * B. Depth-First Search on the state space tree
    * C. Random Walk
    * D. Linear Iteration

42. In the N-Queens problem, what represents a "constraint violation"?
    * A. Two queens on the same color
    * B. Two queens in the same row, column, or diagonal
    * C. A queen on the edge of the board
    * D. An empty row

43. In the 4-Queens problem, if we place Q1 at (0,0) and Q2 at (1,2), why can we NOT place Q3 at (2,0)?
    * A. Row constraint
    * B. Column constraint (Q1 is at column 0)
    * C. Diagonal constraint
    * D. Board is full

44. When a Backtracking algorithm hits a dead end, it:
    * A. Terminates immediately
    * B. Returns "No Solution"
    * C. Undoes the last step (backtracks) and tries the next option
    * D. Restarts from the beginning

45. The "State Space Tree" in backtracking represents:
    * A. The physical graph
    * B. All possible configurations of the problem variables
    * C. The spanning tree of the graph
    * D. The recursion stack

46. Which of the following is a classic Backtracking problem?
    * A. Merge Sort
    * B. Binary Search
    * C. Hamiltonian Cycle / Graph Coloring
    * D. Prim's Algorithm

47. In the N-Queens algorithm, if we successfully place a queen in row $i$, what is the next step?
    * A. Print the board
    * B. Move to row $i+1$
    * C. Move to row $i-1$
    * D. Exit

48. What is the worst-case time complexity of the N-Queens problem?
    * A. $O(N)$
    * B. $O(N^2)$
    * C. $O(N!)$ (Exponential)
    * D. $O(\log N)$

49. Pruning in backtracking refers to:
    * A. Cutting edges in the graph
    * B. Stopping the search in a subtree that cannot yield a valid solution
    * C. Reducing the memory usage
    * D. Removing the root node

50. If no solution is found after exploring the entire State Space Tree, the problem is:
    * A. Infeasible / No Solution exists
    * B. Poorly defined
    * C. Solvable only by Greedy
    * D. Infinite

**Section 5: Branch and Bound (TSP)**
51. Branch and Bound is primarily used for:
    * A. Sorting problems
    * B. Constraint Satisfaction problems
    * C. Optimization problems (Min/Max)
    * D. String matching

52. How does Branch and Bound differ from Backtracking?
    * A. B&B uses BFS or Best-First Search; Backtracking uses DFS
    * B. B&B is slower
    * C. B&B cannot handle optimization
    * D. There is no difference

53. In the TSP Matrix Reduction method, a "Reduced Matrix" must have:
    * A. All zeros
    * B. At least one zero in every row and column
    * C. Only negative numbers
    * D. Ones in the diagonal

54. The "Cost" of a node in the TSP State Space Tree includes:
    * A. Only the edge weight
    * B. Cost of parent + Edge weight + Reduction cost of the new matrix
    * C. Only the reduction cost
    * D. Distance from source

55. In TSP Branch and Bound, if a node's lower bound cost is 35, and we have already found a full tour with cost 30, what do we do with that node?
    * A. Explore it further
    * B. Prune (Kill) it
    * C. Make it the new root
    * D. Subtract 5 from it

56. The Traveling Salesman Problem is classified as:
    * A. P
    * B. NP-Hard
    * C. Linear
    * D. Constant time

57. In the context of TSP, what is a "Tour"?
    * A. A path visiting some cities
    * B. A path visiting every city exactly once and returning to start
    * C. A path visiting every edge
    * D. The shortest edge

58. "Row Reduction" in TSP involves:
    * A. Subtracting the row minimum from every element in that row
    * B. Dividing by the row average
    * C. Setting the row to zero
    * D. Adding the row maximum

59. When moving from City $i$ to City $j$ in the Matrix Method, we set $M[j][i] = \infty$. Why?
    * A. To increase the cost
    * B. To prevent going immediately back from $j$ to $i$ (prevent 2-node cycle)
    * C. To mark it as visited
    * D. It is a mistake

60. The root node of the TSP State Space Tree represents:
    * A. City 1
    * B. The theoretical lower bound cost of *any* tour
    * C. The maximum possible cost
    * D. An empty matrix

**Section 6: Algorithm Design & Analysis Mix**
61. Which notation represents the strict upper bound of an algorithm?
    * A. Omega ($\Omega$)
    * B. Theta ($\Theta$)
    * C. Big O ($O$)
    * D. Little o ($o$)

62. Binary Search can only be applied to:
    * A. Linked Lists
    * B. Unsorted Arrays
    * C. Sorted Arrays
    * D. Graphs

63. The recurrence relation $T(n) = 2T(n/2) + n$ describes which algorithm?
    * A. Quick Sort (Best Case) / Merge Sort
    * B. Binary Search
    * C. Bubble Sort
    * D. Tower of Hanoi

64. Which algorithm design technique does Merge Sort use?
    * A. Greedy
    * B. Dynamic Programming
    * C. Divide and Conquer
    * D. Backtracking

65. What is the worst-case complexity of Quick Sort?
    * A. $O(n \log n)$
    * B. $O(n)$
    * C. $O(n^2)$
    * D. $O(\log n)$

66. "Memoization" is a technique used in:
    * A. Top-Down Dynamic Programming
    * B. Bottom-Up Dynamic Programming
    * C. Greedy Algorithms
    * D. Divide and Conquer

67. Dijkstra's Algorithm is conceptually similar to which MST algorithm?
    * A. Kruskal's
    * B. Prim's
    * C. Bellman-Ford
    * D. Floyd-Warshall

68. In a weighted graph, if all weights are equal, Dijkstra's algorithm behaves like:
    * A. DFS
    * B. BFS
    * C. Binary Search
    * D. Kruskal's

69. Which data structure is used to check for cycles in Kruskal's algorithm efficiently?
    * A. Stack
    * B. Queue
    * C. Union-Find (Disjoint Set)
    * D. Linked List

70. The "Feasible Solution" in an optimization problem:
    * A. Maximizes the profit
    * B. Satisfies all constraints
    * C. Is the absolute best solution
    * D. Uses the least memory

71. In Job Sequencing, if a job is scheduled, it yields a profit $P$. If not, the profit is:
    * A. $-P$
    * B. $0$
    * C. $P/2$
    * D. Infinity

72. Fractional Knapsack is solvable by Greedy, while 0/1 Knapsack requires DP. This is because:
    * A. Fractional has optimal substructure
    * B. Greedy choice property holds for Fractional but not 0/1
    * C. 0/1 is easier
    * D. Fractional deals with integers

73. The "State" in DP refers to:
    * A. The geographical location
    * B. The collection of parameters that uniquely identify a subproblem
    * C. The memory address
    * D. The output value

74. If the adjacency matrix of a graph is symmetric, the graph is:
    * A. Directed
    * B. Undirected
    * C. Weighted
    * D. A Tree

75. An articulation point in a graph is a vertex that:
    * A. Connects to the most edges
    * B. If removed, increases the number of connected components
    * C. Is the starting node of BFS
    * D. Has a degree of 1

76. Huffman coding constructs a tree to minimize:
    * A. Weighted External Path Length
    * B. Tree Height
    * C. Number of Nodes
    * D. Maximum Degree

77. The complexity of the naive recursive solution for Fibonacci (without DP) is:
    * A. Linear
    * B. Polynomial
    * C. Exponential
    * D. Logarithmic

78. Which traversal explores the graph "layer by layer"?
    * A. DFS
    * B. BFS
    * C. In-order
    * D. Post-order

79. A Hamiltonian Cycle is a cycle that visits every:
    * A. Edge exactly once
    * B. Vertex exactly once
    * C. Vertex at least once
    * D. Edge at least once

80. An Eulerian Path visits every:
    * A. Edge exactly once
    * B. Vertex exactly once
    * C. Face
    * D. Cycle

81. In the TSP Branch and Bound example, why do we calculate a "Lower Bound"?
    * A. To find the exact cost immediately
    * B. To estimate the minimum possible cost of a path through this node
    * C. To ensure the path is valid
    * D. To find the longest path

82. The complexity of Floyd-Warshall (All-Pairs Shortest Path) is:
    * A. $O(V^2)$
    * B. $O(V^3)$
    * C. $O(E \log V)$
    * D. $O(V+E)$

83. Which of these is NOT a step in solving N-Queens?
    * A. Place Queen
    * B. Check Safety
    * C. Sort the board
    * D. Backtrack

84. In Optimal Merge Patterns, the merge tree is always a:
    * A. Binary Search Tree
    * B. Full Binary Tree
    * C. AVL Tree
    * D. B-Tree

85. The "Live Node" in Branch and Bound refers to:
    * A. A node that has been killed
    * B. A node that has been generated but not yet explored
    * C. The root node
    * D. The solution node

86. Bellman-Ford can detect negative cycles because:
    * A. The stack overflows
    * B. Distance values keep changing after $V-1$ iterations
    * C. It uses a queue
    * D. It throws an exception

87. Which of the following graphs has NO cycles?
    * A. Complete Graph $K_3$
    * B. Tree
    * C. Mesh
    * D. Ring

88. If $V[i, w] = V[i-1, w]$ in the Knapsack table, it means:
    * A. The item was included
    * B. The item was excluded (not picked)
    * C. The capacity was full
    * D. The item had 0 value

89. A "Source" in a Directed Graph is a vertex with:
    * A. In-degree 0
    * B. Out-degree 0
    * C. Degree 0
    * D. Max degree

90. The space complexity of the standard Adjacency Matrix is:
    * A. $O(V)$
    * B. $O(V^2)$
    * C. $O(E)$
    * D. $O(1)$

91. Which algorithm is most sensitive to the initial order of edges if not implemented with a specific data structure?
    * A. Dijkstra
    * B. Bellman-Ford
    * C. Simple Greedy Job Sequencing
    * D. Binary Search

92. In a dense graph where $E \approx V^2$, which MST algorithm is generally preferred?
    * A. Prim's
    * B. Kruskal's
    * C. DFS
    * D. BFS

93. The "Triangle Inequality" in graphs states:
    * A. $dist(u, v) \le dist(u, x) + dist(x, v)$
    * B. $dist(u, v) \ge dist(u, x) + dist(x, v)$
    * C. All triangles have 180 degrees
    * D. The shortest path is always a straight line

94. What is the value of the "Root" in the State Space Tree for the 4-Queens problem initially?
    * A. (0,0)
    * B. Empty Board
    * C. (4,4)
    * D. Queen 1

95. If a problem is "NP-Complete", it implies:
    * A. It can be solved in polynomial time
    * B. It cannot be solved at all
    * C. If a polynomial solution exists for one NP-Complete problem, it exists for all
    * D. It is easy to solve

96. Which step is unique to Branch and Bound compared to standard BFS?
    * A. Using a Queue
    * B. Calculating a Cost/Bound to decide whether to enqueue children
    * C. Visiting every node
    * D. Storing visited nodes

97. In the context of the provided "Job Sequencing" slide, sorting jobs by profit is a:
    * A. Dynamic Programming step
    * B. Greedy Heuristic
    * C. Backtracking step
    * D. Divide and Conquer step

98. The "Relaxation" step $d[v] = \min(d[v], d[u] + w(u,v))$ is central to:
    * A. Prim's and Kruskal's
    * B. DFS and BFS
    * C. Dijkstra and Bellman-Ford
    * D. Sorting algorithms

99. In an unweighted graph, the shortest path from $S$ to $D$ is simply:
    * A. The number of edges in the path
    * B. The sum of edge weights
    * C. The number of nodes minus 1
    * D. The degree of $S$

100. Why do we not use Brute Force for TSP?
    * A. It is inaccurate
    * B. It misses the optimal path
    * C. Time complexity is $O(N!)$, which is computationally infeasible for large $N$
    * D. It requires too much memory

---

### **Answer Key**
1. B - Queue
2. C - Backtracking
3. B - BFS
4. B - Tree
5. C - O(V+E)
6. B - DFS (Back-edges)
7. C - Number of edges
8. C - Lists save space
9. C - V^2
10. A - DFS
11. B - Local/Global Optimum
12. B - Empty space
13. B - Increasing weight
14. C - Priority Queue
15. B - Negative weights
16. C - Latest possible
17. B - 90
18. B - MST
19. B - Priority decreased
20. B - Prim's
21. C - Deepest leaves
22. C - V-1
23. A - 0/1 Knapsack
24. C - 0
25. B - Sorting edges
26. C - Overlapping subproblems
27. B - Negative weights
28. B - V-1
29. C - Negative cycle
30. A - Excluding item i
31. B - O(nW)
32. B - Matrix Chain / OBST
33. B - Sink to source
34. C - Weighted avg cost
35. B - Failure nodes
36. C - Infinity
37. A - Min cost formula
38. B - Optimal substructures
39. C - Value w/o item
40. B - 4 (V-1)
41. B - DFS on state space
42. B - Attack constraint
43. B - Col constraint
44. C - Undoes/Backtracks
45. B - Configurations
46. C - Hamiltonian/Coloring
47. B - Row i+1
48. C - Exponential
49. B - Stopping search
50. A - Infeasible
51. C - Optimization
52. A - BFS vs DFS
53. B - Zero in row/col
54. B - Parent+Edge+Reduct
55. B - Prune
56. B - NP-Hard
57. B - Visit all once + return
58. A - Subtract min
59. B - Prevent 2-node cycle
60. B - Lower bound cost
61. C - Big O
62. C - Sorted Arrays
63. A - Merge Sort
64. C - Divide & Conquer
65. C - O(n^2)
66. A - Top-Down DP
67. B - Prim's
68. B - BFS
69. C - Union-Find
70. B - Satisfies constraints
71. B - 0
72. B - Greedy property
73. B - Unique parameters
74. B - Undirected
75. B - Increases components
76. A - Weighted Ext Path
77. C - Exponential
78. B - BFS
79. B - Vertex
80. A - Edge
81. B - Estimate min cost
82. B - O(V^3)
83. C - Sort board
84. B - Full Binary Tree
85. B - Generated not explored
86. B - Changes after limit
87. B - Tree
88. B - Item excluded
89. A - In-degree 0
90. B - O(V^2)
91. C - Simple Greedy
92. A - Prim's
93. A - Inequality
94. B - Empty Board
95. C - Polynomial mapping
96. B - Cost/Bound
97. B - Greedy Heuristic
98. C - Shortest Path algos
99. A - Number of edges
100. C - O(N!)
