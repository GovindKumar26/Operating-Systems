# Process Management in Operating Systems

## Table of Contents
1. [What is a Process?](#what-is-a-process)
2. [How OS Creates a Process](#how-os-creates-a-process)
3. [Process States](#process-states)
4. [Context Switching](#context-switching)
5. [Process Control Block (PCB)](#process-control-block-pcb)
6. [Process vs Thread](#process-vs-thread)
7. [Interview Questions](#interview-questions)

---

## What is a Process?

**Definition**: A process is a program in execution. It's an active entity that includes the program code, current activity (program counter), process stack, data section, and heap.

### Program vs Process

| Program | Process |
|---------|---------|
| Passive entity (stored on disk) | Active entity (in memory) |
| Static set of instructions | Dynamic with CPU, memory, I/O |
| One program file | Can have multiple processes |
| No state | Has multiple states |
| Example: app.exe | Example: Running instance of app.exe |

### Process Components:

```
┌─────────────────────────────────────┐
│           PROCESS                   │
├─────────────────────────────────────┤
│  Stack                              │ ← Function calls, local variables
│  ↓ (grows down)                     │
│                                     │
│  (Free space)                       │
│                                     │
│  ↑ (grows up)                       │
│  Heap                               │ ← Dynamic memory (malloc/new)
├─────────────────────────────────────┤
│  Data Section                       │ ← Global/static variables
├─────────────────────────────────────┤
│  Text Section (Code)                │ ← Executable code
└─────────────────────────────────────┘
```

**Example in C**:
```c
#include <stdio.h>
#include <stdlib.h>

int global_var = 10;              // Data section

void function() {
    int local_var = 20;           // Stack
    int *heap_var = malloc(sizeof(int));  // Heap
    *heap_var = 30;
    
    printf("Global: %d\n", global_var);    // Data section
    printf("Local: %d\n", local_var);      // Stack
    printf("Heap: %d\n", *heap_var);       // Heap
    
    free(heap_var);
}

int main() {                      // Text section (code)
    function();
    return 0;
}
```

---

## How OS Creates a Process

### Process Creation Methods:

#### 1. System Initialization
- System boot creates initial processes
- **Init process** (PID 1) - parent of all processes

#### 2. User Request
- User runs a program
- Double-click exe, command line execution

#### 3. Batch Job
- Scheduled jobs, cron jobs

#### 4. System Call by Another Process
- `fork()` in Unix/Linux
- `CreateProcess()` in Windows

### Unix/Linux Process Creation - fork()

**fork() System Call**:
- Creates a duplicate of current process
- Returns 0 to child, child's PID to parent
- Child gets copy of parent's memory, file descriptors

**Example**:
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main() {
    pid_t pid;
    int x = 10;
    
    printf("Before fork: x = %d\n", x);
    
    pid = fork();  // Creates child process
    
    if (pid < 0) {
        // Fork failed
        fprintf(stderr, "Fork failed\n");
        return 1;
    }
    else if (pid == 0) {
        // Child process
        x = 20;
        printf("Child process: PID = %d, x = %d\n", getpid(), x);
    }
    else {
        // Parent process
        x = 30;
        printf("Parent process: PID = %d, Child PID = %d, x = %d\n", 
               getpid(), pid, x);
    }
    
    printf("End of process: PID = %d, x = %d\n", getpid(), x);
    return 0;
}
```

**Output**:
```
Before fork: x = 10
Parent process: PID = 1234, Child PID = 1235, x = 30
End of process: PID = 1234, x = 30
Child process: PID = 1235, x = 20
End of process: PID = 1235, x = 20
```

### exec() System Call

**Purpose**: Replace current process image with new program

**Family of exec() calls**:
- `execl()`, `execv()`, `execle()`, `execve()`, `execlp()`, `execvp()`

**Example - fork() + exec()**:
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();
    
    if (pid == 0) {
        // Child executes 'ls -l' command
        printf("Child process executing ls\n");
        execl("/bin/ls", "ls", "-l", NULL);
        
        // This line only executes if execl() fails
        perror("execl failed");
    }
    else {
        // Parent waits for child
        wait(NULL);
        printf("Parent process: Child completed\n");
    }
    
    return 0;
}
```

### Windows Process Creation - CreateProcess()

**Example**:
```c
#include <windows.h>
#include <stdio.h>

int main() {
    STARTUPINFO si;
    PROCESS_INFORMATION pi;
    
    ZeroMemory(&si, sizeof(si));
    si.cb = sizeof(si);
    ZeroMemory(&pi, sizeof(pi));
    
    // Create child process
    if (!CreateProcess(
        "C:\\Windows\\System32\\notepad.exe",  // Application name
        NULL,           // Command line
        NULL,           // Process security attributes
        NULL,           // Thread security attributes
        FALSE,          // Inherit handles
        0,              // Creation flags
        NULL,           // Environment
        NULL,           // Current directory
        &si,            // Startup info
        &pi             // Process information
    )) {
        printf("CreateProcess failed (%d)\n", GetLastError());
        return 1;
    }
    
    // Wait for child process to complete
    WaitForSingleObject(pi.hProcess, INFINITE);
    
    // Close handles
    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
    
    return 0;
}
```

### Process Family Tree

```
init (PID 1)
├── systemd-journald (PID 234)
├── sshd (PID 456)
│   ├── sshd (PID 789) - user session
│   │   └── bash (PID 790)
│   │       ├── vim (PID 1001)
│   │       └── python (PID 1002)
├── apache2 (PID 567)
│   ├── apache2 worker (PID 568)
│   ├── apache2 worker (PID 569)
│   └── apache2 worker (PID 570)
└── cron (PID 678)
```

**View process tree in Linux**:
```bash
pstree
pstree -p  # Show PIDs
ps -ejH    # Show process hierarchy
```

### Process Creation Steps:

1. **Allocate unique Process ID (PID)**
2. **Allocate memory** for process
3. **Initialize Process Control Block (PCB)**
   - Set process state to NEW
   - Set program counter
   - Allocate CPU registers
4. **Set up process address space**
   - Code (text) section
   - Data section
   - Stack
   - Heap
5. **Initialize other resources**
   - Open files
   - I/O devices
   - Accounting information
6. **Move process to Ready queue**
7. **Update parent-child relationship**

---

## Process States

A process transitions through different states during its lifetime.

### Five-State Process Model:

```
        ┌─────────────┐
        │     NEW     │  (Process being created)
        └──────┬──────┘
               │ Admitted
               ↓
        ┌─────────────┐         ┌─────────────┐
   ┌───→│    READY    │─────────→│   RUNNING   │
   │    └─────────────┘ Dispatch└──────┬──────┘
   │                                    │
   │ I/O or Event                       │ I/O or Event
   │ Completion      ┌─────────────┐   │ Wait
   └─────────────────│   WAITING   │←──┘
                     └─────────────┘
                            │
                            │ Exit
                            ↓
                     ┌─────────────┐
                     │ TERMINATED  │
                     └─────────────┘
```

### State Descriptions:

#### 1. NEW (Created)
- **Description**: Process is being created
- **Actions**: OS allocating resources, initializing PCB
- **Duration**: Very brief (milliseconds)

#### 2. READY
- **Description**: Process ready to execute, waiting for CPU
- **Location**: Ready queue
- **Transition to RUNNING**: When scheduler selects it
- **Multiple processes**: Many processes can be in READY state

#### 3. RUNNING
- **Description**: Process is executing on CPU
- **Number of processes**: At most one per CPU core
- **Can transition to**:
  - READY (time quantum expired, preemption)
  - WAITING (I/O request, event wait)
  - TERMINATED (process complete)

#### 4. WAITING (Blocked)
- **Description**: Process waiting for some event
- **Common reasons**:
  - I/O completion
  - Signal from another process
  - Resource availability
  - Child process termination
- **Location**: Wait queue (separate queue for each event)
- **Cannot execute**: Even if CPU is free

#### 5. TERMINATED (Exit)
- **Description**: Process finished execution
- **Actions**: OS reclaiming resources
- **Exit status**: Return code available for parent
- **Zombie state**: If parent hasn't read exit status

### Extended State Model (Seven-State):

Adds two more states for virtual memory systems:

#### 6. SUSPEND READY
- **Description**: Ready process moved to disk (swapped out)
- **Reason**: Free up memory for other processes
- **Can transition to**: READY (when swapped back in)

#### 7. SUSPEND WAITING
- **Description**: Waiting process moved to disk
- **Can transition to**: WAITING (swapped back) or SUSPEND READY (event occurs)

```
     Suspend              Resume
READY ←────────→ SUSPEND READY
  ↑                      ↑
  │                      │
  │                      │ Event occurs
  │                      │
  ↓                      ↓
WAITING ←────────→ SUSPEND WAITING
     Suspend         Resume
```

### State Transition Examples:

**Example 1: I/O Operation**
```c
#include <stdio.h>
#include <unistd.h>

int main() {
    char buffer[100];
    
    // Process in RUNNING state
    printf("Enter text: ");
    
    // Process moves to WAITING state (waiting for keyboard input)
    fgets(buffer, 100, stdin);
    
    // I/O complete, process moves to READY state
    // Scheduler dispatches, process moves to RUNNING state
    
    printf("You entered: %s", buffer);
    
    // Process moves to TERMINATED state
    return 0;
}
```

**Example 2: CPU Burst and I/O Burst**
```c
#include <stdio.h>
#include <unistd.h>

int main() {
    // CPU burst (RUNNING)
    for (int i = 0; i < 1000000; i++) {
        int x = i * i;
    }
    
    // I/O burst (WAITING)
    FILE *fp = fopen("data.txt", "w");
    fprintf(fp, "Data");
    fclose(fp);
    
    // CPU burst (RUNNING)
    for (int i = 0; i < 1000000; i++) {
        int x = i * i;
    }
    
    return 0;  // TERMINATED
}
```

### Viewing Process States:

**Linux**:
```bash
ps aux
# S column shows state:
# R - Running
# S - Sleeping (Waiting)
# D - Uninterruptible sleep (Waiting for I/O)
# T - Stopped
# Z - Zombie (Terminated but not reaped)

# Example output:
# USER  PID  %CPU %MEM    VSZ   RSS TTY   STAT START   TIME COMMAND
# root    1   0.0  0.1 169644 13140 ?     Ss   10:00   0:01 /sbin/init
# user 1234   1.5  2.3 456789 98765 ?     R    10:30   0:15 python app.py
# user 5678   0.0  0.5 123456 23456 ?     S    11:00   0:00 sleep 100
```

**Windows (PowerShell)**:
```powershell
Get-Process | Select-Object Name, Id, CPU, Responding
# Responding: False means process not responding (Waiting/Blocked)
```

### Process State Queues:

```
        Job Queue (All processes)
                  │
                  ↓
        ┌─────────────────┐
        │  Ready Queue    │ ← Processes ready to execute
        └────────┬────────┘
                 │
                 ↓
        ┌─────────────────┐
        │      CPU        │
        └────────┬────────┘
                 │
        ┌────────┴────────┬─────────────┬──────────────┐
        ↓                 ↓             ↓              ↓
   ┌─────────┐      ┌─────────┐   ┌─────────┐   ┌─────────┐
   │I/O Queue│      │I/O Queue│   │ Time    │   │  Child  │
   │ (Disk)  │      │(Network)│   │ Queue   │   │  Queue  │
   └────┬────┘      └────┬────┘   └────┬────┘   └────┬────┘
        │                │             │             │
        └────────────────┴─────────────┴─────────────┘
                           │
                           ↓
                    Back to Ready Queue
```

---

## Context Switching

**Definition**: The process of saving the state of the currently running process and loading the state of the next process to run.

### Why Context Switching?

1. **Multitasking**: Allow multiple processes to share CPU
2. **Fair scheduling**: Give each process time slice
3. **Responsiveness**: Handle I/O and user interactions
4. **Priority handling**: Run high-priority tasks

### Context Switch Components:

**Process Context includes**:
- **CPU registers** (general-purpose, program counter, stack pointer)
- **Process state** (running, ready, waiting)
- **Memory management info** (page tables, segment tables)
- **I/O status** (open files, I/O requests)
- **Accounting info** (CPU time used, time limits)

### Context Switch Steps:

```
Process P1 (RUNNING)
        ↓
1. Interrupt or System Call
        ↓
2. Save P1's context to PCB1
   - Save registers
   - Save program counter
   - Save process state
        ↓
3. Update P1 state (RUNNING → READY/WAITING)
        ↓
4. Scheduler selects Process P2
        ↓
5. Load P2's context from PCB2
   - Restore registers
   - Restore program counter
   - Set state to RUNNING
        ↓
6. Resume execution of P2
        ↓
Process P2 (RUNNING)
```

### Context Switch Causes:

1. **Time Slice Expiration**
   - Process used its allocated CPU time
   - Timer interrupt triggered
   - Preemptive scheduling

2. **I/O Request**
   - Process needs to wait for I/O
   - Voluntary context switch
   - Process moves to WAITING state

3. **Interrupt**
   - Hardware interrupt (I/O completion, timer)
   - Software interrupt (system call)

4. **Higher Priority Process**
   - More important process becomes ready
   - Current process preempted

5. **Process Termination**
   - Process completes execution

### Context Switch Example:

```c
// Simplified representation of context switch

typedef struct {
    int registers[16];      // CPU registers
    int pc;                 // Program counter
    int sp;                 // Stack pointer
    int state;             // Process state
    // ... other fields
} PCB;

void context_switch(PCB *old_process, PCB *new_process) {
    // 1. Save old process context
    save_registers(old_process->registers);
    old_process->pc = get_program_counter();
    old_process->sp = get_stack_pointer();
    old_process->state = READY;
    
    // 2. Update scheduler data structures
    add_to_ready_queue(old_process);
    
    // 3. Load new process context
    restore_registers(new_process->registers);
    set_program_counter(new_process->pc);
    set_stack_pointer(new_process->sp);
    new_process->state = RUNNING;
    
    // 4. Switch page tables (for memory management)
    switch_page_table(new_process->page_table);
    
    // 5. Resume execution
    // CPU continues from new_process's program counter
}
```

### Context Switch Overhead:

**Time taken**: 1-1000 microseconds (depends on hardware, OS)

**Components of overhead**:
1. **Saving context**: ~20% of time
2. **Loading context**: ~20% of time
3. **Cache/TLB flush**: ~40% of time (major overhead!)
4. **Scheduler decision**: ~20% of time

**Example Calculation**:
```
Context switch time: 10 microseconds
Time quantum: 100 milliseconds = 100,000 microseconds

Overhead per quantum = 10 / 100,000 = 0.01% (negligible)

But with 1 ms time quantum:
Overhead = 10 / 1,000 = 1% (noticeable)

With 100 microsecond quantum:
Overhead = 10 / 100 = 10% (significant!)
```

### Cache Impact:

**Cold Cache Problem**:
- After context switch, cache contains old process data
- New process misses cache frequently (cache misses)
- Performance degraded until cache warms up

**Example**:
```
Process P1 running (cache warm for P1)
↓ Context switch
Process P2 running (cache still has P1 data - COLD for P2)
↓ Many cache misses (load P2 data into cache)
↓ After some time
Process P2 running (cache warm for P2)
```

**TLB (Translation Lookaside Buffer) Flush**:
- TLB caches virtual-to-physical address mappings
- Context switch may require TLB flush
- New process must rebuild TLB (expensive)

### Minimizing Context Switch:

1. **Longer time quantums**: Reduce frequency (but hurts responsiveness)
2. **Threads**: Share address space, less overhead
3. **Core affinity**: Keep process on same CPU core
4. **Batch processing**: Group similar operations

### Monitoring Context Switches:

**Linux**:
```bash
# View context switches for a process
cat /proc/<PID>/status | grep ctxt

# Output:
voluntary_ctxt_switches:    1000    # Process yielded CPU
nonvoluntary_ctxt_switches: 500     # Process was preempted

# System-wide context switches
vmstat 1
# cs column shows context switches per second

# Trace context switches
perf stat -e context-switches sleep 10
```

### Thread Context Switch vs Process Context Switch:

| Aspect | Process Context Switch | Thread Context Switch |
|--------|------------------------|----------------------|
| **Address Space** | Changed | Same (shared) |
| **Page Table** | Switched | No change |
| **Cache** | Likely flushed | Mostly preserved |
| **TLB** | Flushed | Mostly preserved |
| **Overhead** | High | Low (10-100x faster) |
| **Time** | 1-1000 μs | 0.1-10 μs |

---

## Process Control Block (PCB)

**Definition**: A data structure maintained by OS for each process containing all information about the process.

### PCB Structure:

```c
struct process_control_block {
    // Process identification
    int process_id;              // Unique PID
    int parent_process_id;       // Parent PID
    int user_id;                 // Owner
    int group_id;                // Group
    
    // Process state
    enum process_state state;    // NEW, READY, RUNNING, WAITING, TERMINATED
    
    // CPU scheduling
    int priority;                // Process priority
    int cpu_time_used;          // CPU time consumed
    int time_quantum;           // Time slice
    struct list_head *wait_queue;
    
    // Memory management
    void *page_table;           // Pointer to page table
    unsigned long memory_limit;  // Memory boundaries
    struct mm_struct *mm;       // Memory descriptor
    
    // CPU context (saved during context switch)
    struct cpu_context {
        unsigned long registers[16];  // General purpose registers
        unsigned long pc;             // Program counter
        unsigned long sp;             // Stack pointer
        unsigned long psw;            // Program status word
    } context;
    
    // I/O status
    struct file *open_files[256];    // Open file descriptors
    struct list_head *io_requests;   // Pending I/O
    
    // Accounting
    long cpu_time;              // Total CPU time
    long start_time;            // Process start time
    long children_cpu_time;     // CPU time of children
    
    // Pointers for process management
    struct pcb *parent;         // Parent process
    struct list_head children;  // Child processes
    struct list_head siblings;  // Sibling processes
};
```

### PCB Information Categories:

#### 1. Process Identification
- **PID** (Process ID): Unique identifier
- **PPID** (Parent Process ID)
- **UID**: User ID who owns the process
- **GID**: Group ID

**Example (Linux)**:
```bash
ps -eo pid,ppid,uid,gid,cmd
# PID  PPID  UID  GID CMD
# 1234 1000  501  20  /usr/bin/python app.py
```

#### 2. Process State
- Current state (New, Ready, Running, Waiting, Terminated)
- Reason for waiting (if in waiting state)

#### 3. CPU Scheduling Information
- **Priority**: Process priority (nice value in Unix)
- **Scheduling algorithm** specific info
- **CPU time used**: Total CPU time consumed
- **Time slice**: Remaining quantum

#### 4. Memory Management
- **Base register**: Start of process memory
- **Limit register**: Size of process memory
- **Page table**: Virtual to physical address mapping
- **Segment table**: For segmentation

#### 5. I/O Status
- **Open files**: List of file descriptors
- **I/O devices**: Allocated devices
- **Pending I/O requests**

#### 6. Accounting Information
- **CPU time**: Total, user mode, kernel mode
- **Real time**: Wall clock time
- **Time limits**: Max CPU time allowed

### PCB in Action:

**Creating a process**:
```c
PCB* create_process() {
    PCB *pcb = allocate_pcb();
    
    // Initialize identification
    pcb->process_id = get_next_pid();
    pcb->parent_process_id = current_process->process_id;
    pcb->user_id = current_process->user_id;
    
    // Set initial state
    pcb->state = NEW;
    
    // Initialize scheduling info
    pcb->priority = DEFAULT_PRIORITY;
    pcb->cpu_time_used = 0;
    
    // Set up memory
    pcb->page_table = create_page_table();
    
    // Initialize I/O
    initialize_file_descriptors(pcb);
    
    // Add to process table
    add_to_process_table(pcb);
    
    return pcb;
}
```

**Viewing PCB information (Linux)**:
```bash
# All process info
cat /proc/<PID>/stat
cat /proc/<PID>/status

# Example: View process 1234
cat /proc/1234/status

# Output includes:
# Name, State, Pid, PPid, Uid, Gid
# VmSize, VmRSS (memory info)
# Threads count
# voluntary_ctxt_switches, nonvoluntary_ctxt_switches
```

---

## Process vs Thread

### Key Differences:

| Feature | Process | Thread |
|---------|---------|--------|
| **Definition** | Independent program execution | Lightweight unit within process |
| **Memory** | Separate address space | Shared address space |
| **Communication** | IPC (pipes, sockets, shared memory) | Direct (shared variables) |
| **Creation** | Expensive (~1000s clock cycles) | Cheap (~100s clock cycles) |
| **Context Switch** | Expensive (flush cache/TLB) | Cheap (keep cache/TLB) |
| **Isolation** | High (crash doesn't affect others) | Low (crash affects all threads) |
| **Resources** | Own resources (files, memory, etc) | Share process resources |
| **Overhead** | High | Low |

### Visualization:

**Multiple Processes**:
```
Process 1                Process 2                Process 3
┌──────────────┐        ┌──────────────┐        ┌──────────────┐
│ Code         │        │ Code         │        │ Code         │
│ Data         │        │ Data         │        │ Data         │
│ Files        │        │ Files        │        │ Files        │
│ Heap         │        │ Heap         │        │ Heap         │
│ Stack        │        │ Stack        │        │ Stack        │
└──────────────┘        └──────────────┘        └──────────────┘
(Separate memory)       (Separate memory)       (Separate memory)
```

**Multiple Threads in One Process**:
```
               Process
┌─────────────────────────────────────┐
│  Code (Shared)                      │
│  Data (Shared)                      │
│  Files (Shared)                     │
│  Heap (Shared)                      │
├─────────────────────────────────────┤
│  Thread 1    Thread 2    Thread 3  │
│  ┌─────┐    ┌─────┐    ┌─────┐    │
│  │Stack│    │Stack│    │Stack│    │
│  │Reg. │    │Reg. │    │Reg. │    │
│  │ PC  │    │ PC  │    │ PC  │    │
│  └─────┘    └─────┘    └─────┘    │
└─────────────────────────────────────┘
```

### When to Use:

**Use Processes When:**
- Need strong isolation
- Running unrelated tasks
- Security requirements
- Fault tolerance (one crash shouldn't affect others)
- Example: Web browser tabs, different applications

**Use Threads When:**
- Tasks are related and need to share data
- Performance critical (low overhead)
- Parallel processing of shared data
- Example: Web server handling multiple requests, video encoding

---

## Interview Questions

### Basic Level:

1. **What is a process? How is it different from a program?**
   - Answer: Process is a program in execution with its own address space, resources, and state. Program is passive (file on disk), process is active (in memory with CPU, I/O). One program can have multiple processes.

2. **What are the different states of a process?**
   - Answer: NEW (being created), READY (waiting for CPU), RUNNING (executing), WAITING/BLOCKED (waiting for event/I/O), TERMINATED (finished). With virtual memory: SUSPEND READY and SUSPEND WAITING added.

3. **What is Context Switching?**
   - Answer: Saving state of current process and loading state of next process. Includes saving/restoring registers, program counter, stack pointer, page tables. Required for multitasking but causes overhead (cache/TLB flush).

4. **What is PCB (Process Control Block)?**
   - Answer: Data structure containing all information about a process: PID, state, priority, CPU registers, memory info, I/O status, accounting info. Created when process is created, deleted when terminated.

5. **How does fork() work in Unix/Linux?**
   - Answer: Creates child process as duplicate of parent. Returns 0 to child, child's PID to parent. Child gets copy of parent's memory (copy-on-write). Both continue execution from same point but with different PIDs.

### Intermediate Level:

6. **Explain the difference between fork() and exec().**
   - Answer: 
     - fork(): Creates new process as duplicate of calling process. Both parent and child continue executing same code.
     - exec(): Replaces current process image with new program. Process ID remains same but code, data, stack replaced.
     - Often used together: fork() to create child, exec() in child to run different program.

7. **What causes a context switch? List all scenarios.**
   - Answer:
     1. Time slice expiration (preemptive multitasking)
     2. I/O request (voluntary switch)
     3. Higher priority process becomes ready (preemption)
     4. Hardware/software interrupt
     5. Process termination
     6. System call that blocks (wait, sleep)

8. **Why is context switching expensive? How can we reduce overhead?**
   - Answer: Expensive because: (1) Save/restore registers, (2) Cache flush/pollution, (3) TLB flush, (4) Scheduler overhead. Reduce by: (1) Longer time quanta (trade-off: responsiveness), (2) Use threads (cheaper), (3) Core affinity, (4) Better algorithms.

9. **Explain the process of creating a process step by step.**
   - Answer:
     1. Allocate unique PID
     2. Allocate memory for process
     3. Initialize PCB (state, priority, registers)
     4. Set up address space (code, data, stack, heap)
     5. Initialize resources (open stdin/stdout/stderr)
     6. Link to parent in process hierarchy
     7. Move to READY queue
     8. Return control to parent (for fork) or start execution

10. **What is a zombie process? How does it occur?**
    - Answer: Process that has finished execution but still has entry in process table. Occurs when child terminates but parent hasn't called wait() to read exit status. Consumes PID and process table entry. Fixed by parent calling wait() or parent terminating (orphans adopted by init which reaps them).

### Advanced Level:

11. **Compare process creation in Unix (fork) vs Windows (CreateProcess).**
    - Answer:
      - Unix fork(): Creates duplicate, child copies parent's memory (copy-on-write), simple, returns twice (to parent and child)
      - Windows CreateProcess(): Creates new process with specified program, more complex API, more parameters, doesn't copy parent
      - fork() allows child to modify copy before exec(), CreateProcess() specifies everything at creation
      - Unix design: simple primitives, Windows: comprehensive API

12. **Explain copy-on-write (COW) in process creation.**
    - Answer: Optimization where child initially shares parent's memory pages (read-only). When either process writes to a page, OS creates separate copy at that time. Advantages: (1) Fast fork(), (2) Memory efficient, (3) Many processes share read-only pages (code sections). Used in all modern Unix-like systems.

13. **What is a process's level of context? Explain all components.**
    - Answer: Complete state of process:
      - User-level: Code, data, stack, heap, user registers
      - Kernel-level: PCB, kernel stack, page tables
      - Hardware: CPU registers (PC, SP, PSW), MMU state, cache state
      - Scheduler: Priority, quantum, accounting
      - Resources: Open files, signals, IPC
      All must be saved/restored for complete context switch.

14. **How does OS handle process creation request when system is out of resources?**
    - Answer: Several strategies:
      1. Return error (fork() returns -1, errno = EAGAIN/ENOMEM)
      2. Wait/block until resources available (less common)
      3. Kill lower priority processes (OOM killer in Linux)
      4. Swap out processes to free memory
      5. Resource limits prevent this (ulimit, cgroups)
      Modern systems usually fail fast with error.

15. **Explain the relationship between process states and scheduler queues.**
    - Answer: 
      - Job Queue: All processes in system
      - Ready Queue: Processes in READY state (linked list/priority queue)
      - Wait Queues: Separate queue for each wait event (I/O device, semaphore, child termination)
      - Running: Not a queue, currently executing (one per CPU)
      Process moves between queues as state changes. Scheduler selects from Ready Queue. Event completion moves from Wait to Ready Queue.

### Scenario-Based Questions:

16. **You notice context switch rate is very high (100,000/sec). What could be wrong and how to fix?**
    - Answer: Possible causes:
      - Too many processes/threads competing for CPU
      - Time quantum too small
      - Busy waiting/spinning
      - Interrupt storm (hardware issue)
      
      Solutions:
      - Reduce process/thread count
      - Increase time quantum (trade-off: responsiveness)
      - Use blocking instead of spinning
      - Fix interrupt source
      - CPU affinity to reduce migration
      - Check for runaway processes

17. **Process creates 1000 child processes with fork(). What happens to system resources?**
    - Answer: 
      - Fork bomb risk if unlimited
      - Each child: New PID, PCB, memory (shared with COW initially)
      - Process table entries consumed (1000+ entries)
      - May hit ulimit (max processes per user)
      - If children don't exit: zombie process accumulation
      - CPU context switch overhead increases
      
      Protection:
      - ulimit -u (max user processes)
      - cgroups resource limits
      - PID namespace limits
      - OOM killer as last resort

18. **A process is in WAITING state for I/O. Suddenly a higher priority process arrives. What happens?**
    - Answer: Nothing immediately. WAITING process cannot be preempted because it's not running. It's blocked waiting for I/O event. Higher priority process will run on CPU. When I/O completes:
      1. Interrupt received
      2. WAITING process moves to READY
      3. Now in READY queue with high priority process
      4. Scheduler compares priorities
      5. Higher priority process continues (if still running)
      6. Original process waits in READY until scheduled

19. **Explain what happens when you type `ls -l` in a shell.**
    - Answer:
      1. Shell (bash) process receives input (WAITING → READY → RUNNING)
      2. Shell forks: creates child process (duplicate of shell)
      3. Child calls exec("/bin/ls", "ls", "-l"): replaces itself with ls program
      4. Parent (shell) calls wait(): moves to WAITING state
      5. Child (ls) executes: lists files (READY → RUNNING)
      6. Child makes system calls: open(), read() directories (RUNNING → WAITING → READY → RUNNING)
      7. Child writes output (system call: write)
      8. Child exits: EXIT system call (RUNNING → TERMINATED)
      9. OS sends SIGCHLD to parent
      10. Parent wakes up (WAITING → READY → RUNNING)
      11. Parent calls wait(): reaps child, gets exit status
      12. Shell prints prompt again

20. **Design a process scheduling system for a streaming video encoder. What considerations are important?**
    - Answer:
      - Real-time constraints: Use SCHED_FIFO or SCHED_RR
      - Thread model: Multiple threads for parallel encoding
      - Priority: High priority for encoder, lower for I/O
      - Core affinity: Pin threads to specific cores (avoid context switch)
      - Memory: Lock pages in RAM (no swapping)
      - I/O: Asynchronous I/O for reading/writing
      - Context switches: Minimize (longer quanta for encoder threads)
      - Resource limits: Ensure enough CPU/memory allocated
      - Monitoring: Track dropped frames, latency
      - Fallback: Graceful degradation if resources insufficient

---

**End of Process Management Notes**
