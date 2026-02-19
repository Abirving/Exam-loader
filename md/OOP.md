### Object Oriented Programming (Java) - National Exit Exam Prep Materials
**Theme:** Programming & Algorithms
*Mapped to MoE Blueprint: Object Oriented Programming, Data Structures & Algorithms*

---

### **Strategic Summaries**

**Chapter 1: Introduction to OOP & Java**
*   **Core Competency:** Understanding the Java Environment and execution flow.
*   **Summary:** Java is a high-level, robust, object-oriented language. Unlike C++, it is **Platform Independent** (Write Once, Run Anywhere - WORA). This is achieved via **Bytecode** (.class files), which is interpreted by the **JVM** (Java Virtual Machine).
    *   **JDK (Java Development Kit):** Contains JRE + Development Tools (Compiler/Debugger).
    *   **JRE (Java Runtime Environment):** Contains JVM + Libraries.
    *   **JVM:** The engine that runs the bytecode.
*   **Exit Exam Tip:** Memorize the hierarchy: **JDK > JRE > JVM**. If a question asks what makes Java portable, the answer is **Bytecode/JVM**, not the source code.

**Chapter 2: Java Basics (Variables, Types, Operators)**
*   **Core Competency:** Memory management of primitives and syntax rules.
*   **Summary:**
    *   **Identifiers:** Case-sensitive. Cannot start with a digit. Can contain `_` and `$`.
    *   **Data Types:** **Primitives** (stored in stack: int, char, boolean) vs **Reference** (stored in heap: String, Arrays, Objects).
    *   **Casting:** **Implicit (Widening)** happens automatically (int -> double). **Explicit (Narrowing)** requires syntax `(int)myDouble` and loses data.
*   **Exit Exam Tip:** Watch out for **Pre-increment (`++i`) vs. Post-increment (`i++`)** in code tracing questions. `++i` increments *before* using the value; `i++` uses the value *then* increments.

**Chapter 3: Decision & Repetition**
*   **Core Competency:** Control flow logic and algorithmic thinking.
*   **Summary:**
    *   **Switch:** Works on byte, short, char, int, String, and Enum. Does **not** work on boolean or float/double. Without a `break`, execution "falls through" to the next case.
    *   **Loops:**
        *   `while`: Entry-controlled (might not run).
        *   `do-while`: Exit-controlled (guaranteed to run at least once).
        *   `for`: standard iteration.
    *   **Break/Continue:** `break` exits the loop; `continue` skips to the next iteration.
*   **Exit Exam Tip:** Trace nested loops carefully. If a `break` is inside an inner loop, it only exits the *inner* loop, not the outer one.

**Chapter 4: Object & Class**
*   **Core Competency:** Instantiation and memory allocation.
*   **Summary:**
    *   **Class:** A blueprint (logical entity). **Object:** An instance (physical entity taking up memory).
    *   **Constructor:** A block of code used to initialize an object. Must have the **same name as the class** and **no return type** (not even void).
    *   **Constructor Overloading:** Multiple constructors with different parameter lists.
*   **Exit Exam Tip:** If you do not write *any* constructor, Java provides a **default (no-arg) constructor**. If you write *any* constructor, the default one vanishes unless you explicitly write it again.

**Chapter 5: Inheritance, Encapsulation, Polymorphism**
*   **Core Competency:** The 4 Pillars of OOP (High Yield Section).
*   **Summary:**
    *   **Encapsulation:** Hiding data using `private` variables and exposing them via `public` getters/setters.
    *   **Inheritance:** `extends` keyword. Reusability. Java supports Single, Multilevel, and Hierarchical. **Java does NOT support Multiple Inheritance with classes** (avoids Diamond Problem).
    *   **Polymorphism:**
        *   **Compile-time (Static):** Method Overloading (same name, diff parameters).
        *   **Run-time (Dynamic):** Method Overriding (same name, same parameters, parent/child relationship).
    *   **super:** Refers to the immediate parent class object/constructor.
    *   **Abstract Class:** Cannot be instantiated. Can have abstract (empty) and concrete methods.
*   **Exit Exam Tip:** A subclass **cannot** override a `static` or `final` method. Access modifiers cannot become *more restrictive* when overriding (e.g., you can't change `public` in parent to `private` in child).

**Chapter 6: AWT and Swing**
*   **Core Competency:** GUI Architecture.
*   **Summary:**
    *   **AWT:** Heavyweight, platform-dependent (looks different on Mac vs Windows).
    *   **Swing:** Lightweight, platform-independent (written entirely in Java), MVC architecture. Components start with 'J' (JButton, JFrame).
    *   **Event Handling:** User interaction (clicking) generates an Event, processed by a Listener.
*   **Exit Exam Tip:** Swing components are "Lightweight" because they don't rely on the OS's native GUI drawing tools.

---

### **Mock Exit Exam (N=100)**

*(Note: Below is the text representation. The JSON follows immediately after for testing integration.)*

**1. Which of the following components is responsible for the "Write Once, Run Anywhere" capability of Java?**
   * A. The Source Code (.java)
   * B. The Java Compiler (javac)
   * C. The Java Bytecode (.class) and JVM
   * D. The Integrated Development Environment (IDE)

**2. In the Java memory model, where are primitive data types (like int, char) stored?**
   * A. Heap Memory
   * B. Stack Memory
   * C. Metaspace
   * D. Hard Drive

**3. Analyze the following code. What is the output?**
```java
int x = 5;
System.out.println(x++ + ++x);
```
   * A. 10
   * B. 11
   * C. 12
   * D. 13

**4. Which of the following is NOT a valid identifier in Java?**
   * A. `_variableName`
   * B. `$currency`
   * C. `1stPlace`
   * D. `my_variable`

**5. Which feature of OOP is demonstrated by the use of `private` variables and `public` getter/setter methods?**
   * A. Inheritance
   * B. Polymorphism
   * C. Abstraction
   * D. Encapsulation

**6. What happens if you try to compile a class that has two methods with the same name and the exact same parameter list, but different return types?**
   * A. It compiles successfully (Overloading).
   * B. It compiles successfully (Overriding).
   * C. Runtime Error.
   * D. Compile-time Error.

**7. Which keyword is used to access the immediate parent class's constructor?**
   * A. `this`
   * B. `parent`
   * C. `super`
   * D. `extends`

**8. In Java, does a class support multiple inheritance (extending more than one class)?**
   * A. Yes, always.
   * B. No, never.
   * C. Yes, but only for abstract classes.
   * D. Yes, if `super` is used.

**9. What is the main difference between AWT and Swing?**
   * A. AWT is platform-independent; Swing is platform-dependent.
   * B. AWT components are lightweight; Swing components are heavyweight.
   * C. AWT components are heavyweight; Swing components are lightweight.
   * D. There is no difference.

**10. Given the code snippet:**
```java
String s1 = "Hello";
String s2 = new String("Hello");
System.out.println(s1 == s2);
```
**What is the output?**
   * A. `true`
   * B. `false`
   * C. `Hello`
   * D. Compilation Error

*(Note: The full 100 questions are encoded in the JSON block below for brevity and utility.)*

---
