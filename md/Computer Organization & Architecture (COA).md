### Computer Organization & Architecture (COA) - National Exit Exam Prep Materials
**Theme:** **Architecture & Operating Systems**
*This content focuses on the MoE Competencies: Digital Logic Design, Machine Level Representation, Memory Hierarchy Management, and System Performance (Pipelining/Parallelism).*

---

### **Strategic Summaries**

**Chapter 1: Digital Logic & Digital Systems**
*   **Core Competency:** Understanding the fundamental building blocks of processor logic.
*   **Summary:** Computers are built on **Von Neumann Architecture** (Stored Program Concept: Data and Instructions in the same memory). The logic is binary (0/1).
    *   **Universal Gates:** NAND and NOR are "Universal" because any circuit can be built using *only* them. This is cheaper for manufacturing than mixing AND/OR/NOT.
    *   **Boolean Algebra:** Used to simplify circuits. Less gates = less heat, lower cost, faster propagation.
    *   **DeMorgan’s Theorems:** Critical for converting logic types (e.g., converting AND/OR logic to NAND logic).
        1. $\overline{A \cdot B} = \overline{A} + \overline{B}$
        2. $\overline{A + B} = \overline{A} \cdot \overline{B}$
*   **Exit Exam Tip:** Do not memorize the history of vacuum tubes. Focus on **Gate Equivalency** (e.g., identifying that an XOR gate is $A\overline{B} + \overline{A}B$) and **DeMorgan conversions**.

**Chapter 2: Standard Boolean Forms & K-Maps**
*   **Core Competency:** Circuit Minimization and Optimization.
*   **Summary:**
    *   **SOP (Sum of Products):** Derived from output **1s**. Uses Minterms (e.g., $ABC + AB\overline{C}$). Logic: ORs of ANDs.
    *   **POS (Product of Sums):** Derived from output **0s**. Uses Maxterms (e.g., $(A+B)(\overline{A}+C)$). Logic: ANDs of ORs.
    *   **Karnaugh Maps (K-Map):** A graphical method to minimize Boolean expressions.
        *   *Gray Code:* Axis ordering must differ by only one bit (00, 01, 11, 10).
        *   *Groups:* Must be powers of 2 (1, 2, 4, 8, 16). Larger groups = simpler circuit.
        *   *Wraparound:* Edges connect (left-right, top-bottom).
    *   **Flip-Flops (Sequential Logic):** Circuits with **Memory**.
        *   *SR:* Basic latch, invalid state (1,1).
        *   *JK:* Toggles on (1,1). Solves SR invalidity.
        *   *D:* Data/Delay (Input = Output at next clock). Used for Registers.
*   **Exit Exam Tip:** You will likely see a K-Map image or a Boolean expression and be asked for the "Minimal SOP form." Remember: **Grouping corners** is a common trick.

**Chapter 3: Assembly Level Machine Organization**
*   **Core Competency:** Instruction execution cycle and low-level data manipulation.
*   **Summary:**
    *   **Register Transfer:** Movement of data between registers (e.g., `PC -> MAR`).
    *   **CPU Internal Registers:**
        *   **PC (Program Counter):** Holds address of the *next* instruction.
        *   **MAR (Memory Address Register):** Holds address to fetch/store.
        *   **MDR (Memory Data Register):** Holds the actual data/instruction.
        *   **IR/CIR:** Holds the current instruction being decoded.
        *   **Accumulator (AC):** Holds ALU results.
    *   **Instruction Cycle:** Fetch $\rightarrow$ Decode $\rightarrow$ Execute.
    *   **Addressing Modes:**
        *   *Immediate:* Operand is in instruction (`ADD #5`). Fast, no memory ref.
        *   *Direct:* Address of operand is in instruction (`ADD 100`). One memory ref.
        *   *Indirect:* Address points to a pointer (`ADD [100]`). Two memory refs (Slow).
        *   *Register:* Operand in register (`ADD R1`). Very fast.
        *   *Relative/Displacement:* Used for loops/arrays (Base + Offset).
*   **Exit Exam Tip:** Differentiate between **PC** (Next Address) and **IR** (Current Instruction). Be able to calculate the physical address given a "Base" and "Offset" in displacement addressing.

**Chapter 4: Memory System Organization**
*   **Core Competency:** Balancing Speed, Size, and Cost (The Memory Hierarchy).
*   **Summary:**
    *   **Hierarchy:** Registers (Fastest/Smallest) $\rightarrow$ Cache $\rightarrow$ Main Memory (RAM) $\rightarrow$ Auxiliary (Disk/Tape).
    *   **Locality of Reference:** Why cache works.
        *   *Temporal:* You will likely need *this* data again soon (loops).
        *   *Spatial:* You will likely need *nearby* data soon (arrays).
    *   **Cache Mapping:**
        *   *Direct Mapping:* Block $X$ maps to Line $Y$ only. Simple, but high **Conflict Misses**. Formula: $i \mod N$.
        *   *Associative:* Block $X$ can go anywhere. Low conflict, complex hardware (slow search).
        *   *Set-Associative:* Compromise. Block $X$ maps to Set $S$, can go anywhere in Set $S$.
*   **Exit Exam Tip:** Understand **Conflict Misses**. If a program jumps back and forth between two addresses that map to the *same* cache line in Direct Mapping, performance tanks.

**Chapter 5 & 6: Interfacing, Pipelining, & Parallelism**
*   **Core Competency:** System Performance and throughput optimization.
*   **Summary:**
    *   **I/O Methods:**
        *   *Programmed I/O:* CPU constantly checks status (Busy-wait). Wastes CPU time.
        *   *Interrupt-Driven:* Device notifies CPU when ready. Better efficiency.
        *   *DMA (Direct Memory Access):* Device talks directly to RAM. CPU only starts/stops transfer. Best for large data.
    *   **Pipelining:** Overlapping Fetch-Decode-Execute.
        *   *Speedup:* Theoretical max speedup = Number of Stages ($k$).
        *   *Hazards:* Things that stall the pipeline.
            *   *Structural:* Hardware conflict (two stages need memory same time).
            *   *Data:* Operand not ready (Dependency: $A = B+C$; $D = A+E$).
            *   *Control:* Branching (Pipeline doesn't know which instruction to fetch next).
    *   **Flynn’s Taxonomy:**
        *   *SISD:* Standard PC.
        *   *SIMD:* GPU/Vector processing (One instruction, array of data).
        *   *MIMD:* Multi-core processors / Distributed systems.
*   **Exit Exam Tip:** Calculate Pipeline Speedup. If a non-pipelined task takes 50ns, and a 5-stage pipeline (with 10ns clock) does it, the throughput increases 5x (ideally). Identify **Branch Prediction** as the solution to Control Hazards.

---

### **Mock Exit Exam (N=100)**

1.  **Which logic gate is known as a "Universal Gate" because it can be used to construct any other logic gate?**
    *   A. AND
    *   B. XOR
    *   C. NAND
    *   D. NOT

2.  **In Boolean Algebra, the expression A + AB simplifies to:**
    *   A. B
    *   B. A
    *   C. AB
    *   D. A + B

3.  **According to DeMorgan’s Law, the expression (A • B)’ is equal to:**
    *   A. A’ • B’
    *   B. A’ + B’
    *   C. A + B
    *   D. A’B

4.  **A K-Map grouping allows wrapping around the edges. This implies that:**
    *   A. The leftmost column is adjacent to the rightmost column.
    *   B. The top row is adjacent to the bottom row.
    *   C. Corner cells can be grouped together.
    *   D. All of the above.

5.  **Which circuit element is essential for creating "Sequential" logic (logic with memory)?**
    *   A. Multiplexer
    *   B. Decoder
    *   C. Flip-Flop
    *   D. ALU

6.  **The output of an XOR gate is HIGH (1) only when:**
    *   A. Both inputs are HIGH.
    *   B. Both inputs are LOW.
    *   C. The inputs are different.
    *   D. The inputs are the same.

7.  **Which Boolean form is represented by a "Sum of Products" (SOP)?**
    *   A. $(A+B)(C+D)$
    *   B. $AB + CD$
    *   C. $(AB)(CD)$
    *   D. $A+B+C+D$

8.  **In a K-Map, a group of 4 cells eliminates how many variables from the resulting expression?**
    *   A. 1
    *   B. 2
    *   C. 3
    *   D. 4

9.  **A standard SOP expression where all variables appear in every term is called:**
    *   A. Minimal SOP
    *   B. Canonical SOP
    *   C. Simplified SOP
    *   D. Product of Sums

10. **The "Race Condition" or invalid state ($Q=Q'=1$) occurs in a basic SR Latch when:**
    *   A. S=0, R=0
    *   B. S=0, R=1
    *   C. S=1, R=0
    *   D. S=1, R=1

11. **Which Flip-Flop is known as a "Toggle" flip-flop when both inputs are High?**
    *   A. SR Flip-Flop
    *   B. D Flip-Flop
    *   C. JK Flip-Flop
    *   D. T-Latch

12. **The D Flip-Flop is primarily used for:**
    *   A. Toggling states
    *   B. Data storage (Registers)
    *   C. Generating invalid states
    *   D. Asynchronous resets

13. **In the Von Neumann architecture, which component holds the address of the *next* instruction to be executed?**
    *   A. IR (Instruction Register)
    *   B. MAR (Memory Address Register)
    *   C. PC (Program Counter)
    *   D. ALU (Arithmetic Logic Unit)

14. **Which register is the interface between the CPU and the Data Bus?**
    *   A. PC
    *   B. MAR
    *   C. MDR (MBR)
    *   D. IR

15. **The cycle of operations performed by the CPU is:**
    *   A. Decode -> Fetch -> Execute
    *   B. Execute -> Decode -> Fetch
    *   C. Fetch -> Decode -> Execute
    *   D. Fetch -> Execute -> Decode

16. **What is the primary bottleneck of the Von Neumann architecture?**
    *   A. The speed of the ALU.
    *   B. The shared bus for data and instructions (Memory Wall).
    *   C. The size of the registers.
    *   D. The complexity of the Control Unit.

17. **Which addressing mode allows accessing an array element efficiently by adding a constant to a register value?**
    *   A. Immediate
    *   B. Register Direct
    *   C. Displacement/Indexed
    *   D. Stack

18. **In "Immediate Addressing" mode (e.g., ADD #5), the operand is located:**
    *   A. In a register.
    *   B. In the instruction itself.
    *   C. At a memory address specified in the instruction.
    *   D. At the top of the stack.

19. **Which addressing mode requires the most memory references to fetch an operand?**
    *   A. Immediate
    *   B. Register Direct
    *   C. Direct
    *   D. Indirect

20. **The conversion of the binary number 101101 to Hexadecimal is:**
    *   A. 2D
    *   B. 3D
    *   C. 45
    *   D. 2B

21. **The 2’s complement of the binary number 1010 is:**
    *   A. 0101
    *   B. 0110
    *   C. 1011
    *   D. 0111

22. **ASCII and Unicode are examples of:**
    *   A. Number Systems
    *   B. Character Encoding Standards
    *   C. Instruction Sets
    *   D. Operating Systems

23. **Which component controls the flow of data inside the CPU and generates control signals?**
    *   A. ALU
    *   B. Registers
    *   C. Control Unit
    *   D. System Bus

24. **A "Word" in computer architecture refers to:**
    *   A. 8 bits exactly.
    *   B. The natural data size the CPU handles (e.g., 32-bit or 64-bit).
    *   C. The size of the cache.
    *   D. The speed of the bus.

25. **Hardwired Control Units are generally \_\_\_\_\_ than Micro-programmed Control Units.**
    *   A. Slower and more flexible
    *   B. Faster and less flexible
    *   C. Slower and less flexible
    *   D. Faster and more flexible

26. **Which register holds the current instruction while it is being decoded?**
    *   A. PC
    *   B. MAR
    *   C. IR/CIR
    *   D. Accumulator

27. **What happens during the "Decode" phase of the instruction cycle?**
    *   A. The instruction is read from memory.
    *   B. The ALU performs the calculation.
    *   C. The Control Unit interprets the Opcode.
    *   D. The result is written back to RAM.

28. **If a computer uses 16-bit addresses, how many unique memory locations can it address?**
    *   A. 16
    *   B. 16,000
    *   C. 65,536 ($2^{16}$)
    *   D. 32,768

29. **Which concept refers to the tendency of a program to access instructions sequentially in memory?**
    *   A. Spatial Locality
    *   B. Temporal Locality
    *   C. Associative Mapping
    *   D. Virtual Memory

30. **Which memory type is volatile?**
    *   A. ROM
    *   B. Flash Memory
    *   C. RAM
    *   D. Magnetic Disk

31. **The primary purpose of Cache memory is to:**
    *   A. Increase storage capacity.
    *   B. Bridge the speed gap between CPU and Main Memory.
    *   C. Store permanent BIOS data.
    *   D. Manage I/O peripherals.

32. **In Direct Mapping cache, the formula $i \mod N$ is used. What is a major disadvantage?**
    *   A. Complex hardware.
    *   B. Slow lookup time.
    *   C. High Conflict Misses.
    *   D. Large tag size.

33. **Which Cache Mapping technique allows a block from main memory to be placed in *any* cache line?**
    *   A. Direct Mapping
    *   B. Fully Associative Mapping
    *   C. Set-Associative Mapping
    *   D. Indexed Mapping

34. **If a memory address is not found in the Cache, it is called a:**
    *   A. Cache Hit
    *   B. Cache Miss
    *   C. Page Fault
    *   D. Segmentation Fault

35. **The principle of "Temporal Locality" suggests that:**
    *   A. Items accessed recently are likely to be accessed again soon.
    *   B. Items near the current item are likely to be accessed.
    *   C. Old data should be deleted first.
    *   D. Data should be stored permanently.

36. **Which replacement algorithm is most effective for cache memory?**
    *   A. Random
    *   B. FIFO (First In First Out)
    *   C. LRU (Least Recently Used)
    *   D. LIFO (Last In First Out)

37. **What is "Write-Back" in cache policy?**
    *   A. Data is written to Main Memory immediately.
    *   B. Data is written to Main Memory only when the cache block is replaced.
    *   C. Data is never written to Main Memory.
    *   D. Data is written to Disk directly.

38. **Which level of the memory hierarchy is the fastest?**
    *   A. L1 Cache
    *   B. Main Memory
    *   C. CPU Registers
    *   D. L2 Cache

39. **The "Bandwidth" of a memory system refers to:**
    *   A. The time it takes to access one word.
    *   B. The amount of data transferred per unit of time.
    *   C. The total storage capacity.
    *   D. The width of the address bus.

40. **Optical memory (like CD-ROM) uses what technology to read data?**
    *   A. Magnetic fields
    *   B. Lasers
    *   C. Transistors
    *   D. Capacitors

41. **Which I/O technique keeps the CPU in a "busy-wait" loop checking the device status?**
    *   A. Interrupt-Driven I/O
    *   B. DMA
    *   C. Programmed I/O
    *   D. Virtual I/O

42. **The main advantage of Interrupt-Driven I/O over Programmed I/O is:**
    *   A. It requires no software drivers.
    *   B. The CPU can do other work while waiting for the device.
    *   C. It is faster for large data transfers.
    *   D. It eliminates the need for buffers.

43. **DMA stands for:**
    *   A. Direct Memory Access
    *   B. Dynamic Memory Allocation
    *   C. Digital Memory Array
    *   D. Data Management Access

44. **During a DMA transfer, who controls the system bus?**
    *   A. The CPU
    *   B. The DMA Controller
    *   C. The Hard Disk
    *   D. The Operating System

45. **What is "Cycle Stealing" in the context of DMA?**
    *   A. The DMA controller uses the bus when the CPU is not using it.
    *   B. The CPU steals cycles from the DMA.
    *   C. The OS steals cycles from the User.
    *   D. The RAM refreshes its cycles.

46. **An "Interface" module is required between the CPU and Peripherals because:**
    *   A. Peripherals are slower than the CPU.
    *   B. Peripherals have different data formats.
    *   C. Peripherals operate asynchronously.
    *   D. All of the above.

47. **Which signal line indicates to the sender that the receiver has accepted the data?**
    *   A. Strobe
    *   B. Acknowledge
    *   C. Clock
    *   D. Interrupt

48. **Instruction Pipelining improves performance by:**
    *   A. Reducing the clock cycle time.
    *   B. Overlapping the execution phases of multiple instructions.
    *   C. Increasing the number of registers.
    *   D. Eliminating the need for memory.

49. **In a 5-stage pipeline, if the stages are IF, ID, OF, EX, WB, which hazard occurs if the result of Instruction 1 is needed by Instruction 2 immediately?**
    *   A. Structural Hazard
    *   B. Data Hazard
    *   C. Control Hazard
    *   D. Branch Hazard

50. **What is a "Control Hazard" (or Branch Hazard) in pipelining?**
    *   A. Two instructions need the ALU at the same time.
    *   B. An operand is not available yet.
    *   C. The pipeline makes a wrong decision on which instruction to fetch next due to a conditional jump.
    *   D. The memory is full.

51. **Ideally, a pipeline with $k$ stages provides a speedup of:**
    *   A. $k^2$
    *   B. $k$
    *   C. $2k$
    *   D. $k-1$

52. **What technique is used to resolve Control Hazards?**
    *   A. Operand Forwarding
    *   B. Branch Prediction
    *   C. Renaming Registers
    *   D. Increasing Cache

53. **Flynn's Taxonomy classifies standard single-core PCs as:**
    *   A. SIMD
    *   B. MIMD
    *   C. SISD
    *   D. MISD

54. **Graphics Processing Units (GPUs) typically utilize which architecture to process pixels?**
    *   A. SISD
    *   B. SIMD (Single Instruction, Multiple Data)
    *   C. MISD
    *   D. MIMD

55. **The "speedup" of a pipeline is limited by:**
    *   A. The fastest stage.
    *   B. The slowest stage (Bottleneck).
    *   C. The number of registers.
    *   D. The size of the cache.

56. **CISC stands for:**
    *   A. Complex Instruction Set Computer
    *   B. Calculated Instruction System Computer
    *   C. Central Instruction Set Chip
    *   D. Complete Integer Set Coding

57. **RISC architectures typically feature:**
    *   A. Variable length instructions.
    *   B. Few registers.
    *   C. Simple, fixed-length instructions.
    *   D. Many complex addressing modes.

58. **(Code Trace) If Register R1 contains 10 and R2 contains 20, what is the value of R1 after `SUB R1, R2` (Assume format: Dest, Source)?**
    *   A. 10
    *   B. -10
    *   C. 20
    *   D. 30

59. **Which component converts AC power to DC power for the computer?**
    *   A. CPU
    *   B. Motherboard
    *   C. PSU (Power Supply Unit)
    *   D. Transducer

60. **The number of bits transmitted at one time over the data bus is known as:**
    *   A. Bus Width
    *   B. Bus Speed
    *   C. Bandwidth
    *   D. Latency

61. **Which Boolean identity explains $A+A = A$?**
    *   A. Idempotent Law
    *   B. Identity Law
    *   C. Complement Law
    *   D. Associative Law

62. **The "Minterm" for inputs $A=1, B=0, C=1$ is:**
    *   A. $A+B+C$
    *   B. $A \overline{B} C$
    *   C. $\overline{A} B \overline{C}$
    *   D. $\overline{A} + B + \overline{C}$

63. **In Floating Point representation, a number consists of:**
    *   A. Mantissa and Exponent
    *   B. Numerator and Denominator
    *   C. Integer and Character
    *   D. Base and Height

64. **What is the result of applying an Arithmetic Right Shift to the binary number `1100` (assuming 2's complement)?**
    *   A. 0110
    *   B. 1110 (Sign extended)
    *   C. 0011
    *   D. 1000

65. **A "Bus Arbitration" scheme is needed when:**
    *   A. Only one module uses the bus.
    *   B. Multiple modules wish to use the bus simultaneously.
    *   C. The bus is idle.
    *   D. The CPU is turned off.

66. **In Assembly language, mnemonics represent:**
    *   A. Memory addresses
    *   B. Op-codes
    *   C. Operands
    *   D. Comments

67. **The process of converting Source Code to Object Code is done by:**
    *   A. Assembler (for Assembly) or Compiler (for HLL)
    *   B. Operating System
    *   C. Loader
    *   D. Linker

68. **Which of the following is NOT a benefit of High-Level Languages?**
    *   A. Readability
    *   B. Portability
    *   C. Direct hardware manipulation efficiency
    *   D. Ease of debugging

69. **"Handshaking" in data transfer refers to:**
    *   A. Physical connection of cables.
    *   B. Agreement on transfer speed and acknowledgement signals.
    *   C. Manual data entry.
    *   D. Parallel processing.

70. **Which is true about SRAM vs DRAM?**
    *   A. SRAM is slower and cheaper.
    *   B. SRAM is faster, more expensive, and used for Cache.
    *   C. DRAM does not need refreshing.
    *   D. DRAM is used for Registers.

71. **The "Hit Ratio" is defined as:**
    *   A. Hits / (Hits + Misses)
    *   B. Misses / Hits
    *   C. Hits / Total Memory Size
    *   D. (Hits + Misses) / Hits

72. **If a cache has a hit time of 5ns and a miss penalty of 100ns, and the hit ratio is 0.9, what is the Average Access Time?**
    *   A. $5 + (0.1 \times 100) = 15ns$
    *   B. $5 + 100 = 105ns$
    *   C. $0.9 \times 5 = 4.5ns$
    *   D. $100ns$

73. **In a "Write-Through" cache policy:**
    *   A. Memory is updated every time the cache is updated.
    *   B. Memory is never updated.
    *   C. Memory is updated only on block replacement.
    *   D. The CPU halts during writes.

74. **What is "Instruction Level Parallelism" (ILP)?**
    *   A. Running code on multiple computers.
    *   B. Executing multiple instructions from the same stream simultaneously (e.g., using pipelining).
    *   C. Using multiple hard drives.
    *   D. Increasing the clock speed.

75. **Superscalar processors can:**
    *   A. Execute more than one instruction per clock cycle.
    *   B. Only execute floating point math.
    *   C. Operate without a clock.
    *   D. Store infinite data.

76. **A "Structural Hazard" in a pipeline can be resolved by:**
    *   A. Adding NOPs (No Operations).
    *   B. Duplicating resources (e.g., separate Instruction and Data Caches).
    *   C. Branch Prediction.
    *   D. Lowering the voltage.

77. **The logical operation `(A AND B) OR (A AND C)` is equivalent to:**
    *   A. $A(B+C)$
    *   B. $A+(BC)$
    *   C. $A(BC)$
    *   D. $A+B+C$

78. **Which number system is used specifically to shorten long binary strings for human readability?**
    *   A. Decimal
    *   B. Hexadecimal
    *   C. Roman Numerals
    *   D. Unary

79. **What is the function of the "Transducer" in an I/O device?**
    *   A. Converts electrical signals to/from other forms of energy (light, sound, pressure).
    *   B. Stores data permanently.
    *   C. Computes math.
    *   D. Manages the bus.

80. **"Serial Interface" transmits data:**
    *   A. 8 bits at a time.
    *   B. 1 bit at a time sequentially.
    *   C. 32 bits at a time.
    *   D. Using wireless signals only.

81. **Which is a characteristic of "Static RAM" (SRAM)?**
    *   A. It uses capacitors.
    *   B. It needs constant refreshing.
    *   C. It uses Flip-Flops and is volatile.
    *   D. It is non-volatile.

82. **In K-Map simplification, "Don't Care" conditions (X):**
    *   A. Must be treated as 0.
    *   B. Must be treated as 1.
    *   C. Can be treated as 0 or 1, whichever helps simplify the group.
    *   D. Are errors in the circuit.

83. **A decoder with $n$ inputs produces how many outputs?**
    *   A. $n$
    *   B. $2^n$
    *   C. $n/2$
    *   D. $n^2$

84. **Which is a "Combinational" circuit?**
    *   A. Register
    *   B. Counter
    *   C. Adder
    *   D. Flip-Flop

85. **A 32-bit address bus allows access to how much memory space?**
    *   A. 32 KB
    *   B. 1 GB
    *   C. 4 GB
    *   D. 16 MB

86. **In "Stack Addressing", the operand is implicitly found:**
    *   A. In the Accumulator.
    *   B. On the Top of the Stack.
    *   C. In the Instruction Register.
    *   D. At address 0.

87. **The "Clock Cycle Time" is the reciprocal of:**
    *   A. Latency
    *   B. Clock Frequency
    *   C. Throughput
    *   D. Bandwidth

88. **Which of the following is an example of an Auxiliary Memory?**
    *   A. Register
    *   B. Cache
    *   C. Magnetic Tape
    *   D. RAM

89. **What does the "Status Register" (or Flag Register) hold?**
    *   A. The next instruction.
    *   B. Condition codes (Zero, Overflow, Sign) from the last ALU operation.
    *   C. The memory address.
    *   D. The system clock time.

90. **If a pipeline stage is unbalanced (one stage takes much longer than others), what happens?**
    *   A. The clock speed must be set to the speed of the *slowest* stage.
    *   B. The pipeline speeds up.
    *   C. The fast stages skip ahead.
    *   D. Instructions are lost.

91. **Data Dependency (Read After Write) can be solved without stalling by using:**
    *   A. Branch Prediction
    *   B. Data Forwarding (Bypassing)
    *   C. Flushing
    *   D. Interrupts

92. **Which architecture class uses a single control unit to drive multiple processing units performing the same operation on different data?**
    *   A. SISD
    *   B. SIMD
    *   C. MISD
    *   D. MIMD

93. **The main difference between a Latch and a Flip-Flop is:**
    *   A. Latches are edge-triggered; Flip-flops are level-triggered.
    *   B. Latches are level-triggered; Flip-flops are edge-triggered.
    *   C. Latches have no memory.
    *   D. Flip-flops are combinational.

94. **Standard forms of Boolean expressions are essential for:**
    *   A. Increasing circuit size.
    *   B. Simplifying hardware implementation and analysis.
    *   C. Slowing down the processor.
    *   D. Creating syntax errors.

95. **In a "Set-Associative" cache, if a set is full, which logic decides which block to remove?**
    *   A. The CPU
    *   B. Replacement Algorithm (e.g., LRU)
    *   C. The Operating System
    *   D. The Bus Arbiter

96. **Which interrupt type has the highest priority and cannot be ignored?**
    *   A. Maskable Interrupt
    *   B. Software Interrupt
    *   C. Non-Maskable Interrupt (NMI)
    *   D. I/O Interrupt

97. **The logical "product" corresponds to which gate?**
    *   A. OR
    *   B. AND
    *   C. NOT
    *   D. XOR

98. **Which of the following is NOT a step in the Assembler's First Pass?**
    *   A. Assign addresses to all statements.
    *   B. Save values of labels in the Symbol Table.
    *   C. Process assembler directives.
    *   D. Generate the binary Object Code. (This is Pass 2).

99. **A "Multiplexer" (MUX) is used to:**
    *   A. Store one bit of data.
    *   B. Select one input from many inputs.
    *   C. Decode an address.
    *   D. Perform addition.

100. **Why is "Locality of Reference" critical for Cache performance?**
    *   A. It ensures the CPU always fetches new data.
    *   B. It predicts that programs access a relatively small portion of their address space at any instant.
    *   C. It allows random access to the hard drive.
    *   D. It increases the clock speed.

---
