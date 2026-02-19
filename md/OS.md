### Operating Systems - National Exit Exam Prep Materials
**Theme:** Architecture & Operating Systems (Primary), Programming & Algorithms (Secondary)

**Strategic Summaries**

**Chapter 1: Introduction to Operating Systems**
*   **Core Competency:** Understanding the OS as a resource manager and the hardware-software interface (Kernel vs. User mode).
*   **Summary:** The OS acts as an intermediary between the user and hardware. Critical concepts include the **Dual-Mode Operation** (User Mode vs. Kernel Mode), which protects the system via "Mode Bits" (0 for Kernel, 1 for User). **System Calls** are the bridge for user apps to request kernel services. **Interrupts** are hardware signals to the CPU to stop current activities, while **Traps** are software-generated interrupts (errors like division by zero).
*   **Exit Exam Tip:** Focus on **Dual-Mode Operation**. Questions often ask *how* the OS protects itself. The answer usually involves the transition from User to Kernel mode via System Calls or Interrupts. Know that the **Bootstrap program** (firmware) initializes the system.

**Chapter 2: Process Management & Threads**
*   **Core Competency:** Analyzing process lifecycle, memory layout, and concurrency issues.
*   **Summary:** A process is a program in execution (Active entity). Its memory layout includes **Stack** (local variables, function calls), **Heap** (dynamic memory), **Data** (global variables), and **Text** (code). The **PCB (Process Control Block)** stores the Program Counter (PC), registers, and state.
    *   **Context Switching:** Saving the state of the old process and loading the new one (pure overhead).
    *   **Process Creation:** `fork()` creates a child process. Returns 0 to the child, and PID > 0 to the parent.
    *   **Threads:** "Lightweight processes." **User-Level Threads** are faster (no kernel intervention) but if one blocks, the whole process blocks. **Kernel-Level Threads** are slower but handle blocking better.
    *   **Synchronization:** **Race Conditions** occur when shared data is accessed concurrently. The **Critical Section** must satisfy Mutual Exclusion, Progress, and Bounded Waiting.
*   **Exit Exam Tip:** Memorize the `fork()` return values. Expect code snippets asking "How many processes are created?" (Formula: $2^n$). Distinguish between **Zombie** (terminated but parent hasn't waited) and **Orphan** (parent terminated, child running) processes.

**Chapter 3: CPU Scheduling**
*   **Core Competency:** Calculating scheduling metrics (Waiting Time, Turnaround Time) and selecting algorithms based on system needs.
*   **Summary:**
    *   **FCFS:** Simple, but suffers from the **Convoy Effect** (short jobs wait for long jobs).
    *   **SJF (Shortest Job First):** Optimal for minimizing Average Waiting Time but hard to implement (requires predicting burst time).
    *   **Round Robin (RR):** Best for Time-Sharing systems. Performance depends on **Time Quantum** (Too large = FCFS; Too small = excessive Context Switching).
    *   **Multilevel Feedback Queue:** Allows processes to move between queues (Aging prevents starvation).
*   **Exit Exam Tip:** You *will* likely be asked to calculate Average Waiting Time. Remember: **Turnaround Time = Exit Time - Arrival Time** and **Waiting Time = Turnaround Time - Burst Time**.

**Chapter 5: Memory Management**
*   **Core Competency:** Virtual memory, address translation, and handling fragmentation.
*   **Summary:**
    *   **MMU (Memory Management Unit):** Hardware mapping **Logical Address** (CPU view) to **Physical Address** (RAM view).
    *   **Fragmentation:** **Internal** (wasted space *inside* a partition, common in Fixed Partitioning). **External** (total space exists but is not contiguous, common in Dynamic Partitioning).
    *   **Paging:** Solves External Fragmentation by dividing memory into fixed-size **Frames** and processes into **Pages**.
    *   **Segmentation:** Logical division (Code, Stack, Data) corresponding to user view.
    *   **Thrashing:** High paging activity where CPU utilization drops because it spends all time swapping pages.
*   **Exit Exam Tip:** Understand that **Compaction** solves external fragmentation. Know that **Paging** causes internal fragmentation but solves external fragmentation.

**Lab Manual: Linux Commands & C++ Implementation**
*   **Core Competency:** Practical OS navigation and algorithm implementation.
*   **Summary:**
    *   **Permissions:** `chmod` uses octal (4=Read, 2=Write, 1=Execute). `755` = User(rwx), Group(rx), Other(rx).
    *   **Commands:** `grep` (search), `ps`/`top` (process view), `fork()` implementation.
*   **Exit Exam Tip:** Be ready to translate `rwx-r--r--` into numbers (744) or vice versa.

---

### Mock Exit Exam (N=100)

1.  **Which component of the computer system is responsible for loading the operating system into memory when the power is turned on?**
    *   A. The Kernel
    *   B. The Bootstrap Program
    *   C. The Command Interpreter
    *   D. The System Call

2.  **In a Dual-Mode operation system, what happens when a user application attempts to execute a privileged instruction?**
    *   A. The system switches to Kernel mode and executes it.
    *   B. The hardware traps to the OS and treats it as an illegal instruction.
    *   C. The instruction is ignored, and the process continues.
    *   D. The CPU automatically shuts down to protect hardware.

3.  **A process is transitioning from the "Running" state to the "Ready" state. Which event most likely caused this?**
    *   A. The process finished execution.
    *   B. An I/O request was issued.
    *   C. An interrupt occurred (e.g., time quantum expired).
    *   D. The process is waiting for a child to terminate.

4.  **Consider the C++ memory layout. Where are local variables and function parameters stored during execution?**
    *   A. Heap
    *   B. Stack
    *   C. Data Section
    *   D. Text Section

5.  **What is the specific return value of `fork()` in the child process?**
    *   A. The Process ID of the parent.
    *   B. The Process ID of the child.
    *   C. Zero (0).
    *   D. A negative integer.

6.  **A system is experiencing "Thrashing." What does this indicate about CPU utilization?**
    *   A. CPU utilization is at 100% doing useful work.
    *   B. CPU utilization is low because the system is busy swapping pages.
    *   C. CPU utilization is high due to Deadlock.
    *   D. The Long-Term Scheduler has admitted too few processes.

7.  **In the context of Inter-Process Communication (IPC), which mechanism allows processes to communicate by reading and writing to a specified memory block?**
    *   A. Pipes
    *   B. Sockets
    *   C. Shared Memory
    *   D. Signals

8.  **Which scheduling algorithm results in the minimum average waiting time for a given set of processes?**
    *   A. FCFS
    *   B. Priority Scheduling
    *   C. SJF (Shortest Job First)
    *   D. Round Robin

9.  **You execute the command `chmod 751 myfile.txt`. What permissions are assigned to the Group?**
    *   A. Read, Write, Execute
    *   B. Read and Execute
    *   C. Read and Write
    *   D. Execute only

10. **Internal Fragmentation is most commonly associated with which memory management technique?**
    *   A. Dynamic Partitioning
    *   B. Fixed Partitioning
    *   C. Segmentation
    *   D. Compaction

11. **Which hardware device is responsible for mapping Logical Addresses to Physical Addresses at runtime?**
    *   A. ALU
    *   B. MMU (Memory Management Unit)
    *   C. DMA Controller
    *   D. Cache Memory

12. **In a Round Robin scheduler, what is the effect of making the Time Quantum extremely large (infinite)?**
    *   A. It behaves like SJF.
    *   B. It behaves like FCFS.
    *   C. Context switching overhead becomes maximum.
    *   D. Starvation occurs for short processes.

13. **A process terminates, but its parent has not yet called `wait()`. The process entry remains in the process table. This process is known as a:**
    *   A. Orphan Process
    *   B. Zombie Process
    *   C. Daemon Process
    *   D. Thread

14. **Which condition must be met to solve the Critical Section Problem?**
    *   A. Mutual Exclusion
    *   B. CPU Utilization
    *   C. Throughput Maximization
    *   D. Non-preemption

15. **What is the primary role of the Dispatcher?**
    *   A. Selecting which process to bring from disk to memory.
    *   B. Selecting which process runs next on the CPU.
    *   C. Giving control of the CPU to the process selected by the Short-Term Scheduler.
    *   D. Allocating memory for the process.

16. **Given the code snippet: `fork(); fork(); fork();` How many child processes are created total?**
    *   A. 3
    *   B. 4
    *   C. 7
    *   D. 8

17. **Which Linux command provides a dynamic, real-time view of running processes?**
    *   A. `ps`
    *   B. `top`
    *   C. `kill`
    *   D. `history`

18. **The "Convoy Effect" is a major disadvantage of which scheduling algorithm?**
    *   A. Round Robin
    *   B. SJF
    *   C. FCFS
    *   D. Multilevel Queue

19. **If a process tries to access a page that is not currently in main memory, what occurs?**
    *   A. Segmentation Fault
    *   B. Page Fault
    *   C. System Call
    *   D. Context Switch

20. **Which of the following is NOT contained in the Process Control Block (PCB)?**
    *   A. Program Counter
    *   B. CPU Registers
    *   C. List of Open Files
    *   D. The actual code of the program

21. **User-Level Threads (ULT) have which advantage over Kernel-Level Threads (KLT)?**
    *   A. They can take advantage of multiprocessors better.
    *   B. If one ULT blocks, the others continue running.
    *   C. Context switching between ULTs is faster (no kernel mode switch).
    *   D. The kernel is fully aware of them.

22. **The address generated by the CPU is referred to as the:**
    *   A. Physical Address
    *   B. Logical (Virtual) Address
    *   C. Relocatable Address
    *   D. Absolute Address

23. **Which memory allocation strategy picks the largest hole that is big enough for the process?**
    *   A. First-Fit
    *   B. Best-Fit
    *   C. Worst-Fit
    *   D. Next-Fit

24. **Starvation (Indefinite Blocking) is a common problem in Priority Scheduling. What is the standard solution?**
    *   A. Compaction
    *   B. Aging
    *   C. Swapping
    *   D. Paging

25. **Calculate Waiting Time for P2 using FCFS. Order: P1, P2, P3. Burst Times: P1=10, P2=5, P3=2. Arrival Time for all = 0.**
    *   A. 0
    *   B. 5
    *   C. 10
    *   D. 15

26. **Which system call is used to replace the process's memory space with a new program?**
    *   A. `fork()`
    *   B. `exec()`
    *   C. `wait()`
    *   D. `exit()`

27. **What is the main function of the Long-Term Scheduler?**
    *   A. Context switching the CPU.
    *   B. Controlling the Degree of Multiprogramming.
    *   C. Swapping processes in and out of memory.
    *   D. Handling interrupts.

28. **In Linux, what does the command `ls -l` display?**
    *   A. Hidden files only.
    *   B. Detailed list including permissions, owner, and size.
    *   C. A tree view of directories.
    *   D. The current working directory.

29. **Which component stores dynamically allocated memory (e.g., using `new` or `malloc`)?**
    *   A. Stack
    *   B. Heap
    *   C. Text
    *   D. Registers

30. **What is a "Race Condition"?**
    *   A. When two processes try to occupy the CPU simultaneously.
    *   B. When the outcome of execution depends on the order of access to shared data.
    *   C. When a process runs faster than the OS expects.
    *   D. When a parent process kills a child process.

31. **In paging, where is the mapping between page number and frame number stored?**
    *   A. The Page Table
    *   B. The TLB only
    *   C. The Hard Disk
    *   D. The PCB

32. **A parent process terminates without waiting for its child, leaving the child running. The child is now called:**
    *   A. A Zombie
    *   B. An Orphan
    *   C. A Daemon
    *   D. A Kernel Thread

33. **Which permission set is equivalent to the octal number 644?**
    *   A. `rw-r--r--`
    *   B. `rwx-r-x-r-x`
    *   C. `rw-rw-rw-`
    *   D. `r-xr-xr-x`

34. **Preemptive Scheduling is required for which type of system?**
    *   A. Batch Systems
    *   B. Real-Time Systems and Time-Sharing Systems
    *   C. Simple Sequential Systems
    *   D. BIOS

35. **The time it takes for the dispatcher to stop one process and start another running is known as:**
    *   A. Dispatch Latency
    *   B. Turnaround Time
    *   C. Waiting Time
    *   D. Throughput

36. **Which of the following is true about "Best-Fit" memory allocation?**
    *   A. It allocates the first hole that is big enough.
    *   B. It allocates the smallest hole that is big enough.
    *   C. It produces the largest leftover hole.
    *   D. It requires no searching of the list.

37. **What is the purpose of the `pwd` command in Linux?**
    *   A. Change password.
    *   B. Print Working Directory.
    *   C. Print Word Document.
    *   D. Previous Working Directory.

38. **A situation where process A waits for process B, and process B waits for process A, is called:**
    *   A. Starvation
    *   B. Deadlock
    *   C. Aging
    *   D. Race Condition

39. **In the Multilevel Feedback Queue algorithm, processes can:**
    *   A. Only stay in one queue.
    *   B. Move between queues based on CPU behavior (burst history).
    *   C. Only move to lower priority queues.
    *   D. Never be preempted.

40. **External Fragmentation can be solved by:**
    *   A. Paging
    *   B. Using smaller fixed partitions.
    *   C. Increasing the time quantum.
    *   D. Using Worst-Fit allocation.

41. **Which C++ header is commonly used for implementing vectors in the scheduling lab code?**
    *   A. `<iostream>`
    *   B. `<vector>`
    *   C. `<conio.h>`
    *   D. `<stdio.h>`

42. **The "Medium-Term Scheduler" is primarily responsible for:**
    *   A. CPU scheduling.
    *   B. Job scheduling.
    *   C. Swapping (Moving processes between RAM and Disk).
    *   D. Interrupt handling.

43. **If a process is "I/O Bound", it means:**
    *   A. It spends more time doing computations than I/O.
    *   B. It spends more time doing I/O than computations.
    *   C. It never performs I/O.
    *   D. It causes a deadlock.

44. **Which register holds the address of the next instruction to be executed?**
    *   A. Accumulator
    *   B. Instruction Register
    *   C. Program Counter (PC)
    *   D. Stack Pointer

45. **What is the main advantage of Threads over Processes?**
    *   A. Threads do not share memory.
    *   B. Threads are more secure.
    *   C. Threads are faster to create and switch between (lower overhead).
    *   D. Threads run in kernel mode only.

46. **In Linux, `grep` is used for:**
    *   A. Changing file permissions.
    *   B. Searching for a pattern in a file.
    *   C. Compressing files.
    *   D. Creating directories.

47. **Calculating Turnaround Time (TAT) for a process:**
    *   A. TAT = Waiting Time + Burst Time
    *   B. TAT = Waiting Time - Burst Time
    *   C. TAT = Arrival Time + Burst Time
    *   D. TAT = Response Time + Burst Time

48. **Which OS type is designed for rigid time constraints (e.g., air traffic control)?**
    *   A. Batch OS
    *   B. Time-Sharing OS
    *   C. Real-Time OS
    *   D. Distributed OS

49. **In the lab manual code for FCFS, how are processes usually sorted before calculation?**
    *   A. By Burst Time.
    *   B. By Priority.
    *   C. By Arrival Time.
    *   D. Randomly.

50. **The `sudo` command stands for:**
    *   A. Super User Do
    *   B. Switch User Directory Only
    *   C. System User Do
    *   D. Standard User Do

51. **Logical address space is 2^m and page size is 2^n. The offset is:**
    *   A. m bits
    *   B. n bits
    *   C. m - n bits
    *   D. m + n bits

52. **A "Trap" is:**
    *   A. A hardware interrupt.
    *   B. A software-generated interrupt (exception).
    *   C. A virus.
    *   D. A mode switch error.

53. **Using `cat > file.txt` does what?**
    *   A. Displays the file content.
    *   B. Appends to the file.
    *   C. Creates (or overwrites) a file and accepts user input.
    *   D. Deletes the file.

54. **Which scheduler is invoked most frequently?**
    *   A. Long-Term Scheduler
    *   B. Medium-Term Scheduler
    *   C. Short-Term Scheduler
    *   D. Job Scheduler

55. **If the mode bit is 0, the system is in:**
    *   A. User Mode
    *   B. Kernel Mode
    *   C. Safe Mode
    *   D. Sleep Mode

56. **Compaction is possible only if relocation is:**
    *   A. Static
    *   B. Dynamic (at execution time)
    *   C. Done at compile time
    *   D. Done at load time

57. **In a Multithreaded server, if one kernel-level thread blocks on I/O:**
    *   A. All threads in the process block.
    *   B. The OS can schedule another thread from the same process.
    *   C. The process terminates.
    *   D. The thread becomes a zombie.

58. **The specific area of memory used to store global variables is:**
    *   A. Stack
    *   B. Heap
    *   C. Data Section
    *   D. Text Section

59. **Which command removes a directory in Linux?**
    *   A. `rmdir`
    *   B. `del`
    *   C. `remove`
    *   D. `erase`

60. **SJF Scheduling is a special case of:**
    *   A. FIFO
    *   B. Priority Scheduling (where priority = burst time).
    *   C. Round Robin
    *   D. Multilevel Queue

61. **Which symbol is used to redirect output to a file in Linux (e.g., `ls -l > out.txt`)?**
    *   A. `|`
    *   B. `>`
    *   C. `>>`
    *   D. `<`

62. **If `fork()` returns a negative value, what happened?**
    *   A. The child process was created successfully.
    *   B. The process is a zombie.
    *   C. The creation of the child process failed.
    *   D. It is the parent process.

63. **What is the formula for Throughput?**
    *   A. Total Time / Number of Processes
    *   B. Number of Processes Completed / Time Unit
    *   C. Waiting Time / Burst Time
    *   D. CPU Busy Time / Total Time

64. **Which allocation algorithm produces the most external fragmentation?**
    *   A. Best-Fit
    *   B. First-Fit
    *   C. Worst-Fit
    *   D. Compaction

65. **A "Context Switch" happens when:**
    *   A. A process creates a thread.
    *   B. A process calls a function.
    *   C. The CPU switches from one process to another.
    *   D. A variable is moved from Stack to Heap.

66. **In the Lab Manual C++ code for Priority Scheduling, what data structure is often used to sort processes?**
    *   A. Stack
    *   B. Queue
    *   C. Array/Vector with a sorting algorithm (like Selection Sort).
    *   D. Tree

67. **Memory protection in paging is achieved by:**
    *   A. Protection bits (Valid-Invalid) associated with each frame.
    *   B. The Program Counter.
    *   C. The Mode Bit.
    *   D. The Base Register only.

68. **Which Linux command allows you to view the history of commands used?**
    *   A. `mem`
    *   B. `past`
    *   C. `history`
    *   D. `log`

69. **"Aging" increases the priority of a process based on:**
    *   A. Its burst time.
    *   B. How long it has been waiting in the queue.
    *   C. Its memory usage.
    *   D. The user who owns it.

70. **Which is a non-preemptive scheduling algorithm?**
    *   A. Round Robin
    *   B. Standard FCFS
    *   C. SRTF (Shortest Remaining Time First)
    *   D. Multilevel Feedback Queue

71. **The command `rm -r` is used to:**
    *   A. Remove a file silently.
    *   B. Remove a directory and its contents recursively.
    *   C. Rename a file.
    *   D. Read a file.

72. **What does the Base Register hold in contiguous memory allocation?**
    *   A. The size of the process.
    *   B. The starting physical address of the process.
    *   C. The logical address of the process.
    *   D. The number of pages.

73. **When a process calls `exit()`, what happens to its resources?**
    *   A. They are kept for future use.
    *   B. They are de-allocated and reclaimed by the OS.
    *   C. They are transferred to the child process.
    *   D. They become zombies.

74. **In Round Robin, if the time quantum is 10ms and a process takes 4ms to complete:**
    *   A. The process waits for 6ms.
    *   B. The process releases the CPU immediately after 4ms.
    *   C. The system crashes.
    *   D. The timer interrupt forces a switch at 10ms regardless.

75. **Which command is used to create a new directory?**
    *   A. `mkfile`
    *   B. `mkdir`
    *   C. `newdir`
    *   D. `creat`

76. **Which of the following is an example of a Client-Server IPC implementation?**
    *   A. Sockets
    *   B. Semaphores
    *   C. Critical Sections
    *   D. Registers

77. **What is the "Limit Register" used for?**
    *   A. To point to the beginning of memory.
    *   B. To define the size/range of the process to prevent illegal access.
    *   C. To count the number of processes.
    *   D. To limit the CPU speed.

78. **In C++, `cin >> n` is used for:**
    *   A. Printing output.
    *   B. Taking input from the user.
    *   C. Declaring a variable.
    *   D. Ending the program.

79. **A "System Call" is essentially:**
    *   A. A function call from a user program to the kernel.
    *   B. A call between two user programs.
    *   C. A hardware failure.
    *   D. A compiler directive.

80. **What is the primary benefit of Dynamic Loading?**
    *   A. Faster execution.
    *   B. Better memory-space utilization (unused routines are never loaded).
    *   C. Less CPU usage.
    *   D. No internal fragmentation.

81. **Which command combines (concatenates) files and displays them?**
    *   A. `paste`
    *   B. `cat`
    *   C. `comb`
    *   D. `join`

82. **If a process is in the "Waiting" state, it is likely waiting for:**
    *   A. The CPU.
    *   B. Memory allocation.
    *   C. I/O completion or an event.
    *   D. Compilation.

83. **In the PCB, "Accounting Information" includes:**
    *   A. CPU time used and time limits.
    *   B. Register contents.
    *   C. Program Counter value.
    *   D. Page table pointer.

84. **Which algorithm suffers from "Belady's Anomaly"?**
    *   A. FIFO Page Replacement
    *   B. LRU
    *   C. Optimal
    *   D. Stack-based algorithms

85. **The command `mv file1 file2` does what?**
    *   A. Copies file1 to file2.
    *   B. Renames file1 to file2 (or moves it).
    *   C. Deletes file1.
    *   D. Merges file1 and file2.

86. **What is the definition of "Response Time" in interactive systems?**
    *   A. Time from submission to completion.
    *   B. Time from submission until the first response is produced.
    *   C. Time spent in the ready queue.
    *   D. Time spent in the CPU.

87. **Which memory management scheme supports the user view of memory (functions, objects, stack)?**
    *   A. Paging
    *   B. Segmentation
    *   C. Contiguous Allocation
    *   D. Hashing

88. **The specific code that looks up the interrupt handler in memory is called:**
    *   A. The Dispatcher
    *   B. The Interrupt Vector
    *   C. The PCB
    *   D. The Stack

89. **When using `chmod`, what does the letter `u` stand for?**
    *   A. Unix
    *   B. User (Owner)
    *   C. Update
    *   D. Upload

90. **A "Stub" in dynamic linking is:**
    *   A. A small code piece that locates the memory-resident library routine.
    *   B. A virus.
    *   C. A compiler error.
    *   D. A part of the hard disk.

91. **What is the main purpose of the `df` command?**
    *   A. Delete File.
    *   B. Disk Free (show available disk space).
    *   C. Display File.
    *   D. Directory Find.

92. **In Process Creation, the parent and child execute:**
    *   A. Sequentially.
    *   B. Concurrently.
    *   C. In kernel mode only.
    *   D. In reverse order.

93. **Which process state transition is invalid?**
    *   A. Ready -> Running
    *   B. Running -> Ready
    *   C. Waiting -> Running
    *   D. Running -> Terminated

94. **The "Working Set" model is used to prevent:**
    *   A. Deadlock
    *   B. Thrashing
    *   C. Fragmentation
    *   D. Security breaches

95. **Using `alias c="clear"` allows you to:**
    *   A. Clear the file c.
    *   B. Use the letter 'c' to run the clear command.
    *   C. Copy files to c.
    *   D. Change permissions.

96. **Which header file is required for `getch()` or `clrscr()` in the lab examples (though outdated in modern C++)?**
    *   A. `<conio.h>`
    *   B. `<math.h>`
    *   C. `<vector>`
    *   D. `<fstream>`

97. **If the CPU receives an interrupt while executing a process, it must:**
    *   A. Ignore it.
    *   B. Save the current state of the process before handling the interrupt.
    *   C. Terminate the process immediately.
    *   D. Reboot.

98. **Which of the following is a non-contiguous memory allocation method?**
    *   A. Single Partition
    *   B. Fixed Partition
    *   C. Paging
    *   D. Dynamic Partitioning

99. **The `touch` command is used to:**
    *   A. Feel the screen.
    *   B. Create an empty file or update timestamps.
    *   C. Delete a file.
    *   D. Change ownership.

100. **In the C++ Lab code for "Round Robin", what logic handles the cyclic nature of the queue?**
    *   A. Recursion.
    *   B. A loop that checks if `remain != 0` and iterates through processes.
    *   C. A stack data structure.
    *   D. Sorting by arrival time only.

---

**Answer Key**
1. B, 2. B, 3. C, 4. B, 5. C, 6. B, 7. C, 8. C, 9. B, 10. B, 11. B, 12. B, 13. B, 14. A, 15. C, 16. C, 17. B, 18. C, 19. B, 20. D, 21. C, 22. B, 23. C, 24. B, 25. C, 26. B, 27. B, 28. B, 29. B, 30. B, 31. A, 32. B, 33. A, 34. B, 35. A, 36. B, 37. B, 38. B, 39. B, 40. A, 41. B, 42. C, 43. B, 44. C, 45. C, 46. B, 47. A, 48. C, 49. C, 50. A, 51. B, 52. B, 53. C, 54. C, 55. B, 56. B, 57. B, 58. C, 59. A, 60. B, 61. B, 62. C, 63. B, 64. C, 65. C, 66. C, 67. A, 68. C, 69. B, 70. B, 71. B, 72. B, 73. B, 74. B, 75. B, 76. A, 77. B, 78. B, 79. A, 80. B, 81. B, 82. C, 83. A, 84. A, 85. B, 86. B, 87. B, 88. B, 89. B, 90. A, 91. B, 92. B, 93. C, 94. B, 95. B, 96. A, 97. B, 98. C, 99. B, 100. B
