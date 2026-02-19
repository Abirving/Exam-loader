### Fundamentals of Software Engineering - National Exit Exam Prep Materials
**Theme:** System Development (Software Engineering)

As a National Exit Exam Strategy Expert, I have analyzed your slides. The content provided covers the **Software Engineering** track of the MoE Harmonized Curriculum. This is a high-weight section in the exam. The questions below focus on **application** rather than definitions, as the Exit Exam tests your ability to apply theory to realistic scenarios.

---

**Strategic Summaries**

**Chapter 1: Fundamentals & Ethics**
*   **Core Competency:** Understanding the nature of software and professional responsibility.
*   **Summary:** Software is intangible and does not "wear out" like hardware; it "deteriorates" due to poor change management. SE is a discipline distinct from CS (theory-focused) and Systems Engineering (hardware+software).
*   **Exit Exam Tip:** Memorize the difference between **Error** (human mistake), **Defect** (found by tester), **Bug** (accepted by dev), and **Failure** (runtime crash). Also, know that **embedded systems** usually have "hard real-time" constraints.

**Chapter 2: Process Models**
*   **Core Competency:** Selecting the correct SDLC model for a specific business scenario.
*   **Summary:**
    *   *Waterfall:* Use for stable, clear requirements (e.g., safety-critical systems).
    *   *Agile/Scrum:* Use for unclear requirements and rapid changes. Focus on "sprints" and customer feedback.
    *   *Spiral:* Use for **High Risk** projects. Key phrase: "Risk Analysis."
    *   *Incremental:* Delivers "chunks" of functionality.
*   **Exit Exam Tip:** If a question mentions "High Risk," the answer is almost always **Spiral**. If it mentions "Client doesn't know what they want," the answer is **Prototyping** or **Agile**.

**Chapter 3: Requirements Engineering**
*   **Core Competency:** Distinguishing between Functional and Non-Functional Requirements.
*   **Summary:**
    *   *Functional:* What the system *does* (Calculations, Database storage).
    *   *Non-Functional:* How the system *behaves* (Performance, Security, Reliability).
    *   *Verification vs. Validation:* Verification = "Building the product right" (Process). Validation = "Building the right product" (Customer needs).
*   **Exit Exam Tip:** "The system must load in 2 seconds" is **Non-Functional** (Performance). "The system must calculate tax" is **Functional**.

**Chapter 4: Project Management**
*   **Core Competency:** Managing the Triple Constraint (Time, Cost, Scope) and Risk.
*   **Summary:** Project planning involves WBS (Work Breakdown Structure). Risk Exposure = Probability × Impact. The "Critical Path" determines the shortest time to complete the project.
*   **Exit Exam Tip:** Know that **Personnel/Effort** is usually the dominant cost factor in SE, not hardware.

**Chapter 5: Design & Architecture**
*   **Core Competency:** Designing for maintainability using Coupling and Cohesion.
*   **Summary:**
    *   **Cohesion:** Strength within a module. **High Cohesion** is the goal (doing one thing well).
    *   **Coupling:** Interdependence between modules. **Low Coupling** is the goal (minimizing ripple effects of changes).
    *   *UML:* Use Case (User view), Class Diagram (Static structure), Sequence Diagram (Dynamic interaction).
*   **Exit Exam Tip:** The "Holy Grail" of design is **High Cohesion and Low Coupling**. Memorize this.

**Chapter 6: Coding**
*   **Core Competency:** Writing clean, testable code and understanding error types.
*   **Summary:** Logic errors (wrong output) are harder to find than Syntax errors (compiler catches these). **Refactoring** improves structure without changing behavior.
*   **Exit Exam Tip:** **Static Analysis** checks code *without* executing it. **Dynamic Analysis** checks code *while* executing it.

**Chapter 7: Testing**
*   **Core Competency:** Designing test cases and knowing when to stop.
*   **Summary:**
    *   *Unit Testing:* Testing individual functions (White Box).
    *   *Integration Testing:* Testing interfaces between modules.
    *   *System Testing:* Testing the whole against requirements (Black Box).
    *   *Regression Testing:* Re-testing after code changes to ensure no new bugs.
    *   *Black Box:* Input/Output only (Equivalence Partitioning, BVA).
    *   *White Box:* Internal logic (Statement coverage, Cyclomatic complexity).
*   **Exit Exam Tip:** **Boundary Value Analysis (BVA)** is the most common calculation question. If range is 1-100, test 0, 1, 100, 101.

**Chapter 8: Maintenance**
*   **Core Competency:** Categorizing maintenance activities.
*   **Summary:**
    *   *Corrective:* Fixing bugs.
    *   *Adaptive:* Moving to new OS/Hardware.
    *   *Perfective:* Adding new features (User requests).
    *   *Preventive:* Refactoring/Documentation to prevent future issues.
*   **Exit Exam Tip:** **Perfective** maintenance usually consumes the largest chunk of resources/time over the software life (60%+).

---

**Mock Exit Exam (N=100)**
*Note: These questions are designed to mimic the difficulty and style of the Ethiopian National Exit Exam.*

1. Software is considered "intangible" and does not "wear out." However, legacy software often becomes unusable. What is the primary cause of this phenomenon?
   * A. Hardware degradation over time
   * B. The software deteriorates due to frequent updates and poor change management
   * C. The electrons in the storage medium decay
   * D. The compiled code evaporates

2. A startup is building a mobile app where the market requirements are expected to change weekly based on user feedback. Which process model is MOST appropriate?
   * A. Waterfall
   * B. Agile (Scrum)
   * C. V-Model
   * D. Formal Transformation

3. You are managing a project to develop software for a radiation therapy machine (safety-critical). Requirements are fully defined and must not change. Which model is best?
   * A. Spiral
   * B. Agile
   * C. Waterfall
   * D. Rapid Prototyping

4. In the Spiral Model, what is the primary activity that distinguishes it from other models?
   * A. Coding
   * B. Risk Analysis
   * C. User Interface Design
   * D. Unit Testing

5. "The system must allow 10,000 concurrent users without crashing." This is an example of a:
   * A. Functional Requirement
   * B. Non-Functional Requirement
   * C. User Requirement
   * D. Domain Requirement

6. "The system shall calculate the GPA of the student based on credit hours." This is an example of a:
   * A. Functional Requirement
   * B. Non-Functional Requirement
   * C. Process Constraint
   * D. External Interface

7. Which activity answers the question: "Are we building the product right?"
   * A. Validation
   * B. Verification
   * C. Maintenance
   * D. Elicitation

8. Which activity answers the question: "Are we building the right product?"
   * A. Validation
   * B. Verification
   * C. Coding
   * D. Unit Testing

9. A project manager calculates Risk Exposure. If the probability of a server failure is 20% and the impact cost is 50,000 ETB, what is the Risk Exposure?
   * A. 2,500 ETB
   * B. 10,000 ETB
   * C. 50,000 ETB
   * D. 250,000 ETB

10. In a Work Breakdown Structure (WBS), the lowest level of decomposition is called:
    * A. The Critical Path
    * B. A Work Package
    * C. A Milestone
    * D. A Deliverable

11. Module A allows Module B to directly modify its local data variables. This is an example of:
    * A. Data Coupling (Good)
    * B. Content Coupling (Bad)
    * C. Stamp Coupling (Neutral)
    * D. Message Coupling (Good)

12. A software module performs one single, well-defined task (e.g., "CalculateSine"). This module exhibits:
    * A. Low Cohesion
    * B. High Cohesion
    * C. High Coupling
    * D. Temporal Cohesion

13. Which of the following is the most desirable design characteristic?
    * A. High Coupling, High Cohesion
    * B. Low Coupling, Low Cohesion
    * C. Low Coupling, High Cohesion
    * D. High Coupling, Low Cohesion

14. In UML, which diagram is used to model the static structure of classes and relationships?
    * A. Sequence Diagram
    * B. Use Case Diagram
    * C. Class Diagram
    * D. Activity Diagram

15. In UML, a "Diamond" shape on a relationship line indicates:
    * A. Inheritance
    * B. Aggregation or Composition
    * C. Dependency
    * D. Realization

16. Which UML relationship represents "Is-A" (Inheritance)?
    * A. Solid line with a hollow triangle
    * B. Dashed line with an arrow
    * C. Solid line with a diamond
    * D. Dashed line with a triangle

17. A "segmentation fault" or "null pointer exception" occurs while the program is running. This is classified as a:
    * A. Syntax Error
    * B. Compile-time Error
    * C. Runtime Error
    * D. Logical Error

18. A tool checks your Java code for unused variables and potential memory leaks *without* running the program. This is:
    * A. Dynamic Analysis
    * B. Static Analysis
    * C. Regression Testing
    * D. Black Box Testing

19. In Test Driven Development (TDD), the correct sequence is:
    * A. Code -> Test -> Refactor
    * B. Test -> Code -> Refactor
    * C. Design -> Code -> Test
    * D. Plan -> Code -> Deploy

20. A developer fixes a bug in the "Login" module. After fixing it, the QA team tests the "Search" module to ensure the fix didn't break existing functionality. This is called:
    * A. Unit Testing
    * B. Smoke Testing
    * C. Regression Testing
    * D. Alpha Testing

21. Boundary Value Analysis (BVA) is used. An input field accepts integers from 1 to 50. Which set of test data is optimal?
    * A. 1, 25, 50
    * B. 0, 1, 50, 51
    * C. -1, 55, 100
    * D. 10, 20, 30, 40

22. A tester does not know the internal code structure and tests based on the SRS. This is:
    * A. White Box Testing
    * B. Glass Box Testing
    * C. Black Box Testing
    * D. Structural Testing

23. Calculating Cyclomatic Complexity is a technique used in:
    * A. Black Box Testing
    * B. White Box Testing
    * C. Acceptance Testing
    * D. Usability Testing

24. A client requests that the background color of the app be changed from blue to green. This maintenance is:
    * A. Corrective
    * B. Adaptive
    * C. Perfective
    * D. Preventive

25. The Ethiopian government introduces a new tax law, requiring the payroll system to update its calculation formulas. This maintenance is:
    * A. Corrective
    * B. Adaptive
    * C. Perfective
    * D. Preventive

26. A developer comments code and refactors a messy function to make it readable, even though it works fine. This maintenance is:
    * A. Corrective
    * B. Adaptive
    * C. Perfective
    * D. Preventive

27. According to Lehman’s Laws of Software Evolution, as a system evolves, its complexity:
    * A. Decreases automatically
    * B. Remains constant
    * C. Increases unless work is done to reduce it
    * D. Becomes irrelevant

28. Which feasibility study checks if the system can be built with current technology and available expertise?
    * A. Economic Feasibility
    * B. Technical Feasibility
    * C. Operational Feasibility
    * D. Legal Feasibility

29. Which Requirement Elicitation technique involves a face-to-face discussion with stakeholders to gather deep information?
    * A. Questionnaire
    * B. Interview
    * C. Observation
    * D. Document Analysis

30. In Object-Oriented Design, "Polymorphism" refers to:
    * A. Hiding data within a class
    * B. One interface, many implementations
    * C. Creating a new class from an existing one
    * D. Grouping objects into a package

31. If Class A "Contains" Class B, and Class B cannot exist without Class A (e.g., House and Room), this relationship is:
    * A. Association
    * B. Aggregation
    * C. Composition
    * D. Generalization

32. Which testing level focuses on the interaction and interface between integrated modules?
    * A. Unit Testing
    * B. Integration Testing
    * C. System Testing
    * D. Acceptance Testing

33. "Alpha Testing" is performed by:
    * A. The developer at the developer's site
    * B. The customer at the customer's site
    * C. Robots
    * D. The developer at the customer's site

34. "Beta Testing" is performed by:
    * A. End users at the developer's site
    * B. End users at their own site (real environment)
    * C. QA team only
    * D. Project Managers

35. A "Deadlock" in a multi-threaded application is a type of:
    * A. Syntax Error
    * B. Synchronization Error
    * C. Compilation Error
    * D. UI Error

36. The cost of fixing a defect is highest during which phase?
    * A. Requirements
    * B. Design
    * C. Coding
    * D. Maintenance

37. Which document is the primary output of the Requirements Engineering phase?
    * A. SDD (Software Design Document)
    * B. SRS (Software Requirements Specification)
    * C. Test Plan
    * D. User Manual

38. Which design principle suggests that a class should have only one reason to change?
    * A. Single Responsibility Principle
    * B. Open/Closed Principle
    * C. Liskov Substitution
    * D. Interface Segregation

39. In the context of coding, what is a "Memory Leak"?
    * A. RAM failing due to hardware error
    * B. Failure to free memory that is no longer needed
    * C. Writing data to the wrong memory address
    * D. The compiler running out of space

40. Which of the following is NOT a characteristic of a "Project"?
    * A. Temporary
    * B. Unique outcome
    * C. Repetitive/Routine
    * D. Progressive elaboration

41. In an Activity Diagram, a diamond shape with multiple outgoing arrows represents:
    * A. A merge
    * B. A decision/branch
    * C. A final state
    * D. An object flow

42. What is the main disadvantage of the Waterfall model?
    * A. It is hard to manage
    * B. It does not accommodate changes well after the process has started
    * C. It requires too much testing
    * D. It is not suitable for small projects

43. Which technique is used to prioritize requirements?
    * A. MoSCoW (Must, Should, Could, Won't)
    * B. UML
    * C. Black Box
    * D. Refactoring

44. "The software must encrypt all user passwords." This satisfies which security attribute?
    * A. Availability
    * B. Confidentiality
    * C. Usability
    * D. Scalability

45. Which maintainability metric measures how connected a module is to other modules?
    * A. Lines of Code (LOC)
    * B. Fan-in / Fan-out (Coupling)
    * C. Execution time
    * D. Defect density

46. What is the purpose of a "Gantt Chart" in Project Management?
    * A. To model class relationships
    * B. To schedule tasks and track progress over time
    * C. To calculate costs
    * D. To design the database

47. In Agile, a "User Story" is:
    * A. A long legal document
    * B. A short, simple description of a feature from the perspective of the user
    * C. A database schema
    * D. A bug report

48. A "Null Dereference" error occurs when:
    * A. You divide by zero
    * B. You access an object reference that points to nothing
    * C. You use an infinite loop
    * D. You misspell a variable name

49. Which of the following is a "White Box" testing technique?
    * A. Equivalence Partitioning
    * B. Use Case Testing
    * C. Path Testing (Basis Path)
    * D. Decision Table Testing

50. The "V-Model" emphasizes:
    * A. Coding speed
    * B. That for every development phase, there is a corresponding testing phase
    * C. No documentation
    * D. Only doing maintenance

51. "Smoke Testing" is also known as:
    * A. Build Verification Testing
    * B. User Acceptance Testing
    * C. Stress Testing
    * D. Performance Testing

52. Assessing whether the software can handle 1 million records is:
    * A. Volume Testing
    * B. Unit Testing
    * C. Security Testing
    * D. Compatibility Testing

53. A "Race Condition" occurs when:
    * A. The software runs too fast
    * B. Two threads access a shared resource simultaneously, leading to unpredictable results
    * C. The network is slow
    * D. The hard drive is full

54. The standard IEEE 830 is used for:
    * A. Project Management
    * B. Software Requirements Specification (SRS)
    * C. Testing Documentation
    * D. Quality Assurance

55. The term "Stakeholder" refers to:
    * A. Only the developers
    * B. Only the investors
    * C. Anyone affected by the software project
    * D. The project manager only

56. Reverse Engineering is the process of:
    * A. Creating code from design
    * B. Analyzing a system to identify its components and create higher-level abstractions
    * C. Deleting old code
    * D. Copying a competitor's product

57. Which design pattern creates an interface that acts as a bridge between two incompatible interfaces?
    * A. Singleton
    * B. Adapter
    * C. Observer
    * D. Factory

58. What is "Refactoring"?
    * A. Rewriting the whole app from scratch
    * B. Changing internal structure without changing external behavior
    * C. Fixing a bug reported by a user
    * D. Adding a new feature

59. In the context of cost estimation, what does COCOMO stand for?
    * A. Common Cost Model
    * B. Constructive Cost Model
    * C. Computer Coding Model
    * D. Cost Control Model

60. Which key concept allows an object to hide its internal data from the outside world?
    * A. Polymorphism
    * B. Inheritance
    * C. Encapsulation
    * D. Abstraction

61. A "Code Walkthrough" is:
    * A. An automated test
    * B. A peer review where the author explains the code to colleagues
    * C. Running the code in a debugger
    * D. A formal audit

62. Which of these is NOT a risk management strategy?
    * A. Risk Avoidance
    * B. Risk Mitigation
    * C. Risk Transfer
    * D. Risk Ignoring

63. The primary goal of Software Quality Assurance (SQA) is:
    * A. To fix bugs
    * B. To ensure the process and product meet quality standards
    * C. To write code faster
    * D. To reduce the cost to zero

64. "Portability" refers to:
    * A. How easy it is to carry the laptop
    * B. The ability of software to run on different environments/OS
    * C. The speed of the software
    * D. The security of the software

65. Which phase of the SDLC typically consumes the most effort/cost over the life of the product?
    * A. Requirements
    * B. Design
    * C. Coding
    * D. Maintenance

66. "Pair Programming" is a practice associated with:
    * A. Waterfall
    * B. Extreme Programming (XP) / Agile
    * C. Spiral Model
    * D. Cleanroom Engineering

67. A "Stub" in integration testing is:
    * A. A dummy module called by the module under test (Top-Down)
    * B. A driver that calls the module under test
    * C. A syntax error
    * D. A documentation file

68. Verification is often done using:
    * A. User Acceptance Tests
    * B. Inspections and Reviews
    * C. Beta Tests
    * D. Market analysis

69. In functional decomposition, you break a system down into:
    * A. Objects
    * B. Smaller functions/modules
    * C. Database tables
    * D. User screens

70. Which of the following is a "Metric" for software quality?
    * A. "It looks good"
    * B. Defect Density (Defects per KLOC)
    * C. The name of the developer
    * D. The color of the interface

71. A "Use Case" describes:
    * A. The internal logic of a function
    * B. An interaction between an Actor and the System to achieve a goal
    * C. The deployment hardware
    * D. The project schedule

72. If a project is behind schedule, adding more people often makes it later. This is known as:
    * A. Moore's Law
    * B. Brooks' Law
    * C. Murphy's Law
    * D. Lehman's Law

73. Determining if the project is financially beneficial is part of:
    * A. Technical Feasibility
    * B. Economic Feasibility
    * C. Schedule Feasibility
    * D. Operational Feasibility

74. "System Architecture" focuses on:
    * A. The detailed logic of one function
    * B. High-level structure and interaction of subsystems
    * C. The variable naming convention
    * D. The font size of the UI

75. Which software is considered "System Software"?
    * A. Microsoft Word
    * B. Operating System (e.g., Windows, Linux)
    * C. Angry Birds Game
    * D. Inventory Management System

76. The "S" in SOLID principles stands for:
    * A. Simple Class Principle
    * B. Single Responsibility Principle
    * C. Static Variable Principle
    * D. Secure Code Principle

77. Which testing type deliberately tries to break the system (e.g., entering letters in a number field)?
    * A. Positive Testing
    * B. Negative Testing
    * C. Happy Path Testing
    * D. Passive Testing

78. "Configuration Management" involves:
    * A. Designing the GUI
    * B. Managing changes to artifacts (Version Control)
    * C. configuring the office chairs
    * D. Writing the code

79. A "Baseline" in project management is:
    * A. The starting line of a race
    * B. An approved version of a document/code used as a reference
    * C. The lowest cost possible
    * D. The worst-case scenario

80. In Data Flow Diagrams (DFD), a rectangle usually represents:
    * A. A Process
    * B. An External Entity (Source/Sink)
    * C. A Data Store
    * D. A Data Flow

81. "Correctness" in software means:
    * A. It runs fast
    * B. It meets the specification requirements exactly
    * C. It is easy to use
    * D. It is cheap

82. Cyclomatic Complexity V(G) for a graph with 10 edges and 7 nodes (and 1 connected component) is:
    * A. 10 - 7 + 2 = 5
    * B. 10 - 7 + 1 = 4
    * C. 7 - 10 + 2 = -1
    * D. 10 + 7 = 17

83. Which is NOT a type of maintenance?
    * A. Adaptive
    * B. Corrective
    * C. Predictive
    * D. Perfective

84. In a Class Diagram, a "+" symbol before an attribute means:
    * A. Private
    * B. Public
    * C. Protected
    * D. Package

85. In a Class Diagram, a "-" symbol before an attribute means:
    * A. Private
    * B. Public
    * C. Protected
    * D. Static

86. What is the output of the Requirements Analysis phase?
    * A. Source Code
    * B. System Models and SRS
    * C. Test Reports
    * D. Executable Prototype

87. Which model uses "Sprints" and "Backlogs"?
    * A. Waterfall
    * B. Scrum (Agile)
    * C. Spiral
    * D. V-Model

88. "Throwaway Prototyping" is best used when:
    * A. Requirements are well understood
    * B. Requirements are poorly understood
    * C. The budget is zero
    * D. The team is large

89. A "Driver" in integration testing is:
    * A. A dummy module called by the module under test
    * B. A module that calls the module under test (Bottom-Up)
    * C. The person driving the project
    * D. A hardware component

90. Recovery Testing checks:
    * A. How fast the system runs
    * B. How well the system restores data after a crash/failure
    * C. How secure the passwords are
    * D. How easy it is to learn

91. The CMMI (Capability Maturity Model Integration) is used to:
    * A. Measure code size
    * B. Assess the maturity of an organization's software processes
    * C. Test software
    * D. Design databases

92. "Information Hiding" supports:
    * A. High Coupling
    * B. Low Cohesion
    * C. Modularity and Maintainability
    * D. Global variables

93. Which is a static testing technique?
    * A. Inspection
    * B. Unit Testing
    * C. Integration Testing
    * D. System Testing

94. The process of finding and fixing a bug is called:
    * A. Testing
    * B. Debugging
    * C. Validation
    * D. Elicitation

95. "Reliability" is defined as:
    * A. The probability of failure-free operation for a specified time
    * B. The speed of the processor
    * C. The size of the hard drive
    * D. The cost of the software

96. Which is the highest level of cohesion?
    * A. Coincidental
    * B. Logical
    * C. Functional
    * D. Temporal

97. Which is the worst level of coupling?
    * A. Data Coupling
    * B. Control Coupling
    * C. Content Coupling
    * D. Stamp Coupling

98. An "Exception" in programming (like try-catch) is used for:
    * A. Drawing graphics
    * B. Handling runtime errors gracefully
    * C. Compiling code
    * D. Speeding up the CPU

99. "Validation" ensures the product meets:
    * A. The Developer's desires
    * B. The Customer's needs
    * C. The Compiler's rules
    * D. The Manager's schedule

100. In a Sequence Diagram, the vertical dashed line represents:
     * A. A Message
     * B. The Lifeline of an object
     * C. An Activation bar
     * D. A Class

---

**Answer Key**
1. B - Deterioration via change
2. B - Agile for changing reqs
3. C - Waterfall for safety/stable
4. B - Risk Analysis
5. B - Non-Functional (Performance)
6. A - Functional (Calculation)
7. B - Verification (Process)
8. A - Validation (Product)
9. B - 20% * 50k = 10k
10. B - Work Package
11. B - Content Coupling (Worst)
12. B - High Cohesion
13. C - Low Coupling, High Cohesion
14. C - Class Diagram
15. B - Aggregation/Composition
16. A - Solid/Hollow Triangle
17. C - Runtime Error
18. B - Static Analysis
19. B - Test -> Code -> Refactor
20. C - Regression
21. B - 0, 1, 50, 51 (Boundaries)
22. C - Black Box
23. B - White Box
24. C - Perfective (Preference)
25. B - Adaptive (Environment/Law)
26. D - Preventive
27. C - Increases
28. B - Technical
29. B - Interview
30. B - One interface, many forms
31. C - Composition (Strong)
32. B - Integration
33. A - Dev site
34. B - Real environment
35. B - Synchronization
36. D - Maintenance
37. B - SRS
38. A - Single Responsibility
39. B - Failure to free memory
40. C - Routine (Projects are unique)
41. B - Decision
42. B - Hard to change
43. A - MoSCoW
44. B - Confidentiality
45. B - Fan-in/Fan-out
46. B - Schedule tasks
47. B - User perspective feature
48. B - Accessing null
49. C - Basis Path
50. B - Dev/Test phases match
51. A - Build Verification
52. A - Volume
53. B - Thread conflict
54. B - SRS Standard
55. C - Anyone affected
56. B - Analyzing to abstract
57. B - Adapter
58. B - Structure not behavior
59. B - Constructive Cost Model
60. C - Encapsulation
61. B - Peer review
62. D - Ignoring (usually not a valid strategy)
63. B - Process/Product quality
64. B - Run on different OS
65. D - Maintenance
66. B - XP/Agile
67. A - Dummy called by module
68. B - Inspections
69. B - Smaller functions
70. B - Defect Density
71. B - Actor/System interaction
72. B - Brooks' Law
73. B - Economic
74. B - High-level structure
75. B - OS
76. B - Single Responsibility
77. B - Negative Testing
78. B - Version Control
79. B - Approved reference
80. B - External Entity
81. B - Meets specs
82. A - E-N+2P (10-7+2=5)
83. C - Predictive
84. B - Public
85. A - Private
86. B - System Models/SRS
87. B - Scrum
88. B - Poorly understood reqs
89. B - Calls module under test
90. B - Restoration after fail
91. B - Process Maturity
92. C - Modularity
93. A - Inspection
94. B - Debugging
95. A - Probability of no fail
96. C - Functional
97. C - Content
98. B - Handling errors
99. B - Customer needs
100. B - Lifeline
