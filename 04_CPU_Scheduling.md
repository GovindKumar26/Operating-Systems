# CPU Scheduling in Operating Systems

## Table of Contents
1. [Introduction to CPU Scheduling](#introduction-to-cpu-scheduling)
2. [CPU Scheduling Criteria](#cpu-scheduling-criteria)
3. [Convoy Effect](#convoy-effect)
4. [CPU Scheduling Algorithms](#cpu-scheduling-algorithms)
5. [Multilevel Queue Scheduling](#multilevel-queue-scheduling)
6. [Comparison of Scheduling Algorithms](#comparison-of-scheduling-algorithms)
7. [Interview Questions](#interview-questions)

---

## Introduction to CPU Scheduling

**CPU Scheduling** is the process of determining which process in the ready queue gets access to the CPU. It's fundamental to multiprogramming operating systems.

### Why CPU Scheduling?

The objective of multiprogramming is to have some process running at all times to maximize CPU utilization.

### CPU-I/O Burst Cycle

Process execution consists of alternating sequences:
- **CPU Burst**: Process using CPU for computation
- **I/O Burst**: Process waiting for I/O

```
Start → CPU Burst → I/O Burst → CPU Burst → I/O Burst → ... → CPU Burst → End
```

**Example**:
```c
int main() {
    // CPU Burst (computation)
    for (int i = 0; i < 1000000; i++) {
        sum += i * i;
    }
    
    // I/O Burst (disk read)
    FILE *fp = fopen("data.txt", "r");
    fread(buffer, 1, 1000, fp);
    fclose(fp);
    
    // CPU Burst (computation)
    for (int i = 0; i < 1000000; i++) {
        result += buffer[i % 1000];
    }
    
    return 0;
}
```

### Process Types:

1. **CPU-Bound Process**
   - Long CPU bursts, few I/O operations
   - Examples: Scientific calculations, video encoding, compilation
   - Spend most time computing

2. **I/O-Bound Process**
   - Short CPU bursts, frequent I/O
   - Examples: Text editors, web servers, database queries
   - Spend most time waiting for I/O

### CPU Scheduler

**When does CPU scheduling occur?**

1. Process switches from **RUNNING → WAITING** (I/O request)
2. Process switches from **RUNNING → READY** (interrupt, time expired)
3. Process switches from **WAITING → READY** (I/O completion)
4. Process **TERMINATES**

**Types of Scheduling**:

- **Non-preemptive (Cooperative)**: Process keeps CPU until it terminates or blocks (scenarios 1 & 4)
- **Preemptive**: OS can forcibly remove process from CPU (scenarios 2 & 3)

### Dispatcher

**Definition**: The module that gives control of CPU to the process selected by scheduler.

**Functions**:
1. Context switching
2. Switching to user mode
3. Jumping to proper location in user program

**Dispatch Latency**: Time to stop one process and start another (should be minimal)

---

## CPU Scheduling Criteria

### Performance Metrics:

#### 1. CPU Utilization
- **Goal**: Keep CPU as busy as possible
- **Range**: 0% to 100%
- **Target**: 40% (lightly loaded) to 90% (heavily loaded)

#### 2. Throughput
- **Definition**: Number of processes completed per time unit
- **Example**: 10 processes/hour
- **Higher is better**

#### 3. Turnaround Time
- **Definition**: Time from process submission to completion
- **Formula**: Turnaround Time = Completion Time - Arrival Time
- **Includes**: Waiting time + Burst time
- **Lower is better**

#### 4. Waiting Time
- **Definition**: Total time process spends in ready queue
- **Formula**: Turnaround Time - Burst Time
- **Lower is better**

#### 5. Response Time
- **Definition**: Time from submission until first response (first CPU allocation)
- **Important**: For interactive systems
- **Lower is better**

### Optimization Goals:

- **Maximize**: CPU utilization, Throughput
- **Minimize**: Turnaround time, Waiting time, Response time

**Example Calculation**:
```
Process  Arrival  Burst  Start  Completion  Turnaround  Waiting  Response
P1       0        24     0      24          24          0        0
P2       0        3      24     27          27          24       24
P3       0        3      27     30          30          27       27

Average Turnaround Time = (24 + 27 + 30) / 3 = 27
Average Waiting Time = (0 + 24 + 27) / 3 = 17
Average Response Time = (0 + 24 + 27) / 3 = 17
```

---

## Convoy Effect

**Definition**: The Convoy Effect occurs when multiple short processes get stuck waiting behind a long process, significantly increasing average waiting time.

### Problem Scenario:

One CPU-intensive (long) process and several I/O-intensive (short) processes.

**Example**:
```
Processes in Ready Queue:
P1: CPU burst = 24 ms (CPU-bound)
P2: CPU burst = 3 ms (I/O-bound)
P3: CPU burst = 3 ms (I/O-bound)
P4: CPU burst = 3 ms (I/O-bound)

With FCFS (First Come First Served):
Time 0-24:  P1 runs (P2, P3, P4 waiting)
Time 24-27: P2 runs
Time 27-30: P3 runs
Time 30-33: P4 runs

Average Waiting Time = (0 + 24 + 27 + 30) / 4 = 20.25 ms

P2, P3, P4 form a "convoy" behind P1
```

### Impact:

1. **Lower CPU Utilization**: I/O devices underutilized (processes waiting for CPU instead of doing I/O)
2. **Lower Throughput**: Fewer processes complete per unit time
3. **Poor Response Time**: Short jobs wait excessively
4. **System Inefficiency**: Resources not optimally utilized

### Real-World Example:

```
Restaurant Analogy:
- One customer orders elaborate 10-course meal (P1 - long)
- Behind them: 10 customers ordering coffee (P2-P11 - short)
- All coffee customers must wait for 10-course meal to finish
- Result: Coffee customers frustrated, restaurant inefficient
```

### Visual Representation:

```
FCFS Scheduling (Convoy Effect):
0                   24  27  30  33
|-------------------|---|---|---|
        P1           P2  P3  P4

P2, P3, P4 blocked by P1 (Convoy!)

SJF Scheduling (No Convoy):
0   3   6   9                     33
|---|---|---|---------------------|
 P2  P3  P4          P1

Short jobs complete first (Convoy avoided!)
```

### Solutions:

1. **SJF (Shortest Job First)**: Execute shortest process first
2. **SRTF (Shortest Remaining Time First)**: Preempt if shorter job arrives
3. **Round Robin**: Give small time slices to each process
4. **Priority Scheduling**: Give I/O-bound processes higher priority

### Code Example - Demonstrating Convoy Effect:

```c
#include <stdio.h>

struct Process {
    int pid;
    int burst_time;
    int arrival_time;
    int waiting_time;
    int turnaround_time;
};

void calculate_fcfs(struct Process p[], int n) {
    int current_time = 0;
    
    for (int i = 0; i < n; i++) {
        if (current_time < p[i].arrival_time)
            current_time = p[i].arrival_time;
        
        p[i].waiting_time = current_time - p[i].arrival_time;
        current_time += p[i].burst_time;
        p[i].turnaround_time = p[i].waiting_time + p[i].burst_time;
    }
}

int main() {
    struct Process processes[] = {
        {1, 24, 0, 0, 0},  // Long CPU-bound process
        {2, 3, 0, 0, 0},   // Short I/O-bound
        {3, 3, 0, 0, 0},   // Short I/O-bound
        {4, 3, 0, 0, 0}    // Short I/O-bound
    };
    int n = 4;
    
    calculate_fcfs(processes, n);
    
    printf("PID\tBurst\tWaiting\tTurnaround\n");
    float total_wt = 0, total_tat = 0;
    
    for (int i = 0; i < n; i++) {
        printf("%d\t%d\t%d\t%d\n", 
               processes[i].pid,
               processes[i].burst_time,
               processes[i].waiting_time,
               processes[i].turnaround_time);
        total_wt += processes[i].waiting_time;
        total_tat += processes[i].turnaround_time;
    }
    
    printf("\nAverage Waiting Time: %.2f\n", total_wt / n);
    printf("Average Turnaround Time: %.2f\n", total_tat / n);
    
    // Output shows convoy effect:
    // P2, P3, P4 have high waiting times due to P1
    
    return 0;
}
```

---

## CPU Scheduling Algorithms

### 1. First-Come, First-Served (FCFS)

**Description**: Processes executed in order of arrival.

**Characteristics**:
- Non-preemptive
- Simplest algorithm
- Uses FIFO queue
- Suffers from convoy effect

**Example**:
```
Processes: P1(24), P2(3), P3(3) [burst times in ms]
Arrival order: P1, P2, P3

Gantt Chart:
0                   24  27  30
|-------------------|---|---|
        P1           P2  P3

Waiting Time:
P1 = 0
P2 = 24
P3 = 27
Average = (0 + 24 + 27) / 3 = 17 ms
```

**Advantages**:
- Simple to implement
- No starvation
- Low overhead

**Disadvantages**:
- Convoy effect
- High average waiting time
- Not suitable for time-sharing systems

**Implementation**:
```c
void fcfs_scheduling(Process p[], int n) {
    int current_time = 0;
    
    // Sort by arrival time
    sort_by_arrival(p, n);
    
    for (int i = 0; i < n; i++) {
        if (current_time < p[i].arrival_time)
            current_time = p[i].arrival_time;
        
        p[i].waiting_time = current_time - p[i].arrival_time;
        p[i].response_time = p[i].waiting_time;
        current_time += p[i].burst_time;
        p[i].turnaround_time = current_time - p[i].arrival_time;
        p[i].completion_time = current_time;
    }
}
```

---

### 2. Shortest Job First (SJF)

**Description**: Process with smallest burst time executed first.

**Characteristics**:
- Non-preemptive (SJF) or Preemptive (SRTF)
- Optimal (gives minimum average waiting time)
- Difficult to implement (need to know burst times)
- Can cause starvation of long processes

**Example**:
```
Processes: P1(6), P2(8), P3(7), P4(3)
All arrive at time 0

Gantt Chart (SJF):
0   3       9           16              24
|---|-------|-----------|---------------|
 P4    P1        P3           P2

Waiting Time:
P1 = 3
P2 = 16
P3 = 9
P4 = 0
Average = (3 + 16 + 9 + 0) / 4 = 7 ms

Compare with FCFS (P1, P2, P3, P4):
Average Waiting Time = (0 + 6 + 14 + 21) / 4 = 10.25 ms

SJF is better!
```

**Predicting Burst Time**:

Use exponential average of previous bursts:
```
τ(n+1) = α * t(n) + (1 - α) * τ(n)

where:
τ(n+1) = predicted next CPU burst
t(n) = actual length of nth CPU burst
τ(n) = predicted nth CPU burst
α = weight (typically 0.5)
```

**Example Prediction**:
```
Given: α = 0.5, τ(0) = 10

Actual burst t(1) = 6
τ(1) = 0.5 * 6 + 0.5 * 10 = 8

Actual burst t(2) = 4
τ(2) = 0.5 * 4 + 0.5 * 8 = 6

Actual burst t(3) = 12
τ(3) = 0.5 * 12 + 0.5 * 6 = 9
```

**Advantages**:
- Optimal average waiting time
- Good throughput
- Minimizes convoy effect

**Disadvantages**:
- Starvation (long processes may never execute)
- Difficult to predict burst time
- Not practical for short-term scheduling

**Implementation**:
```c
void sjf_scheduling(Process p[], int n) {
    int current_time = 0;
    int completed = 0;
    int is_completed[100] = {0};
    
    while (completed < n) {
        int min_burst = INT_MAX;
        int selected = -1;
        
        // Find process with minimum burst time that has arrived
        for (int i = 0; i < n; i++) {
            if (!is_completed[i] && 
                p[i].arrival_time <= current_time &&
                p[i].burst_time < min_burst) {
                min_burst = p[i].burst_time;
                selected = i;
            }
        }
        
        if (selected == -1) {
            current_time++;
            continue;
        }
        
        // Execute selected process
        p[selected].waiting_time = current_time - p[selected].arrival_time;
        p[selected].response_time = p[selected].waiting_time;
        current_time += p[selected].burst_time;
        p[selected].turnaround_time = current_time - p[selected].arrival_time;
        is_completed[selected] = 1;
        completed++;
    }
}
```

---

### 3. Shortest Remaining Time First (SRTF)

**Description**: Preemptive version of SJF. If new process arrives with burst time less than remaining time of current process, preempt current process.

**Characteristics**:
- Preemptive
- Optimal (minimum average waiting time)
- More context switches than SJF
- Can cause starvation

**Example**:
```
Process  Arrival  Burst
P1       0        8
P2       1        4
P3       2        9
P4       3        5

Gantt Chart:
0 1    5     10                17
|--|----|----|-----------------|
P1 P2   P4   P1      P3

Timeline:
0-1:   P1 runs (remaining: 7)
1:     P2 arrives (burst: 4 < 7), preempt P1
1-5:   P2 runs (completes)
5:     P4 (remaining: 5) < P1 (remaining: 7)
5-10:  P4 runs (completes)
10-17: P1 completes
17-26: P3 runs

Waiting Time:
P1 = (0) + (10-1) = 9
P2 = 1 - 1 = 0
P3 = 17 - 2 = 15
P4 = 5 - 3 = 2
Average = (9 + 0 + 15 + 2) / 4 = 6.5 ms
```

**Implementation**:
```c
void srtf_scheduling(Process p[], int n) {
    int current_time = 0;
    int completed = 0;
    int remaining_time[100];
    
    // Initialize remaining times
    for (int i = 0; i < n; i++)
        remaining_time[i] = p[i].burst_time;
    
    while (completed < n) {
        int min_remaining = INT_MAX;
        int selected = -1;
        
        // Find process with minimum remaining time
        for (int i = 0; i < n; i++) {
            if (p[i].arrival_time <= current_time &&
                remaining_time[i] > 0 &&
                remaining_time[i] < min_remaining) {
                min_remaining = remaining_time[i];
                selected = i;
            }
        }
        
        if (selected == -1) {
            current_time++;
            continue;
        }
        
        // Execute for 1 time unit
        remaining_time[selected]--;
        current_time++;
        
        // Check if process completed
        if (remaining_time[selected] == 0) {
            completed++;
            p[selected].completion_time = current_time;
            p[selected].turnaround_time = current_time - p[selected].arrival_time;
            p[selected].waiting_time = p[selected].turnaround_time - p[selected].burst_time;
        }
    }
}
```

---

### 4. Priority Scheduling

**Description**: Each process assigned a priority. CPU allocated to highest priority process.

**Priority Types**:
- **Internal**: Time limits, memory requirements, CPU burst vs I/O burst
- **External**: Importance of process, user privileges, payment

**Characteristics**:
- Can be preemptive or non-preemptive
- Can cause starvation (low priority may never execute)
- Solution to starvation: **Aging** (increase priority over time)

**Example**:
```
Process  Burst  Priority (lower number = higher priority)
P1       10     3
P2       1      1  (highest)
P3       2      4
P4       1      5
P5       5      2

Non-preemptive Priority:
0 1   6       16  18  19
|--|-------|---|---|---|
P2   P5     P1  P3  P4

Waiting Time:
P1 = 6
P2 = 0
P3 = 16
P4 = 18
P5 = 1
Average = (6 + 0 + 16 + 18 + 1) / 5 = 8.2 ms
```

**Aging Example**:
```c
// Every 10 seconds, increase priority of waiting processes
void aging_priority(Process p[], int n, int current_time) {
    for (int i = 0; i < n; i++) {
        if (p[i].state == READY) {
            int wait_time = current_time - p[i].ready_time;
            if (wait_time >= 10) {
                p[i].priority -= 1;  // Increase priority (lower number)
                p[i].ready_time = current_time;
            }
        }
    }
}
```

**Advantages**:
- Important processes get priority
- Flexible
- Can combine with other algorithms

**Disadvantages**:
- Starvation of low-priority processes
- Indefinite blocking
- Complex to determine priorities

---

### 5. Round Robin (RR)

**Description**: Each process gets small time slice (quantum). After quantum expires, process preempted and added to end of ready queue.

**Characteristics**:
- Preemptive
- Designed for time-sharing systems
- Performance depends on quantum size
- No starvation

**Time Quantum Selection**:
- **Too large**: Becomes FCFS
- **Too small**: Too many context switches (overhead)
- **Typical**: 10-100 milliseconds
- **Rule of thumb**: 80% of CPU bursts should be shorter than quantum

**Example**:
```
Process  Burst  
P1       24
P2       3
P3       3

Time Quantum = 4 ms

Gantt Chart:
0  4  7  10  14  18  22  26  30
|--|--|----|---|---|---|---|---|
P1 P2  P3  P1  P1  P1  P1  P1

Waiting Time:
P1 = (0) + (10-4) + (14-10) + (18-14) + (22-18) + (26-22) = 24
     (10-4 = 6 is wait time between bursts)
Actually: 0 + 6 = 6 additional wait after first burst
Actually simpler: 
P1 waits: 0 (start) + 6 (after first 4ms) = gets 6 more bursts
P2 = 4 - 0 = 4
P3 = 7 - 0 = 7

Let me recalculate:
0-4: P1 (remaining: 20)
4-7: P2 (completes, waiting: 4-0=4)
7-10: P3 (completes, waiting: 7-0=7)
10-14: P1 (remaining: 16)
14-18: P1 (remaining: 12)
18-22: P1 (remaining: 8)
22-26: P1 (remaining: 4)
26-30: P1 (completes, waiting: (10-4)+(14-10)+(18-14)+(22-18)+(26-22) = 30-24-0 = 6)

Waiting Time:
P1 = 30 - 0 - 24 = 6
P2 = 7 - 0 - 3 = 4
P3 = 10 - 0 - 3 = 7
Average = (6 + 4 + 7) / 3 = 5.67 ms
```

**Quantum Size Impact**:
```
Small Quantum (q = 1):
- Many context switches
- High overhead
- Better response time
- Approaches SJF if q → 0

Large Quantum (q = ∞):
- Few context switches
- Low overhead
- Poor response time
- Approaches FCFS
```

**Implementation**:
```c
void round_robin_scheduling(Process p[], int n, int quantum) {
    Queue *ready_queue = create_queue();
    int current_time = 0;
    int remaining_time[100];
    
    // Initialize
    for (int i = 0; i < n; i++) {
        remaining_time[i] = p[i].burst_time;
        if (p[i].arrival_time == 0)
            enqueue(ready_queue, i);
    }
    
    while (!is_empty(ready_queue)) {
        int current = dequeue(ready_queue);
        
        if (remaining_time[current] <= quantum) {
            // Process will complete
            current_time += remaining_time[current];
            remaining_time[current] = 0;
            p[current].completion_time = current_time;
            p[current].turnaround_time = current_time - p[current].arrival_time;
            p[current].waiting_time = p[current].turnaround_time - p[current].burst_time;
        } else {
            // Process needs more time
            current_time += quantum;
            remaining_time[current] -= quantum;
            
            // Check for new arrivals and add to queue
            for (int i = 0; i < n; i++) {
                if (p[i].arrival_time <= current_time && 
                    remaining_time[i] > 0 && 
                    i != current) {
                    // Add if not already in queue
                }
            }
            
            // Add current process back to queue
            enqueue(ready_queue, current);
        }
    }
}
```

**Advantages**:
- Fair (no starvation)
- Good response time
- Suitable for time-sharing
- Easy to implement

**Disadvantages**:
- High context switch overhead if quantum too small
- Poor throughput if quantum too large
- Higher average turnaround time than SJF

---

## Multilevel Queue Scheduling

**Description**: Ready queue partitioned into separate queues based on process characteristics. Each queue has its own scheduling algorithm.

### Structure:

```
┌────────────────────────────────┐
│    System Processes            │  → FCFS
├────────────────────────────────┤
│    Interactive Processes       │  → Round Robin (q=8ms)
├────────────────────────────────┤
│    Interactive Editing         │  → Round Robin (q=16ms)
├────────────────────────────────┤
│    Batch Processes             │  → FCFS
├────────────────────────────────┤
│    Student Processes           │  → Round Robin (q=32ms)
└────────────────────────────────┘

Higher Priority ↑
                │
Lower Priority  ↓
```

### Queue Types:

1. **Foreground Queue** (Interactive):
   - Higher priority
   - Round Robin scheduling
   - Small quantum (8-16 ms)
   - User-facing applications

2. **Background Queue** (Batch):
   - Lower priority
   - FCFS scheduling
   - CPU-bound processes
   - Background tasks

### Scheduling Between Queues:

#### 1. Fixed Priority Preemptive
- Serve all processes in higher-priority queue first
- Risk of starvation for lower queues

**Example**:
```
Queue 1 (High): [P1, P2]  → Always execute first
Queue 2 (Low):  [P3, P4]  → Only if Queue 1 empty

If P3 is running and P1 arrives:
- P3 preempted
- P1 executes
- P3 may starve if Queue 1 always has processes
```

#### 2. Time Slicing
- Each queue gets certain CPU time percentage
- Example: 80% to foreground, 20% to background

**Example**:
```
Foreground: 80% CPU time → RR with q=8ms
Background: 20% CPU time → FCFS

In 100 ms:
- Foreground gets 80 ms
- Background gets 20 ms
```

### Example Scenario:

```
Queue 1 (System - Highest priority): P1(10ms)
Queue 2 (Interactive - RR q=4ms): P2(8ms), P3(6ms)
Queue 3 (Batch - FCFS): P4(20ms), P5(15ms)

Execution (Fixed Priority):
0-10:   P1 completes (Queue 1)
10-14:  P2 (Queue 2, first 4ms)
14-18:  P3 (Queue 2, first 4ms)
18-22:  P2 (Queue 2, next 4ms, completes)
22-24:  P3 (Queue 2, remaining 2ms, completes)
24-44:  P4 (Queue 3, completes)
44-59:  P5 (Queue 3, completes)
```

**Advantages**:
- Different treatment for different process types
- Flexible
- Low scheduling overhead
- Good for systems with distinct process classes

**Disadvantages**:
- Starvation possible
- Inflexible (process stuck in assigned queue)
- Complex to implement

---

### Multilevel Feedback Queue Scheduling

**Enhancement** of multilevel queue where processes can move between queues.

**Rules**:
1. Process enters topmost queue
2. If uses full quantum, moves to lower queue (CPU-bound)
3. If blocks before quantum, stays in same or moves to higher queue (I/O-bound)
4. Lower queues have longer quantums

**Structure**:
```
Queue 0 (RR, q=8ms)   ← Entry point
    ↓ (if uses full quantum)
Queue 1 (RR, q=16ms)
    ↓ (if uses full quantum)
Queue 2 (FCFS)        ← CPU-bound processes end up here
```

**Example**:
```
P1 arrives:
- Start in Queue 0 (q=8ms)
- Uses full 8ms → move to Queue 1
- Uses full 16ms → move to Queue 2
- Runs FCFS in Queue 2 (CPU-bound process)

P2 arrives:
- Start in Queue 0 (q=8ms)
- Blocks after 2ms (I/O) → stays in Queue 0
- Returns from I/O → back to Queue 0 (interactive process)
```

**Advantages**:
- Adaptive (adjusts to process behavior)
- Favors I/O-bound processes
- No starvation (aging can promote processes)
- Separates CPU-bound from I/O-bound automatically

**Disadvantages**:
- Complex to implement
- Higher overhead
- Difficult to tune parameters

---

## Comparison of Scheduling Algorithms

### Summary Table:

| Algorithm | Preemptive | Avg Wait Time | Starvation | Complexity | Overhead | Best For |
|-----------|------------|---------------|------------|------------|----------|----------|
| **FCFS** | No | High | No | Low | Low | Batch systems |
| **SJF** | No | Optimal | Yes | Medium | Low | Known burst times |
| **SRTF** | Yes | Optimal | Yes | High | Medium | Short processes |
| **Priority** | Can be | Varies | Yes | Medium | Low | Important tasks |
| **RR** | Yes | Medium | No | Medium | High | Time-sharing |
| **MLQ** | Yes | Varies | Possible | High | Medium | Mixed workloads |
| **MLFQ** | Yes | Good | No | Very High | High | General purpose |

### Detailed Comparison:

#### 1. Waiting Time Comparison:

```
Processes: P1(24), P2(3), P3(3)

FCFS: Avg WT = 17 ms
SJF:  Avg WT = 3 ms  ✓ (Best)
RR(4): Avg WT = 5.67 ms
```

#### 2. Response Time Comparison:

```
Processes: P1(10), P2(10), P3(10)

FCFS: Resp Times = 0, 10, 20
      Avg = 10 ms

RR(2): Resp Times = 0, 2, 4
       Avg = 2 ms  ✓ (Better for interactive)
```

#### 3. Turnaround Time Comparison:

```
Process  Arrival  Burst
P1       0        8
P2       1        4
P3       2        9
P4       3        5

FCFS TAT: 21.5 ms
SJF TAT:  13 ms    ✓ (Best)
SRTF TAT: 11.75 ms ✓ (Even better)
RR(4) TAT: 14.25 ms
```

### Real-World Usage:

| OS | Scheduling Algorithm |
|----|----------------------|
| **Windows** | Multilevel Feedback Queue (32 priority levels) |
| **Linux** | Completely Fair Scheduler (CFS) - Red-Black tree |
| **macOS** | Multilevel Feedback Queue |
| **Real-Time OS** | Priority-Based Preemptive |
| **Embedded** | Rate Monotonic / EDF |

### Choosing the Right Algorithm:

**Consider**:
1. **System Type**: Batch vs Interactive vs Real-time
2. **Process Types**: CPU-bound vs I/O-bound
3. **Requirements**: Response time vs Throughput
4. **Fairness**: Prevent starvation
5. **Overhead**: Context switch cost

**Guidelines**:
- **Batch Systems**: FCFS or SJF
- **Interactive Systems**: RR or MLFQ
- **Real-Time Systems**: Priority scheduling
- **General Purpose**: MLFQ or CFS
- **Known Workloads**: SJF/SRTF
- **Unknown Workloads**: RR or MLFQ

---

## Interview Questions

### Basic Level:

1. **What is CPU scheduling? Why is it needed?**
   - Answer: CPU scheduling is selecting which process from ready queue gets CPU. Needed for multitasking, resource optimization, improved response time, and fair CPU time distribution. Maximizes CPU utilization and throughput.

2. **Explain the convoy effect.**
   - Answer: Occurs when short processes wait behind a long process, causing high average waiting time. Common with FCFS. Example: One long CPU-bound process (24ms) followed by three short I/O-bound processes (3ms each). Short processes form "convoy" behind long one. Solution: SJF or RR scheduling.

3. **What is the difference between preemptive and non-preemptive scheduling?**
   - Answer: Non-preemptive: Process keeps CPU until blocks or terminates voluntarily. Preemptive: OS can forcibly remove process (time expiration, higher priority arrival). Preemptive better for time-sharing, non-preempt simpler with lower overhead.

4. **Compare FCFS and SJF scheduling.**
   - Answer: FCFS: Execute in arrival order, simple, suffers convoy effect, high wait time. SJF: Execute shortest first, optimal average wait time, needs burst prediction, can starve long processes. SJF always better for average wait time but harder to implement.

5. **What is a time quantum in Round Robin? How to choose it?**
   - Answer: Time slice given to each process before preemption. Too small = high overhead (context switches), too large = approaches FCFS (poor response). Typical: 10-100ms. Rule: 80% of CPU bursts should complete within one quantum. Balance between response time and overhead.

### Intermediate Level:

6. **Calculate average waiting time for FCFS: P1(24,0), P2(3,0), P3(3,0) where (burst, arrival).**
   - Answer:
     ```
     P1: 0-24      WT = 0
     P2: 24-27     WT = 24
     P3: 27-30     WT = 27
     
     Avg WT = (0 + 24 + 27) / 3 = 17 ms
     ```

7. **Same processes with SJF, calculate average waiting time.**
   - Answer:
     ```
     Order: P2, P3, P1 (sort by burst)
     
     P2: 0-3       WT = 0
     P3: 3-6       WT = 3
     P1: 6-30      WT = 6
     
     Avg WT = (0 + 3 + 6) / 3 = 3 ms (much better!)
     ```

8. **Explain Multilevel Queue scheduling. When is it useful?**
   - Answer: Ready queue divided into separate queues by process type. Each queue has own algorithm. Example: System (FCFS), Interactive (RR), Batch (FCFS). Scheduling between queues: fixed priority or time slicing. Useful for systems with distinct process classes (foreground/background, high/low priority). Can cause starvation if not careful.

9. **What is aging in priority scheduling? Why is it needed?**
   - Answer: Gradually increasing priority of waiting processes over time. Prevents starvation of low-priority processes. Example: Increase priority by 1 every 10 seconds of waiting. Eventually even lowest priority process gets high enough priority to execute. Trade-off: Overhead of updating priorities.

10. **Compare SJF and SRTF with example.**
    - Answer:
      ```
      Processes: P1(8,0), P2(4,1), P3(9,2), P4(5,3)
      
      SJF (non-preemptive):
      0-8: P1, 8-12: P2, 12-17: P4, 17-26: P3
      Avg WT = 7 ms
      
      SRTF (preemptive):
      0-1: P1, 1-5: P2, 5-10: P4, 10-17: P1, 17-26: P3
      Avg WT = 6.5 ms (better but more context switches)
      ```

### Advanced Level:

11. **How do modern OSes like Linux implement scheduling?**
    - Answer: Linux uses Completely Fair Scheduler (CFS):
      - Virtual runtime (vruntime) tracks CPU time
      - Red-black tree for O(log n) operations
      - Picks process with smallest vruntime
      - Nice values affect weight (priority)
      - No fixed time quantum (dynamic)
      - Handles real-time scheduling (SCHED_FIFO, SCHED_RR)
      - Supports CPU affinity and cgroups
      Very efficient for modern multi-core systems.

12. **Design scheduling algorithm for a web server handling requests. What factors would you consider?**
    - Answer:
      - Request types: Static (fast) vs Dynamic (slow) - separate queues
      - Priority Scheduling: Premium users get higher priority
      - Round Robin for fairness among same-priority requests
      - Aging to prevent starvation
      - Connection limits per client (prevent DoS)
      - I/O-bound nature: Small quantum (10-20ms)
      - CPU affinity: Keep connections on same core (cache efficiency)
      - Multilevel Feedback Queue: New requests in high-priority queue, move down if CPU-intensive
      - Load balancing across cores

13. **Explain how to predict CPU burst time using exponential averaging.**
    - Answer:
      Formula: τ(n+1) = α * t(n) + (1-α) * τ(n)
      
      Example (α=0.5, τ0=10):
      ```
      Burst#  Actual(t)  Predicted(τ)  Calculation
      0       -          10            (initial)
      1       6          -             (happens)
      2       -          8             0.5*6 + 0.5*10 = 8
      2       4          8             (happens)
      3       -          6             0.5*4 + 0.5*8 = 6
      3       12         6             (happens)
      4       -          9             0.5*12 + 0.5*6 = 9
      ```
      
      α value:
      - α=0: History irrelevant (τ stays τ0)
      - α=1: Only recent burst matters
      - α=0.5: Balanced (commonly used)

14. **What is the optimal time quantum for Round Robin? Prove with examples.**
    - Answer:
      Rule: 80% CPU bursts < quantum
      
      Context switch time: 10μs
      
      Example 1: q = 100μs
      Overhead = 10/100 = 10% (very high!)
      
      Example 2: q = 1ms
      Overhead = 10/1000 = 1% (acceptable)
      
      Example 3: q = 10ms
      Overhead = 10/10000 = 0.1% (negligible)
      
      Example 4: q = 100ms
      Overhead = 10/100000 = 0.01% (negligible)
      Response time = 100ms * n (n processes) = long!
      
      Optimal: 10-20ms for interactive, 50-100ms for computation
      
      Trade-off graph:
      Response Time: increases with quantum
      Overhead: decreases with quantum
      Optimal: Where both are acceptable

15. **Compare lottery scheduling vs traditional priority scheduling.**
    - Answer:
      **Lottery Scheduling**:
      - Probabilistic approach
      - Processes get tickets
      - Random lottery picks winner
      - More tickets = higher probability
      - Example: P1(100 tickets), P2(50 tickets)
        P1 has 66% chance, P2 has 33% chance
      
      **Traditional Priority**:
      - Deterministic
      - Highest priority always runs
      - Can cause starvation
      
      **Lottery Advantages**:
      - No starvation (everyone eventually wins)
      - Responsive (fast priority changes = more tickets)
      - Simple
      - Handles fractional shares well
      
      **Lottery Disadvantages**:
      - Non-deterministic
      - May not execute in strict priority order
      - Randomness overhead

### Scenario-Based Questions:

16. **System has 5 processes arriving at same time with bursts: 10, 2, 1, 5, 8. Calculate average waiting time for FCFS, SJF, and determine which is better.**
    - Answer:
      ```
      FCFS (order: 10,2,1,5,8):
      WT: 0, 10, 12, 13, 18
      Avg: 53/5 = 10.6 ms
      
      SJF (order: 1,2,5,8,10):
      WT: 0, 1, 3, 8, 16
      Avg: 28/5 = 5.6 ms
      
      SJF is 47% better!
      Improvement most significant for shortest processes.
      ```

17. **A real-time system needs to schedule tasks with deadlines. Which algorithm and why?**
    - Answer:
      Best: **Earliest Deadline First (EDF)**
      - Optimal for dynamic priority real-time scheduling
      - Assigns priority based on deadline
      - Closest deadline = highest priority
      
      Alternative: **Rate Monotonic Scheduling (RMS)**
      - For periodic tasks
      - Shorter period = higher priority
      - Simpler but less efficient than EDF
      
      Why not RR or FCFS?
      - RR: Can miss deadlines (no priority)
      - FCFS: Can miss deadlines (no reordering)
      - Priority: Works but need to set correctly
      
      Example (EDF):
      Task A: deadline 20ms
      Task B: deadline 50ms
      Task C: deadline 30ms
      Order: A → C → B

18. **User complains application is sluggish. You find 1000+ processes in ready queue. What scheduling issues might exist and how to fix?**
    - Answer:
      **Problems**:
      - High context switch overhead
      - CPU over subscription
      - Possible thread pool exhaustion
      - Memory thrashing if swapping
      - Poor quantum selection
      
      **Diagnostics**:
      ```bash
      # Check context switches
      vmstat 1
      
      # Check run queue
      top (check load average)
      
      # Check process states
      ps aux | awk '{print $8}' | sort | uniq -c
      ```
      
      **Solutions**:
      1. Increase time quantum (reduce context switches)
      2. Limit process count (ulimit, cgroups)
      3. Add CPU cores
      4. Nice priority for less important processes
      5. CPU affinity to reduce cache misses
      6. Kill unnecessary processes
      7. Move some processes to other servers
      8. Investigate why so many processes (bug?)

19. **Design scheduling for a video encoding system with multiple priority levels.**
    - Answer:
      **Multilevel Feedback Queue Design**:
      
      Queue 0 (Highest - Real-time preview):
      - Algorithm: Priority Preemptive
      - Quantum: Not applicable (runs to completion)
      - Priority: 0 (highest)
      - Use: Live preview rendering
      
      Queue 1 (High - Interactive editing):
      - Algorithm: RR
      - Quantum: 10ms
      - Priority: 1
      - Use: User interface, scrubbing
      
      Queue 2 (Medium - Background encoding):
      - Algorithm: RR
      - Quantum: 100ms
      - Priority: 2
      - Moves to Queue 3 if uses full quantum 3 times
      
      Queue 3 (Low - Batch processing):
      - Algorithm: FCFS
      - Priority: 3
      - Use: Long encodes, exports
      
      **Inter-queue scheduling**: 80% to Queue 0-1, 20% to Queue 2-3
      
      **Additional**:
      - CPU affinity: Pin encoding threads to specific cores
      - I/O priority: High for reading source files
      - Memory locking: Prevent swapping of active buffers
      - Nice values: +10 for batch, -10 for interactive

20. **Calculate response time, waiting time, and turnaround time for RR with quantum=4: P1(10,0), P2(4,1), P3(5,2).**
    - Answer:
      ```
      Timeline:
      0-4:   P1 (6 left)
      4-8:   P2 (0 left) ← P2 completes here
      8-12:  P3 (1 left)
      12-16: P1 (2 left)
      16-17: P3 completes
      17-19: P1 completes
      
      Process  AT  BT  CT  TAT  WT  RT
      P1       0   10  19  19   9   0
      P2       1   4   8   7    3   3  (first run at 4)
      P3       2   5   17  15   10  6  (first run at 8)
      
      Calculations:
      TAT = CT - AT
      WT = TAT - BT
      RT = First CPU time - AT
      
      Averages:
      Avg TAT = (19+7+15)/3 = 13.67 ms
      Avg WT = (9+3+10)/3 = 7.33 ms
      Avg RT = (0+3+6)/3 = 3 ms
      ```

---

**End of CPU Scheduling Notes**
