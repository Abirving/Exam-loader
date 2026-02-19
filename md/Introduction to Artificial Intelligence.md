### Introduction to Artificial Intelligence - National Exit Exam Prep Materials
**Theme:** Intelligent Systems

---

### **Strategic Summaries**

**Chapter 1: Introduction to AI**
*   **Core Competency:** Understanding the goals of AI and distinguishing between acting humanly (Turing Test) vs. acting rationally.
*   **Summary:** AI is the simulation of human intelligence processes by machines. The MoE curriculum emphasizes the **Rational Agent** approach (acting to achieve the best outcome) over the Turing Test approach (acting indistinguishably from a human).
    *   *Types of AI:* **ANI** (Narrow - current tech, specific tasks), **AGI** (General - human level), **ASI** (Super - surpasses human).
    *   *Functionality:* **Reactive** (No memory, e.g., Deep Blue), **Limited Memory** (Self-driving cars), **Theory of Mind** (Understand emotions - Future), **Self-Aware** (Consciousness - Future).
*   **Exit Exam Tip:** Do not confuse "General AI" with "Strong AI." For the exam, focus on **Rationality** as the gold standard for modern AI engineering. Remember that the Turing Test checks for *behavior*, not internal cognitive processes.

**Chapter 2: Intelligent Agents**
*   **Core Competency:** Designing agents based on their environment and task.
*   **Summary:** An agent perceives via **Sensors** and acts via **Actuators**.
    *   **PEAS Model:** Performance, Environment, Actuators, Sensors. You must be able to define these for any given system (e.g., Taxi, Medical Diagonosis).
    *   **Environment Properties:** Fully vs. Partially Observable, Deterministic vs. Stochastic (randomness), Static vs. Dynamic, Discrete vs. Continuous.
    *   **Agent Architectures:**
        1.  *Simple Reflex:* Condition-Action rules only (No history). Fails in partially observable environments.
        2.  *Model-Based:* Keeps internal state (history) to handle partial observability.
        3.  *Goal-Based:* Search/Planning to achieve a specific state.
        4.  *Utility-Based:* Maximizes "happiness" or efficiency (not just reaching the goal, but reaching it cheaply/safely).
        5.  *Learning:* Improves performance over time.
*   **Exit Exam Tip:** If a question asks about an agent driving on a busy highway, identify the environment as **Stochastic** (traffic is random), **Dynamic** (changes while thinking), and **Continuous**. If the agent needs to check "fuel history," it is **Model-Based**.

**Chapter 3: Searching and Planning**
*   **Core Competency:** Selecting the correct algorithm based on Time/Space complexity and Optimality.
*   **Summary:**
    *   *Uninformed (Blind) Search:* No knowledge of the goal distance.
        *   **BFS:** Level-by-level. **Complete** & **Optimal** (if step cost is 1). High Memory ($O(b^d)$).
        *   **DFS:** Deepest node first. Low Memory ($O(bm)$). **Not Complete** (can get stuck in loops), **Not Optimal**.
        *   **IDS (Iterative Deepening):** Combines BFS's completeness with DFS's memory efficiency.
    *   *Informed (Heuristic) Search:* Uses $h(n)$ (estimated cost to goal).
        *   **Greedy Best-First:** Minimizes $h(n)$. Fast but not optimal.
        *   **A* Search:** Minimizes $f(n) = g(n) + h(n)$. **Complete and Optimal** if $h(n)$ is *admissible* (never overestimates).
*   **Exit Exam Tip:** Memorize the complexities. If memory is the constraint, choose **DFS** or **IDS**. If the shortest path is required, choose **BFS** or **A***. Know that $h(n)$ must never overestimate the cost for A* to be optimal.

**Chapter 4: Knowledge Representation & Reasoning**
*   **Core Competency:** Translating real-world facts into Logic (Propositional & FOL) and inferring new truths.
*   **Summary:**
    *   *Propositional Logic:* Facts are True/False ($P \to Q$). Lacks variables.
    *   *First-Order Logic (FOL):* Adds Objects, Relations, and Quantifiers ($\forall$ - For All, $\exists$ - Exists).
    *   *Inference Rules:*
        *   **Modus Ponens:** If $P \to Q$ and $P$ is true, then $Q$ is true.
        *   **Modus Tollens:** If $P \to Q$ and $\neg Q$ is true, then $\neg P$ is true.
        *   **Resolution:** Used for proof by contradiction.
*   **Exit Exam Tip:** Practice converting sentences like "All students study" to $\forall x (Student(x) \to Study(x))$. Watch out for the difference between **Implication** ($P \to Q$) and **Biconditional** ($P \iff Q$).

**Chapter 5: Machine Learning Basics**
*   **Core Competency:** Distinguishing between learning paradigms and applying specific algorithms.
*   **Summary:**
    *   **Supervised:** Labeled data (Input X + Output Y).
        *   *Classification:* Discrete output (Cat/Dog). Algo: K-NN, Decision Trees.
        *   *Regression:* Continuous output (Price, Temp). Algo: Linear Regression.
    *   **Unsupervised:** Unlabeled data (Input X only). Finds patterns.
        *   *Clustering:* Grouping similar items. Algo: K-Means.
    *   **Reinforcement Learning:** Agent learns via Reward/Punishment. No dataset, just interaction.
*   **Exit Exam Tip:** For K-NN, know that small $K$ = noise sensitive, large $K$ = smooth boundaries. For Regression, know it predicts numbers. If the scenario involves "grouping customers by purchasing behavior without prior labels," it is **Clustering** (Unsupervised).

**Chapter 6: NLP**
*   **Core Competency:** Understanding the pipeline of processing human language.
*   **Summary:**
    1.  *Lexical:* Tokenization (breaking text into words).
    2.  *Syntactic:* Parsing/Grammar checking.
    3.  *Semantic:* Meaning of words/sentences.
    4.  *Pragmatic:* Context and intent.
*   **Exit Exam Tip:** Know that **Stemming** chops off words (fishing -> fish), while **Lemmatization** uses a dictionary to find the root (better but slower).

---

### **Mock Exit Exam (N=100)**

**Section 1: Intro & Agents**
1.  An autonomous taxi is designed to drive safely and minimize fuel consumption. Which type of agent architecture is most appropriate if the taxi must maintain an internal history of the traffic conditions it passed 5 minutes ago?
    *   A. Simple Reflex Agent
    *   B. Model-Based Reflex Agent
    *   C. Goal-Based Agent
    *   D. Passive Agent
2.  In the context of the PEAS description for an "Automated Medical Diagnosis System," which of the following represents the **Environment**?
    *   A. Display screen, alerts
    *   B. Patient, Hospital staff, Database
    *   C. Keyboard entry of symptoms
    *   D. Maximizing healthy patients
3.  A chess-playing AI operates in an environment that is:
    *   A. Stochastic, Dynamic, Continuous
    *   B. Deterministic, Static, Discrete
    *   C. Partially Observable, Strategic, Sequential
    *   D. Dynamic, Single-agent, Episodic
4.  According to the MoE curriculum, the "Rational Agent" approach to AI focuses on:
    *   A. Thinking exactly like a human brain
    *   B. Acting in a way that maximizes the expected performance measure
    *   C. Passing the Turing Test
    *   D. Simulating consciousness
5.  Which agent type uses a "utility function" to make decisions?
    *   A. An agent that only knows the goal state
    *   B. An agent that compares different ways to reach the goal to find the best one
    *   C. An agent that reacts immediately to percepts
    *   D. An agent that uses condition-action rules
6.  An environment where the next state is completely determined by the current state and the action executed by the agent is called:
    *   A. Stochastic
    *   B. Deterministic
    *   C. Episodic
    *   D. Uncertain
7.  In the Turing Test, a computer passes if:
    *   A. It calculates math faster than a human
    *   B. It acts rationally in a maze
    *   C. An interrogator cannot distinguish it from a human based on text responses
    *   D. It can recognize images better than a human
8.  Which component of a learning agent is responsible for making improvements?
    *   A. The Critic
    *   B. The Performance Element
    *   C. The Learning Element
    *   D. The Actuator
9.  A "Simple Reflex Agent" operates based on:
    *   A. Current percepts only, ignoring history
    *   B. A complex plan of future actions
    *   C. A utility function
    *   D. Probability theory
10. In a **Partially Observable** environment:
    *   A. The agent has access to the complete state of the world
    *   B. Sensors detect all relevant aspects of the environment
    *   C. The agent must maintain an internal state to track the world
    *   D. The environment never changes
11. Which of the following is NOT a property of a "Task Environment"?
    *   A. Observable
    *   B. Deterministic
    *   C. Programmable
    *   D. Episodic
12. An agent that cleans a room (Vacuum World) essentially solves a problem using:
    *   A. Natural Language Processing
    *   B. Sequence of actions (Search/Planning)
    *   C. Computer Vision
    *   D. Unsupervised Clustering
13. If an agent's current action does not affect future decisions (like classifying an image), the environment is:
    *   A. Sequential
    *   B. Episodic
    *   C. Dynamic
    *   D. Continuous
14. Self-driving cars operate in which type of environment?
    *   A. Discrete and Static
    *   B. Continuous and Dynamic
    *   C. Fully Observable and Deterministic
    *   D. Episodic and Known
15. The "Critic" in a Learning Agent:
    *   A. Generates new problems
    *   B. Selects external actions
    *   C. Provides feedback on how the agent is doing against a standard
    *   D. Executes the physical movement

**Section 2: Search & Planning**
16. In a search tree, the set of all leaf nodes available for expansion is called:
    *   A. The Root
    *   B. The Fringe (or Frontier)
    *   C. The Path
    *   D. The Solution
17. Which uninformed search algorithm uses a **LIFO (Last In, First Out)** data structure (Stack)?
    *   A. Breadth-First Search (BFS)
    *   B. Depth-First Search (DFS)
    *   C. Uniform Cost Search
    *   D. Bidirectional Search
18. You have limited memory (RAM) available. Which search strategy is best?
    *   A. BFS
    *   B. A*
    *   C. DFS
    *   D. Bidirectional Search
19. BFS is guaranteed to be **Optimal** if:
    *   A. The branching factor is infinite
    *   B. All step costs are equal (e.g., 1)
    *   C. The heuristic is admissible
    *   D. The graph has loops
20. The time complexity of Breadth-First Search with branching factor $b$ and depth $d$ is:
    *   A. $O(b \times d)$
    *   B. $O(b^d)$
    *   C. $O(d^b)$
    *   D. $O(b)$
21. Which search algorithm combines the space efficiency of DFS with the completeness of BFS?
    *   A. A* Search
    *   B. Iterative Deepening Search (IDS)
    *   C. Greedy Best-First Search
    *   D. Uniform Cost Search
22. In A* search, the function $f(n)$ is defined as:
    *   A. $f(n) = h(n)$
    *   B. $f(n) = g(n)$
    *   C. $f(n) = g(n) + h(n)$
    *   D. $f(n) = g(n) - h(n)$
23. For A* to be optimal, the heuristic $h(n)$ must be **admissible**. This means:
    *   A. $h(n)$ must always overestimate the cost to the goal
    *   B. $h(n)$ must never overestimate the cost to the goal
    *   C. $h(n)$ must equal $g(n)$
    *   D. $h(n)$ must be zero
24. In the 8-puzzle problem, which is a valid heuristic?
    *   A. The number of moves made so far
    *   B. The number of misplaced tiles (Hamming distance)
    *   C. The square of the number of tiles
    *   D. The timestamp of the move
25. Greedy Best-First search expands the node that:
    *   A. Has the lowest path cost $g(n)$
    *   B. Has the lowest estimated cost to goal $h(n)$
    *   C. Is deepest in the tree
    *   D. Has the highest utility
26. If $h(n) = 0$ for all nodes, A* search behaves exactly like:
    *   A. DFS
    *   B. Uniform Cost Search (or BFS if costs are equal)
    *   C. Greedy Search
    *   D. Random Search
27. Which algorithm is prone to getting stuck in infinite loops in a cyclic graph if not implemented with a "visited" list?
    *   A. DFS
    *   B. BFS
    *   C. A*
    *   D. Uniform Cost
28. In the "Missionaries and Cannibals" problem, the state space is represented by:
    *   A. A genetic algorithm
    *   B. (M, C, B) tuples representing numbers on one bank
    *   C. A semantic network
    *   D. Continuous variables
29. Local search algorithms like **Hill Climbing**:
    *   A. Keep track of the entire search history
    *   B. Use very little memory and only look at immediate neighbors
    *   C. Guarantee finding the global maximum
    *   D. Use a FIFO queue
30. What is the main problem with simple Hill Climbing?
    *   A. It uses too much memory
    *   B. It gets stuck at Local Maxima
    *   C. It is too slow
    *   D. It requires a heuristic
31. In a "Bidirectional Search", the algorithm stops when:
    *   A. The forward search reaches the goal
    *   B. The backward search reaches the start
    *   C. The two search frontiers intersect
    *   D. Memory runs out
32. Which search algorithm is used in GPS navigation to find the shortest route?
    *   A. DFS
    *   B. A* (or Dijkstra variant)
    *   C. Random Walk
    *   D. Depth Limited Search
33. If step costs are non-uniform (e.g., travel distances between cities), which uninformed search is optimal?
    *   A. BFS
    *   B. Uniform Cost Search
    *   C. DFS
    *   D. IDS
34. The "Manhattan Distance" is a heuristic often used in:
    *   A. Grid-based problems (like 8-puzzle)
    *   B. Chess
    *   C. Voice Recognition
    *   D. Medical Diagnosis
35. What does a "Completeness" property of a search algorithm mean?
    *   A. It finds the cheapest solution
    *   B. It finds a solution if one exists
    *   C. It uses minimal memory
    *   D. It finishes in 1 second
36. What is the "Branching Factor" ($b$)?
    *   A. The depth of the tree
    *   B. The average number of successors per node
    *   C. The cost of the path
    *   D. The number of goal states
37. Depth Limited Search (DLS) solves which problem of DFS?
    *   A. High memory usage
    *   B. Infinite paths/loops
    *   C. High computational cost
    *   D. Finding the optimal solution
38. In the Water Jug problem (4L and 3L jugs), the action "Fill 4L jug" is an example of:
    *   A. A Goal Test
    *   B. An Operator/Transition
    *   C. A Heuristic
    *   D. A Cost Function
39. Which search strategy uses a **Priority Queue**?
    *   A. DFS
    *   B. BFS
    *   C. Uniform Cost Search / A*
    *   D. Depth Limited Search
40. "Adversarial Search" (like Minimax) is primarily used in:
    *   A. Route Planning
    *   B. Game Playing (Chess, Tic-Tac-Toe)
    *   C. Medical Diagnosis
    *   D. Image Classification

**Section 3: Logic & Knowledge Representation**
41. Which logic assumes the world consists of facts that are either True or False?
    *   A. First-Order Logic
    *   B. Propositional Logic
    *   C. Fuzzy Logic
    *   D. Modal Logic
42. Translate "It is raining" (P) and "The street is wet" (Q) into: "If it is raining, then the street is wet."
    *   A. $P \land Q$
    *   B. $P \lor Q$
    *   C. $P \to Q$
    *   D. $P \iff Q$
43. The inference rule **Modus Ponens** states:
    *   A. If $P \to Q$ and $P$, then $Q$
    *   B. If $P \to Q$ and $\neg Q$, then $\neg P$
    *   C. If $P \to Q$ and $Q$, then $P$
    *   D. If $P \lor Q$ and $\neg P$, then $Q$
44. In First-Order Logic (FOL), the symbol $\forall$ stands for:
    *   A. There exists
    *   B. For all / Universal Quantifier
    *   C. Implication
    *   D. Conjunction
45. Translate: "All birds fly" into FOL.
    *   A. $\exists x (Bird(x) \land Fly(x))$
    *   B. $\forall x (Bird(x) \land Fly(x))$
    *   C. $\forall x (Bird(x) \to Fly(x))$
    *   D. $Bird(x) \to Fly(x)$
46. What is the **Contrapositive** of $P \to Q$?
    *   A. $Q \to P$
    *   B. $\neg P \to \neg Q$
    *   C. $\neg Q \to \neg P$
    *   D. $\neg P \lor Q$
47. Which type of reasoning moves from specific observations to general conclusions?
    *   A. Deductive
    *   B. Inductive
    *   C. Abductive
    *   D. Monotonic
48. **Monotonic Reasoning** means:
    *   A. Adding new facts invalidates old conclusions
    *   B. Adding new facts never invalidates old conclusions
    *   C. Reasoning is based on probability
    *   D. Reasoning changes with time
49. "If it rains, the grass gets wet. The grass is wet. Therefore, it rained." This is an example of:
    *   A. Modus Ponens (Valid)
    *   B. Abductive Reasoning (Likely explanation, not guaranteed)
    *   C. Modus Tollens
    *   D. Deductive Reasoning
50. A **Knowledge Base (KB)** contains:
    *   A. Algorithms for search
    *   B. A set of sentences/facts representing knowledge about the world
    *   C. Neural network weights
    *   D. Unlabeled data
51. **Semantic Networks** represent knowledge using:
    *   A. If-Then rules
    *   B. Nodes (objects) and Arcs (relationships)
    *   C. Truth tables
    *   D. Probabilities
52. Which KR technique uses "Slots" and "Fillers" to describe objects (like a class/struct in programming)?
    *   A. Propositional Logic
    *   B. Frames
    *   C. Production Rules
    *   D. Resolution
53. The sentence $P \lor \neg P$ is a:
    *   A. Contradiction
    *   B. Tautology (Always True)
    *   C. Contingency
    *   D. Invalid Sentence
54. **Forward Chaining** is a data-driven method that starts with:
    *   A. The goal and works backward
    *   B. The available facts and applies rules to infer new facts
    *   C. Random guesses
    *   D. A heuristic function
55. **Backward Chaining** is commonly used in:
    *   A. Diagnostic systems (Goal-driven)
    *   B. Monitoring systems (Data-driven)
    *   C. Image recognition
    *   D. Clustering
56. Which statement is TRUE about **Fuzzy Logic**?
    *   A. Variables are only 0 or 1
    *   B. It handles partial truth (values between 0 and 1)
    *   C. It is the same as Probability
    *   D. It cannot handle uncertainty
57. What is the probability $P(A|B)$ given via Bayes' Theorem?
    *   A. $P(B|A)P(A) / P(B)$
    *   B. $P(A|B)P(B)$
    *   C. $P(A) + P(B)$
    *   D. $P(A)P(B)$
58. A **Bayesian Network** is:
    *   A. A cyclic graph of dependencies
    *   B. A Directed Acyclic Graph (DAG) representing conditional dependencies
    *   C. A neural network
    *   D. A flowchart for code
59. If events A and B are independent, then $P(A \land B) =$
    *   A. $P(A) + P(B)$
    *   B. $P(A) \times P(B)$
    *   C. $P(A) / P(B)$
    *   D. 0
60. The problem with Propositional Logic is:
    *   A. It is undecidable
    *   B. It lacks expressiveness (cannot say "All students" without listing every student)
    *   C. It is too complex
    *   D. It cannot handle True/False values

**Section 4: Machine Learning**
61. **Supervised Learning** requires:
    *   A. Unlabeled data
    *   B. Labeled data (Input-Output pairs)
    *   C. Reward signals
    *   D. Only input data
62. Which of the following is a **Classification** problem?
    *   A. Predicting the price of a house
    *   B. Predicting the temperature for tomorrow
    *   C. Identifying if an email is "Spam" or "Not Spam"
    *   D. Grouping customers by shopping habits
63. Which of the following is a **Regression** problem?
    *   A. Predicting the amount of rainfall (in mm)
    *   B. Recognizing a face
    *   C. Diagnosing a disease (Yes/No)
    *   D. Classifying a flower type
64. **K-Nearest Neighbors (KNN)** is a "Lazy Learner" because:
    *   A. It is slow
    *   B. It does not learn a discriminative function/model during training; it stores data and calculates at query time
    *   C. It requires small data
    *   D. It only works with 2 classes
65. In K-NN, if $K=1$, the model is sensitive to:
    *   A. The global average
    *   B. Noise / Outliers
    *   C. Missing data
    *   D. Linear relationships
66. **K-Means** is an algorithm for:
    *   A. Classification
    *   B. Clustering (Unsupervised)
    *   C. Regression
    *   D. Reinforcement Learning
67. In **Reinforcement Learning**, the agent learns by:
    *   A. Maximizing a Reward signal through trial and error
    *   B. Minimizing error on a labeled dataset
    *   C. Grouping similar items
    *   D. Following fixed rules
68. Which algorithm draws a decision boundary (hyperplane) to separate classes?
    *   A. K-Means
    *   B. Support Vector Machine (SVM)
    *   C. Apriori
    *   D. Breadth First Search
69. **Overfitting** in Machine Learning means:
    *   A. The model performs poorly on training data
    *   B. The model learns the training data (and noise) too well but fails on new test data
    *   C. The model is too simple
    *   D. The dataset is too small
70. Which step is NOT part of the ML Life Cycle?
    *   A. Data Gathering
    *   B. Data Wrangling (Cleaning)
    *   C. Model Training
    *   D. Manual Execution of every rule
71. **Deep Learning** is distinguished from standard ML by:
    *   A. Using small datasets
    *   B. Using multi-layered Neural Networks to automate feature extraction
    *   C. Requiring human intervention for feature selection
    *   D. Being rule-based
72. In a Neural Network, the **Input Layer**:
    *   A. Makes the final prediction
    *   B. Processes the logic
    *   C. Passes raw data into the network (passive nodes)
    *   D. Calculates the error
73. Which learning type is used for "Market Basket Analysis" (People who buy bread also buy milk)?
    *   A. Association Rule Learning (Unsupervised)
    *   B. Linear Regression
    *   C. Reinforcement Learning
    *   D. Classification
74. The split of data into **Training** and **Testing** sets is usually done to:
    *   A. Save memory
    *   B. Evaluate how well the model generalizes to unseen data
    *   C. Make the code run faster
    *   D. Remove outliers
75. **Linear Regression** tries to find:
    *   A. The nearest neighbors
    *   B. The best-fit line that minimizes error between predicted and actual values
    *   C. Clusters of data
    *   D. Logic rules
76. What is the role of the **Hidden Layer** in a Neural Network?
    *   A. To accept input
    *   B. To extract features and transform inputs into useful representations
    *   C. To display the result
    *   D. To store the dataset
77. **Semi-Supervised Learning** uses:
    *   A. Only labeled data
    *   B. Only unlabeled data
    *   C. A small amount of labeled data and a large amount of unlabeled data
    *   D. No data
78. Which is an application of **Computer Vision**?
    *   A. Spam filtering
    *   B. Stock price prediction
    *   C. Face Recognition
    *   D. Speech to Text
79. **Euclidean Distance** is commonly used in which algorithm?
    *   A. Decision Trees
    *   B. K-Nearest Neighbors (KNN) & K-Means
    *   C. Naive Bayes
    *   D. Apriori
80. If an ML model outputs "Yes/No", the output layer likely has:
    *   A. 100 nodes
    *   B. 2 nodes (or 1 with a threshold)
    *   C. 0 nodes
    *   D. Continuous nodes

**Section 5: NLP & Ethics/Misc**
81. **NLP** stands for:
    *   A. Neural Language Programming
    *   B. Natural Language Processing
    *   C. New Learning Protocol
    *   D. Network Layer Protocol
82. **Tokenization** in NLP refers to:
    *   A. Translating a sentence
    *   B. Splitting text into individual words or units (tokens)
    *   C. Correcting grammar
    *   D. Understanding emotion
83. Which phase of NLP deals with the **dictionary meaning** of words?
    *   A. Pragmatic
    *   B. Semantic
    *   C. Syntactic
    *   D. Discourse
84. **Stemming** converts "Running" to:
    *   A. Ran
    *   B. Run (by removing the suffix)
    *   C. Runner
    *   D. Walk
85. **Lemmatization** differs from Stemming because:
    *   A. It is faster
    *   B. It uses a dictionary/morphological analysis to return the base word (Lemma)
    *   C. It just chops off the end of the word
    *   D. It only works on nouns
86. "Time flies like an arrow." A computer confusing "flies" (the insect) with "flies" (the verb) is an example of:
    *   A. Ambiguity
    *   B. Syntax error
    *   C. Tokenization error
    *   D. Speech recognition
87. **Syntactic Analysis** checks:
    *   A. The meaning of the sentence
    *   B. The grammar and structure of the sentence
    *   C. The context of the conversation
    *   D. The spelling only
88. Which application uses NLP?
    *   A. Chatbots
    *   B. Traffic light control
    *   C. Calculator
    *   D. Temperature sensor
89. **Pragmatic Analysis** in NLP deals with:
    *   A. Dictionary definitions
    *   B. The actual intent/effect of the text in a specific context
    *   C. Identifying nouns and verbs
    *   D. Splitting paragraphs
90. **Stop words** in NLP (like "is", "the", "at") are usually:
    *   A. Given high importance
    *   B. Removed to focus on meaningful words
    *   C. Translated first
    *   D. Used for clustering
91. Which is a characteristic of **Weak AI** (Narrow AI)?
    *   A. It possesses consciousness
    *   B. It solves a specific problem (e.g., Chess) efficiently
    *   C. It can apply knowledge to any domain
    *   D. It has emotions
92. The "Singularity" in AI refers to:
    *   A. AI failing to work
    *   B. A point where AI becomes self-aware and surpasses human intelligence
    *   C. Using a single algorithm
    *   D. A compilation error
93. In 8-puzzle, if the heuristic $h(n)$ is "number of misplaced tiles", and the current state has 3 misplaced tiles, what is $h(n)$?
    *   A. 3
    *   B. 8
    *   C. 0
    *   D. 1
94. Which logic allows for degrees of belief (e.g., "0.7 true")?
    *   A. Propositional Logic
    *   B. Fuzzy Logic
    *   C. First Order Logic
    *   D. Boolean Logic
95. **Image Segmentation** in Computer Vision means:
    *   A. Making the image brighter
    *   B. Partitioning an image into multiple segments (sets of pixels)
    *   C. Deleting the image
    *   D. Compressing the image
96. An agent that cannot improve its performance through experience lacks:
    *   A. Sensors
    *   B. Learning Element
    *   C. Actuators
    *   D. Environment
97. **Data Wrangling** involves:
    *   A. Cleaning and transforming raw data
    *   B. Drawing graphs
    *   C. Deleting the database
    *   D. Writing the final report
98. Which is a **Non-Monotonic** reasoning example?
    *   A. $2+2=4$ (Always true)
    *   B. "Birds fly." (True, until we learn the bird is a Penguin, then it's false)
    *   C. Gravity pulls down
    *   D. A square has 4 sides
99. **Pattern Recognition** is a key capability of:
    *   A. Neural Networks
    *   B. Databases
    *   C. Operating Systems
    *   D. Web Servers
100. The ultimate goal of the "Knowledge Representation" phase is to:
    *   A. Create nice graphics
    *   B. Store information in a form the computer can use to reason and solve problems
    *   C. Translate English to Amharic
    *   D. Increase hard drive space

---

### **Answer Key**
1. B | 2. B | 3. A | 4. B | 5. B | 6. B | 7. C | 8. C | 9. A | 10. C
11. C | 12. B | 13. B | 14. B | 15. C | 16. B | 17. B | 18. C | 19. B | 20. B
21. B | 22. C | 23. B | 24. B | 25. B | 26. B | 27. A | 28. B | 29. B | 30. B
31. C | 32. B | 33. B | 34. A | 35. B | 36. B | 37. B | 38. B | 39. C | 40. B
41. B | 42. C | 43. A | 44. B | 45. C | 46. C | 47. A | 48. B | 49. B | 50. B
51. B | 52. B | 53. B | 54. B | 55. A | 56. B | 57. A | 58. B | 59. B | 60. B
61. B | 62. C | 63. A | 64. B | 65. B | 66. B | 67. A | 68. B | 69. B | 70. D
71. B | 72. C | 73. A | 74. B | 75. B | 76. B | 77. C | 78. C | 79. B | 80. B
81. B | 82. B | 83. B | 84. B | 85. B | 86. A | 87. B | 88. A | 89. B | 90. B
91. B | 92. B | 93. A | 94. B | 95. B | 96. B | 97. A | 98. B | 99. A | 100. B
