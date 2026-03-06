# Deadlock in Operating Systems

## Table of Contents
1. [What is Deadlock?](#what-is-deadlock)
2. [Conditions for Deadlock](#conditions-for-deadlock)
3. [Resource Allocation Graph](#resource-allocation-graph)
4. [Deadlock Handling Methods](#deadlock-handling-methods)
5. [Deadlock Prevention](#deadlock-prevention)
6. [Deadlock Avoidance](#deadlock-avoidance)
7. [Deadlock Detection and Recovery](#deadlock-detection-and-recovery)
8. [Interview Questions](#interview-questions)

---

## What is Deadlock?

**Deadlock**: A situation where a set of processes are blocked because each process is holding a resource and waiting for another resource held by another process in the set.

### Real-World Analogy:

**Traffic Intersection Deadlock**:
```
        Cars from North ↓
                |
                V
    <--- Cars   +   Cars --->
    from West   |   from East
                |
                ^
                |
        Cars from South ↑
        
All cars enter intersection simultaneously,
each waiting for car ahead to move = DEADLOCK!
```

### Example in Computing:

```c
// Thread 1
pthread_mutex_lock(&mutex1);
// ... do some work ...
pthread_mutex_lock(&mutex2);  // Wait for mutex2
// ... critical section ...
pthread_mutex_unlock(&mutex2);
pthread_mutex_unlock(&mutex1);

// Thread 2
pthread_mutex_lock(&mutex2);
// ... do some work ...
pthread_mutex_lock(&mutex1);  // Wait for mutex1
// ... critical section ...
pthread_mutex_unlock(&mutex1);
pthread_mutex_unlock(&mutex2);
```

**Deadlock Scenario**:
```
Time T1: Thread 1 locks mutex1
Time T2: Thread 2 locks mutex2
Time T3: Thread 1 waits for mutex2 (held by Thread 2)
Time T4: Thread 2 waits for mutex1 (held by Thread 1)
Result: Both threads wait forever = DEADLOCK!
```

### System Model:

**Resource Types**: R₁, R₂, ..., Rₘ (CPU cycles, memory, I/O devices, files, semaphores)

**Each resource type** Rᵢ has Wᵢ instances.

**Process utilizes resource**:
1. **Request**: Process requests resource (wait if not available)
2. **Use**: Process uses resource
3. **Release**: Process releases resource

---

## Conditions for Deadlock

**Four necessary conditions** must hold simultaneously for deadlock to occur:

### 1. Mutual Exclusion
- At least one resource must be held in non-sharable mode
- Only one process can use resource at a time
- If another process requests, it must wait until resource is released

**Example**: Printer can only be used by one process at a time.

### 2. Hold and Wait
- A process must be holding at least one resource
- And waiting to acquire additional resources held by other processes

**Example**: 
```c
Process P1:
  Hold: Resource A
  Wait for: Resource B

Process P2:
  Hold: Resource B
  Wait for: Resource A
```

### 3. No Preemption
- Resources cannot be forcibly taken away
- Resource can be released only voluntarily by the process holding it
- After process has completed its task

**Example**: Cannot forcibly take mutex from a thread.

### 4. Circular Wait
- There exists a set of processes {P₀, P₁, ..., Pₙ} such that:
  - P₀ is waiting for resource held by P₁
  - P₁ is waiting for resource held by P₂
  - ...
  - Pₙ is waiting for resource held by P₀

**Example**:
```
P1 → waits for → R1 (held by P2)
P2 → waits for → R2 (held by P3)
P3 → waits for → R3 (held by P1)

Forms a cycle: P1 → P2 → P3 → P1
```

### Important Note:
**All four conditions must be present** for deadlock to occur. If we can prevent even one condition, deadlock cannot occur.

---

## Resource Allocation Graph

**Resource Allocation Graph (RAG)**: Directed graph to describe deadlocks.

### Components:

1. **Vertices (V)**:
   - **Process vertices**: P = {P₁, P₂, ..., Pₙ} (circles)
   - **Resource vertices**: R = {R₁, R₂, ..., Rₘ} (rectangles)

2. **Edges (E)**:
   - **Request edge**: Pᵢ → Rⱼ (process requests resource)
   - **Assignment edge**: Rⱼ → Pᵢ (resource assigned to process)

### Notation:
- **Dots inside resource rectangle** = number of instances
- **Arrow** = direction of relationship

### Example 1: No Deadlock

```
P1 ----→ R1 ----→ P2
         
P3 ←---- R2 ←---- P2

Resources: R1 (1 instance), R2 (1 instance)
Processes: P1, P2, P3

P1 requests R1 (assigned to P2)
P2 holds R1, requests R2
P2 holds R2 (assigned to P3)

No cycle → No deadlock (yet P1 waits)
```

### Example 2: Deadlock Present

```
    ┌──→ R1 ──→ P2 ──→ R2 ──┐
    |                       |
    P1 ←──────────────────── ┘

P1 holds R1, requests R2
P2 holds R2, requests R1

Cycle: P1 → R1 → P2 → R2 → P1
Cycle exists → DEADLOCK!
```

### Example 3: Cycle but No Deadlock (Multiple Instances)

```
    P1 ──→ R1(••) ──→ P2
     ↑              ↓
     |              R2(•)
     |              ↓
     └──────────── P3

R1 has 2 instances: 1 assigned to P2, 1 free
P1 requests R1 (can get free instance)
Cycle exists but NO deadlock (free resources available)
```

### Rules:

1. **If graph has no cycle** → No deadlock
2. **If graph has cycle**:
   - If only **one instance per resource type** → Deadlock
   - If **multiple instances** → Possibility of deadlock (not certain)

### Complex Example:

```
Resources: 
  R1 (1 instance)
  R2 (2 instances)
  R3 (1 instance)
  R4 (3 instances)

Processes: P1, P2, P3

Current State:
P1 holds R2
P2 holds R1, R2
P3 holds R3

Requests:
P1 requests R1
P2 requests R3
P3 requests R2

RAG:
P1 → R1 → P2 → R3 → P3 → R2 → P1 (cycle)
P1 → R1 → P2 → R3 → P3 → R2 → P2 (cycle)

Since one instance of R2 still available, P3 might get it.
Possibility of deadlock but not certain.
```

---

## Deadlock Handling Methods

### 1. Deadlock Prevention
- Ensure at least one of the four necessary conditions cannot hold
- Deny one of the four conditions

### 2. Deadlock Avoidance
- Dynamically examine resource-allocation state
- Ensure system never enters deadlock state
- Requires advance information

### 3. Deadlock Detection and Recovery
- Allow deadlock to occur
- Detect it
- Recover from it

### 4. Ignore the Problem
- Ostrich algorithm
- Assume deadlock never occurs
- Used by most operating systems (Windows, Linux)
- Cheaper than prevention/avoidance
- Rely on user to reboot

---

## Deadlock Prevention

**Goal**: Ensure at least one of the four necessary conditions cannot hold.

### 1. Break Mutual Exclusion

**Idea**: Make resources sharable.

**Approaches**:
- Use read-only files (sharable)
- Spooling (printer spooling - only spooler has access)

**Limitations**:
- Not always possible (e.g., mutex, printer can't be shared)
- Some resources inherently non-sharable

**Example**:
```c
// Instead of exclusive printer access:
// Use print spooler that accepts all requests
// Only spooler process has actual printer access
void print_spooler() {
    while (1) {
        if (queue_not_empty()) {
            job = dequeue();
            send_to_printer(job);
        }
    }
}

// Processes just add to queue (non-exclusive)
void print(data) {
    enqueue(&print_queue, data);
}
```

### 2. Break Hold and Wait

**Idea**: Prevent process from holding resources while waiting for others.

**Protocol 1**: Request all resources at once
```c
// Request all resources before starting
mutex_lock(&all_resources_lock);
acquire_all_resources();  // Get mutex1, mutex2, fileA, fileB, etc.
mutex_unlock(&all_resources_lock);

// Use resources
// ...

release_all_resources();
```

**Protocol 2**: Request resources only when have none
```c
// Release all current resources before requesting new ones
release_all_current_resources();
request_new_resources();
```

**Disadvantages**:
- **Low resource utilization**: Resources allocated but not used
- **Starvation**: Process needing many resources may wait forever
- **Impractical**: Don't always know all needed resources in advance

**Example**:
```c
// BAD: Hold and Wait
pthread_mutex_lock(&mutex1);
// ... work ...
pthread_mutex_lock(&mutex2);  // Hold mutex1, wait for mutex2

// GOOD: Request all at once
pthread_mutex_lock(&master_lock);
pthread_mutex_lock(&mutex1);
pthread_mutex_lock(&mutex2);
pthread_mutex_unlock(&master_lock);
// ... work ...
pthread_mutex_unlock(&mutex2);
pthread_mutex_unlock(&mutex1);
```

### 3. Break No Preemption

**Idea**: Allow resources to be preempted.

**Protocol**:
- If process requests resource that's unavailable
- Preempt resources currently held by requesting process
- Requesting process restarted only when it can get all resources

**Example**:
```c
bool acquire_resources() {
    if (try_lock(mutex1) == SUCCESS) {
        if (try_lock(mutex2) == SUCCESS) {
            return true;  // Got both
        } else {
            // Couldn't get mutex2, release mutex1
            unlock(mutex1);  // PREEMPTION!
            return false;
        }
    }
    return false;
}

while (!acquire_resources()) {
    sleep(random_time);  // Backoff
}
```

**Applicable to**:
- Resources whose state can be easily saved and restored (CPU registers, memory)

**Not applicable to**:
- Printers, mutex locks (can't preempt)

### 4. Break Circular Wait

**Idea**: Impose total ordering on resource types.

**Protocol**: 
- Number all resource types: R₁, R₂, ..., Rₙ
- Request resources in increasing order
- Can only request Rⱼ if all held resources Rᵢ have i < j

**Example**:
```c
// Resource numbering:
// mutex1 = Resource 1
// mutex2 = Resource 2
// mutex3 = Resource 3

// ALWAYS acquire in order: mutex1 → mutex2 → mutex3

// Thread 1:
pthread_mutex_lock(&mutex1);  // Resource 1
pthread_mutex_lock(&mutex2);  // Resource 2
// work
pthread_mutex_unlock(&mutex2);
pthread_mutex_unlock(&mutex1);

// Thread 2:
pthread_mutex_lock(&mutex1);  // Resource 1 (same order!)
pthread_mutex_lock(&mutex3);  // Resource 3
// work
pthread_mutex_unlock(&mutex3);
pthread_mutex_unlock(&mutex1);

// No circular wait possible!
```

**Why it works**:
- Cannot form cycle if all processes request in same order
- For cycle P₁ → R₁ → P₂ → R₂ → P₁:
  - P₁ holds R₁ (order i), requests R₂ (order j where j > i)
  - P₂ holds R₂ (order j), requests R₁ (order i where i < j)
  - Violates ordering rule!

**Bank Account Example** (prevents deadlock):
```c
void transfer(Account *from, Account *to, int amount) {
    // Always lock account with smaller ID first
    Account *first = (from->id < to->id) ? from : to;
    Account *second = (from->id < to->id) ? to : from;
    
    lock(first);   // Lower ID first
    lock(second);  // Higher ID second
    
    from->balance -= amount;
    to->balance += amount;
    
    unlock(second);
    unlock(first);
}
```

**Disadvantages**:
- Need to know resource dependencies in advance
- May not match natural program structure
- May reduce concurrency

---

## Deadlock Avoidance

**Goal**: Dynamically examine resource allocation state and ensure circular wait never occurs.

**Requires**: Advance information about maximum resource needs.

### Safe State

**Safe State**: System can allocate resources to each process in some order and still avoid deadlock.

**Formally**: Sequence <P₁, P₂, ..., Pₙ> is safe if for each Pᵢ:
- Resources that Pᵢ can still request can be satisfied by currently available resources + resources held by all Pⱼ where j < i

**Example**:
```
3 processes: P1, P2, P3
Total resources: 12

          Maximum    Current    Need
Process   Need       Allocation (Max - Current)
P1        10         5          5
P2        4          2          2
P3        9          2          7

Available: 3

Safe sequence check:
1. Can P2 finish with available (3)?
   P2 needs 2, available = 3 ✓
   After P2: available = 3 + 2 = 5

2. Can P1 finish with available (5)?
   P1 needs 5, available = 5 ✓
   After P1: available = 5 + 5 = 10

3. Can P3 finish with available (10)?
   P3 needs 7, available = 10 ✓
   After P3: available = 10 + 2 = 12

Safe sequence: <P2, P1, P3>
System is in SAFE state
```

**Unsafe State** ≠ Deadlock, but may lead to deadlock.

```
If we allocated 1 more to P3:

          Maximum    Current    Need
P1        10         5          5
P2        4          2          2
P3        9          3          6

Available: 2

Check:
- P2 needs 2, available = 2 ✓ (can finish)
  After P2: available = 4
- P1 needs 5, available = 4 ✗ (can't finish)
- P3 needs 6, available = 4 ✗ (can't finish)

No safe sequence exists!
System is in UNSAFE state (may deadlock)
```

### Banker's Algorithm

**Banker's Algorithm**: Deadlock avoidance algorithm for multiple instances of resources.

**Data Structures**:
```
n = number of processes
m = number of resource types

Available[m]: Available instances of each resource
Max[n][m]: Maximum demand of each process
Allocation[n][m]: Current allocation to each process
Need[n][m]: Remaining resource need
            Need[i][j] = Max[i][j] - Allocation[i][j]
```

**Safety Algorithm**:
```
1. Work = Available
   Finish[i] = false for all i

2. Find i such that:
   Finish[i] == false
   Need[i] <= Work
   
   If no such i exists, go to step 4

3. Work = Work + Allocation[i]
   Finish[i] = true
   Go to step 2

4. If Finish[i] == true for all i:
      System is in safe state
   Else:
      System is in unsafe state
```

**Resource Request Algorithm**:
```
Process Pi requests Request[m]:

1. If Request[i] > Need[i]:
      Error (requesting more than declared maximum)

2. If Request[i] > Available:
      Wait (resources not available)

3. Pretend to allocate:
      Available = Available - Request[i]
      Allocation[i] = Allocation[i] + Request[i]
      Need[i] = Need[i] - Request[i]

4. Run Safety Algorithm:
   If safe:
      Actually allocate resources
   Else:
      Rollback, make process wait
```

**Example**:

```
5 processes: P0, P1, P2, P3, P4
3 resource types: A, B, C

        Allocation      Max         Need       Available
         A B C          A B C       A B C       A B C
P0       0 1 0         7 5 3       7 4 3
P1       2 0 0         3 2 2       1 2 2       3 3 2
P2       3 0 2         9 0 2       6 0 0
P3       2 1 1         2 2 2       0 1 1
P4       0 0 2         4 3 3       4 3 1

Check if system is in safe state:

1. Find process that can finish with Available (3,3,2):
   P1: Need(1,2,2) <= (3,3,2) ✓
   
2. After P1: Available = (3,3,2) + (2,0,0) = (5,3,2)
   P3: Need(0,1,1) <= (5,3,2) ✓
   
3. After P3: Available = (5,3,2) + (2,1,1) = (7,4,3)
   P4: Need(4,3,1) <= (7,4,3) ✓
   
4. After P4: Available = (7,4,3) + (0,0,2) = (7,4,5)
   P2: Need(6,0,0) <= (7,4,5) ✓
   
5. After P2: Available = (7,4,5) + (3,0,2) = (10,4,7)
   P0: Need(7,4,3) <= (10,4,7) ✓

Safe sequence: <P1, P3, P4, P2, P0>
System is SAFE!
```

**Request Example**:

```
P1 requests (1,0,2):

1. Request(1,0,2) <= Need(1,2,2)? 
   (1,0,2) <= (1,2,2) ✓

2. Request(1,0,2) <= Available(3,3,2)?
   (1,0,2) <= (3,3,2) ✓

3. Pretend to allocate:
   Available = (3,3,2) - (1,0,2) = (2,3,0)
   Allocation[P1] = (2,0,0) + (1,0,2) = (3,0,2)
   Need[P1] = (1,2,2) - (1,0,2) = (0,2,0)

4. Run safety algorithm with new state:
   Try P1: Need(0,2,0) <= (2,3,0) ✓
   After P1: (2,3,0) + (3,0,2) = (5,3,2)
   Try P3: Need(0,1,1) <= (5,3,2) ✓
   ... (continue)
   
   If safe sequence exists: Grant request
   Else: Make P1 wait, rollback
```

**Implementation**:

```c
#define NUM_PROCESSES 5
#define NUM_RESOURCES 3

int available[NUM_RESOURCES] = {3, 3, 2};
int max[NUM_PROCESSES][NUM_RESOURCES] = {
    {7, 5, 3},
    {3, 2, 2},
    {9, 0, 2},
    {2, 2, 2},
    {4, 3, 3}
};
int allocation[NUM_PROCESSES][NUM_RESOURCES] = {
    {0, 1, 0},
    {2, 0, 0},
    {3, 0, 2},
    {2, 1, 1},
    {0, 0, 2}
};
int need[NUM_PROCESSES][NUM_RESOURCES];

void calculate_need() {
    for (int i = 0; i < NUM_PROCESSES; i++) {
        for (int j = 0; j < NUM_RESOURCES; j++) {
            need[i][j] = max[i][j] - allocation[i][j];
        }
    }
}

bool is_safe() {
    int work[NUM_RESOURCES];
    bool finish[NUM_PROCESSES] = {false};
    
    // Initialize work = available
    for (int i = 0; i < NUM_RESOURCES; i++)
        work[i] = available[i];
    
    int count = 0;
    while (count < NUM_PROCESSES) {
        bool found = false;
        
        for (int i = 0; i < NUM_PROCESSES; i++) {
            if (!finish[i]) {
                // Check if need <= work
                bool can_allocate = true;
                for (int j = 0; j < NUM_RESOURCES; j++) {
                    if (need[i][j] > work[j]) {
                        can_allocate = false;
                        break;
                    }
                }
                
                if (can_allocate) {
                    // Add allocation to work
                    for (int j = 0; j < NUM_RESOURCES; j++)
                        work[j] += allocation[i][j];
                    
                    finish[i] = true;
                    found = true;
                    count++;
                    printf("Process P%d can finish\n", i);
                }
            }
        }
        
        if (!found) {
            printf("System is not in safe state!\n");
            return false;
        }
    }
    
    printf("System is in safe state!\n");
    return true;
}

bool request_resources(int process_id, int request[]) {
    // Check if request <= need
    for (int i = 0; i < NUM_RESOURCES; i++) {
        if (request[i] > need[process_id][i]) {
            printf("Error: Request exceeds maximum claim\n");
            return false;
        }
    }
    
    // Check if request <= available
    for (int i = 0; i < NUM_RESOURCES; i++) {
        if (request[i] > available[i]) {
            printf("Resources not available, process must wait\n");
            return false;
        }
    }
    
    // Pretend to allocate
    for (int i = 0; i < NUM_RESOURCES; i++) {
        available[i] -= request[i];
        allocation[process_id][i] += request[i];
        need[process_id][i] -= request[i];
    }
    
    // Check if safe
    if (is_safe()) {
        printf("Request granted\n");
        return true;
    } else {
        // Rollback
        for (int i = 0; i < NUM_RESOURCES; i++) {
            available[i] += request[i];
            allocation[process_id][i] -= request[i];
            need[process_id][i] += request[i];
        }
        printf("Request denied (would lead to unsafe state)\n");
        return false;
    }
}
```

**Limitations**:
- Requires advance knowledge of maximum resource needs
- Processes rarely know maximum needs in advance
- Number of processes not fixed
- Resources can become unavailable (break down)
- Too conservative (may deny safe allocations)

---

## Deadlock Detection and Recovery

**Approach**: Allow deadlocks to occur, detect them, and recover.

### Detection Algorithm

**For single instance per resource type**: Use wait-for graph (RAG simplified).

**Wait-For Graph**:
- Nodes: Processes
- Edge Pi → Pj: Pi waiting for resource held by Pj
- Deadlock exists if and only if graph contains cycle

**Example**:
```
RAG:
P1 → R1 → P2 → R2 → P3 → R1

Wait-For Graph (remove resources):
P1 → P2 → P3 → P1 (cycle!)

Deadlock detected!
```

**For multiple instances**: Use algorithm similar to Banker's.

**Data Structures**:
```
Available[m]: Available instances
Allocation[n][m]: Currently allocated
Request[n][m]: Current requests
```

**Detection Algorithm**:
```
1. Work = Available
   Finish[i] = false if Allocation[i] != 0
   Finish[i] = true if Allocation[i] == 0

2. Find i such that:
   Finish[i] == false
   Request[i] <= Work
   
   If no such i, go to step 4

3. Work = Work + Allocation[i]
   Finish[i] = true
   Go to step 2

4. If Finish[i] == false for some i:
      System is in deadlock
      Processes with Finish[i] == false are deadlocked
```

**Example**:

```
5 processes, 3 resource types

        Allocation      Request       Available
         A B C          A B C           A B C
P0       0 1 0         0 0 0            0 0 0
P1       2 0 0         2 0 2
P2       3 0 3         0 0 0
P3       2 1 1         1 0 0
P4       0 0 2         0 0 2

1. Work = (0,0,0)
   Finish = [false, false, false, false, false]
   
2. Find process:
   P0: Request(0,0,0) <= (0,0,0) ✓
   
3. Work = (0,0,0) + (0,1,0) = (0,1,0)
   Finish[P0] = true
   
4. P2: Request(0,0,0) <= (0,1,0) ✓
   Work = (0,1,0) + (3,0,3) = (3,1,3)
   Finish[P2] = true
   
5. P3: Request(1,0,0) <= (3,1,3) ✓
   Work = (3,1,3) + (2,1,1) = (5,2,4)
   Finish[P3] = true
   
6. P1: Request(2,0,2) <= (5,2,4) ✓
   Work = (5,2,4) + (2,0,0) = (7,2,4)
   Finish[P1] = true
   
7. P4: Request(0,0,2) <= (7,2,4) ✓
   Finish[P4] = true

All processes can finish → No deadlock!
```

**When to run detection**:
- Every time a request cannot be granted immediately
- At defined intervals (e.g., once per hour)
- When CPU utilization drops below 40%

### Recovery from Deadlock

#### 1. Process Termination

**Option A: Abort all deadlocked processes**
- Simple
- Expensive (lose all progress)

**Option B: Abort one process at a time**
- Keep aborting until deadlock cycle eliminated
- After each abort, run detection again
- **Which process to abort?**
  - Lowest priority
  - Least CPU time used
  - Fewest resources held
  - Can restart easily
  - Interactive vs batch

**Example**:
```c
void abort_deadlocked_processes() {
    while (deadlock_exists()) {
        Process *victim = select_victim();
        printf("Aborting process %d\n", victim->pid);
        kill_process(victim);
        reclaim_resources(victim);
        run_detection();
    }
}

Process* select_victim() {
    Process *victim = NULL;
    int min_priority = INT_MAX;
    
    for each deadlocked process p:
        if (p->priority < min_priority) {
            min_priority = p->priority;
            victim = p;
        }
    
    return victim;
}
```

#### 2. Resource Preemption

**Steps**:
1. **Selecting victim**: Which resources and processes to preempt?
2. **Rollback**: Return to safe state, restart from that state
3. **Starvation**: Ensure same process not always picked as victim

**Rollback Options**:
- **Total rollback**: Abort process, restart from beginning
- **Partial rollback**: Rollback to safe state (requires checkpoints)

**Preventing Starvation**:
- Include number of rollbacks in cost factor
- Limit rollback count per process

**Example**:
```c
typedef struct {
    int pid;
    int rollback_count;
    ResourceList *resources;
} Process;

Process* select_victim_with_fairness() {
    Process *victim = NULL;
    double min_cost = DBL_MAX;
    
    for each deadlocked process p:
        double cost = calculate_cost(p);
        // Adjust cost based on rollback history
        cost = cost / (p->rollback_count + 1);
        
        if (cost < min_cost) {
            min_cost = cost;
            victim = p;
        }
    
    return victim;
}

double calculate_cost(Process *p) {
    return p->cpu_time_used +
           p->memory_allocated +
           (10000 / p->priority) +
           p->resources_held;
}

void preempt_resources(Process *victim) {
    // Save process state (checkpoint)
    save_checkpoint(victim);
    
    // Take resources
    ResourceList *resources = victim->resources;
    while (resources != NULL) {
        release_resource(resources->resource);
        resources = resources->next;
    }
    
    // Increment rollback count
    victim->rollback_count++;
    
    // Limit starvation
    if (victim->rollback_count > MAX_ROLLBACKS) {
        victim->priority = MIN_PRIORITY;  // Boost priority
        victim->rollback_count = 0;
    }
}
```

### Combined Example:

```c
void handle_deadlock() {
    if (detect_deadlock()) {
        printf("Deadlock detected!\n");
        
        // Strategy 1: Try resource preemption first
        Process *victim = select_victim_with_fairness();
        
        if (victim->rollback_count < 3) {
            // Preempt resources
            preempt_resources(victim);
            printf("Resources preempted from P%d\n", victim->pid);
        } else {
            // Too many rollbacks, abort process
            abort_process(victim);
            printf("Process P%d aborted\n", victim->pid);
        }
        
        // Recheck
        if (detect_deadlock()) {
            handle_deadlock();  // Recursive
        }
    }
}
```

---

## Interview Questions

### Basic Level:

1. **What is deadlock? Give a real-world example.**
   - Answer: Deadlock is when processes wait for each other indefinitely. Real example: Four-way traffic intersection where cars from all directions enter simultaneously and each waits for car ahead to move. Computing example: Thread 1 holds Lock A, waits for Lock B. Thread 2 holds Lock B, waits for Lock A. Neither can proceed.

2. **What are the four necessary conditions for deadlock?**
   - Answer: (1) Mutual Exclusion: Resources non-sharable, (2) Hold and Wait: Process holds resources while waiting for others, (3) No Preemption: Resources can't be forcibly taken, (4) Circular Wait: Circular chain of processes waiting for resources. All four must hold simultaneously for deadlock.

3. **What is the difference between deadlock prevention and avoidance?**
   - Answer: Prevention: Ensure at least one of four conditions cannot hold, stricter, may reduce system performance but guarantees no deadlock. Avoidance: Allow all four conditions but make intelligent allocation decisions using info like Banker's algorithm, requires advance resource info, more flexible but complex.

4. **Explain Resource Allocation Graph (RAG).**
   - Answer: Directed graph showing resource allocation. Vertices: processes (circles) and resources (rectangles). Edges: request (P→R) and assignment (R→P). If no cycle → no deadlock. If cycle + single instance per resource → deadlock. If cycle + multiple instances → possible deadlock (need further analysis).

5. **What is safe state in deadlock avoidance?**
   - Answer: State where system can allocate resources to each process in some order and avoid deadlock. There exists safe sequence <P1,P2,...,Pn> where each Pi can get needed resources from available + resources held by all finished Pj (j<i). Safe state doesn't guarantee no processes wait, but guarantees all will eventually complete.

### Intermediate Level:

6. **How do you break circular wait condition?**
   - Answer: Impose total ordering on resource types. Number resources R1, R2, ..., Rn. Process can request Rj only if all held resources Ri have i<j. Example: Always acquire locks in consistent order (by ID). Thread acquiring account locks always locks lower-ID account first. Prevents cycle formation.

7. **Explain Banker's Algorithm with example.**
   - Answer: Deadlock avoidance algorithm. Maintains: Available (free resources), Max (max need), Allocation (currently held), Need (Max-Allocation). When process requests, pretend to allocate and run safety check. Safety: Find processes that can finish with available resources, add their allocation back, repeat. If all can finish → grant request. Else → deny (would cause unsafe state).

8. **What are the disadvantages of deadlock prevention strategies?**
   - Answer:
     - Mutual Exclusion: Many resources can't be sharable (locks, printers)
     - Hold and Wait: Low utilization (resources idle), starvation, need to know all resources upfront
     - No Preemption: Can't preempt all resources (printers), state save/restore overhead
     - Circular Wait: May not fit natural program flow, reduced concurrency
     All methods reduce system flexibility and performance.

9. **When should you run deadlock detection algorithm?**
   - Answer: Trade-off between:
     - Every request denial: High overhead but immediate detection
     - Fixed intervals (hourly): Lower overhead, delayed detection
     - When CPU < 40%: Adaptive, likely indicates blocking
     - On-demand: User suspects deadlock
     Choice depends on: frequency of deadlocks, overhead tolerance, response time requirements. High-frequency detection → fast recovery but expensive. Low-frequency → cheaper but longer deadlock duration.

10. **Compare process termination vs resource preemption for deadlock recovery.**
    - Answer:
      Process Termination:
      - Pros: Simple, guaranteed to work
      - Cons: Lose all work done, expensive restart
      - When: Long deadlocks, batch systems
      
      Resource Preemption:
      - Pros: Less work lost (partial rollback), cheaper
      - Cons: Need checkpointing, victim selection complex, starvation risk
      - When: Can save state easily, interactive systems
      
      Best: Try preemption first, terminate if rollbacks exceed threshold.

### Advanced Level:

11. **Prove that if all processes request resources in same order, circular wait cannot occur.**
    - Answer: Proof by contradiction. Assume circular wait exists with ordering:
      - Process Pi requests Ri (order i), holds Rj (order j < i)
      - For cycle: P1→R1→P2→R2→...→Pn→Rn→P1
      - P1 holds Rn, requests R1: order(Rn) > order(R1) = k1
      - P2 holds R1, requests R2: order(R1) > order(R2) = k2, so k1 > k2
      - ...
      - Pn holds Rn-1, requests Rn: order(Rn-1) > order(Rn) = kn
      - Results: k1 > k2 > ... > kn > k1
      - Contradiction! So no circular wait possible. QED.

12. **Design a deadlock detection system for database transactions.**
    - Answer:
      ```
      Data Structures:
      - Transaction Graph (wait-for)
      - Lock Table: Resource → {holder, waiters[]}
      - Transaction Table: TID → {locks_held, locks_waiting}
      
      Detection:
      1. Build wait-for graph from Lock Table
         Edge Ti → Tj if Ti waits for lock held by Tj
      2. Run cycle detection (DFS)
      3. If cycle found: deadlock detected
      
      Victim Selection:
      - Youngest transaction (least work done)
      - OR transaction with fewest locks held
      - OR transaction that's been rolled back least
      
      Recovery:
      - Abort victim transaction
      - Release all locks
      - Notify client to retry
      
      Optimization:
      - Timeout-based detection (abort after wait threshold)
      - Wound-wait or Wait-die schemes
      - Preventive: 2-phase locking + restart on conflict
      ```

13. **Explain Wait-Die and Wound-Wait schemes.**
    - Answer: Timestamp-based deadlock prevention schemes.
      
      **Wait-Die** (Non-preemptive):
      - Older transaction waits for younger
      - Younger dies (aborts) if requests lock held by older
      - Rule: If TS(Ti) < TS(Tj): Ti waits, else Ti dies
      
      **Wound-Wait** (Preemptive):
      - Older transaction preempts (wounds) younger
      - Younger waits for older
      - Rule: If TS(Ti) < TS(Tj): Tj dies, else Ti waits
      
      Example (TS=timestamp):
      ```
      T1(TS=10) holds Lock A
      T2(TS=20) requests Lock A
      
      Wait-Die: T2 younger, so dies (aborts)
      Wound-Wait: T2 younger, so waits
      
      T2(TS=20) holds Lock B
      T1(TS=10) requests Lock B
      
      Wait-Die: T1 older, so waits
      Wound-Wait: T1 older, so wounds T2 (T2 aborts)
      ```
      
      Both prevent deadlock by ensuring no circular wait.

14. **What is priority inversion? How does it relate to deadlock?**
    - Answer: Priority inversion: Low-priority task holds resource needed by high-priority task, high-priority blocked by low-priority. Made worse if medium-priority task preempts low-priority (delaying resource release further).
      
      Example (Mars Pathfinder bug):
      ```
      Low-priority thread holds lock
      High-priority thread blocks on lock
      Medium-priority thread preempts low-priority
      High-priority starves!
      ```
      
      Solutions:
      1. **Priority Inheritance**: Boost low-priority to high-priority temporarily
      2. **Priority Ceiling**: Resource gets priority equal to highest priority of all tasks that use it
      3. **Disable preemption**: During critical section
      
      Relation to deadlock: Both involve blocking. Priority inversion is indefinite blocking, deadlock is circular blocking. Both need careful resource management.

15. **Implement a deadlock detection algorithm for wait-for graph.**
    - Answer:
      ```c
      #define MAX_PROCESSES 100
      
      typedef struct {
          int adj[MAX_PROCESSES][MAX_PROCESSES];  // Adjacency matrix
          int num_processes;
      } Graph;
      
      bool dfs_has_cycle(Graph *g, int node, bool visited[], bool rec_stack[]) {
          visited[node] = true;
          rec_stack[node] = true;
          
          // Visit all neighbors
          for (int i = 0; i < g->num_processes; i++) {
              if (g->adj[node][i]) {  // Edge exists
                  if (!visited[i]) {
                      if (dfs_has_cycle(g, i, visited, rec_stack))
                          return true;
                  } else if (rec_stack[i]) {
                      // Back edge found = cycle!
                      return true;
                  }
              }
          }
          
          rec_stack[node] = false;  // Remove from recursion stack
          return false;
      }
      
      bool detect_deadlock(Graph *g) {
          bool visited[MAX_PROCESSES] = {false};
          bool rec_stack[MAX_PROCESSES] = {false};
          
          // Check for cycle starting from each unvisited node
          for (int i = 0; i < g->num_processes; i++) {
              if (!visited[i]) {
                  if (dfs_has_cycle(g, i, visited, rec_stack)) {
                      printf("Deadlock detected involving process %d\n", i);
                      return true;
                  }
              }
          }
          
          return false;
      }
      
      // Build wait-for graph from lock table
      Graph* build_wait_for_graph(LockTable *locks) {
          Graph *g = malloc(sizeof(Graph));
          g->num_processes = get_num_processes();
          
          // Initialize
          for (int i = 0; i < g->num_processes; i++)
              for (int j = 0; j < g->num_processes; j++)
                  g->adj[i][j] = 0;
          
          // For each resource
          for each resource r in locks:
              Process *holder = get_holder(r);
              for each process p in get_waiters(r):
                  // p waits for holder
                  g->adj[p->id][holder->id] = 1;
          
          return g;
      }
      ```

### Scenario-Based Questions:

16. **System with 3 processes and 12 identical resources. Max needs: P1=10, P2=4, P3=9. Current: P1=5, P2=2, P3=2. Is system in safe state?**
    - Answer:
      ```
      Available = 12 - (5+2+2) = 3
      Need: P1=5, P2=2, P3=7
      
      Check:
      P2 needs 2, available=3 ✓ Can finish
      After P2: available = 3+2 = 5
      
      P1 needs 5, available=5 ✓ Can finish
      After P1: available = 5+5 = 10
      
      P3 needs 7, available=10 ✓ Can finish
      
      Safe sequence: <P2, P1, P3>
      System is SAFE!
      
      If P3 requests 1 more:
      P3 current = 3, need = 6, available = 2
      No process can finish with 2:
      P1 needs 5 > 2
      P2 needs 2 = 2 (can finish!)
      After P2: available = 4
      P1 needs 5 > 4
      P3 needs 6 > 4
      UNSAFE state (should deny P3's request)
      ```

17. **Database: T1 holds Lock A, requests Lock B. T2 holds Lock B, requests Lock A. How to prevent?**
    - Answer: Solutions:
      1. **Lock Ordering**: Order locks by table/record ID. Always acquire in ascending order.
         ```sql
         -- Always lock lower ID first
         IF table1.id < table2.id THEN
             LOCK table1, table2
         ELSE
             LOCK table2, table1
         ```
      
      2. **Timeout**: Abort transaction after waiting too long
         ```
         SET lock_timeout = 10000; -- 10 seconds
         ```
      
      3. **Deadlock Detection**: DB detects cycle, aborts youngest transaction
         
      4. **Conservative 2PL**: Acquire all locks at start
         ```sql
         BEGIN TRANSACTION;
         LOCK TABLE accounts WHERE id IN (101, 102); -- Get both
         -- Do operations
         COMMIT;
         ```
      
      5. **Optimistic Locking**: No locks, check version at commit
         ```sql
         UPDATE accounts 
         SET balance = balance - 100, version = version + 1
         WHERE id = 101 AND version = @old_version;
         IF @@ROWCOUNT = 0 THEN ROLLBACK; -- Conflict
         ```

18. **Multi-threaded web server: requests may need multiple resources (DB, file, network). Design deadlock prevention.**
    - Answer:
      ```
      Strategy: Resource Hierarchy + Timeout
      
      1. Resource Ordering:
         DB_LOCK = 1
         FILE_LOCK = 2
         NETWORK_LOCK = 3
         
         Always acquire in order 1→2→3
      
      2. Implementation:
         acquire_resources(req) {
             needed = analyze_request(req);
             ordered = sort_by_hierarchy(needed);
             
             timeout = current_time() + 30sec;
             for resource in ordered:
                 if !try_lock_timeout(resource, timeout):
                     // Release all acquired
                     release_all(acquired);
                     return ERROR;
                 acquired.add(resource);
             
             return SUCCESS;
         }
      
      3. Timeout Handling:
         - Exponential backoff retry
         - After 3 retries, log and return error
         - Monitor timeout frequency (indicates contention)
      
      4. Additional Measures:
         - Connection pooling (reduce resource hold time)
         - Read replicas (reduce DB lock contention)
         - Async I/O (release locks during I/O wait)
         - Request prioritization (VIP requests time out slower)
      ```

19. **Operating system allows processes to dynamically create/destroy resources. How does this affect deadlock detection?**
    - Answer: Complications:
      - Resource count not fixed (dynamic Available in Banker's)
      - New processes arrive (can't precompute safe sequences)
      - Resource types change (algorithm assumptions violated)
      
      Solutions:
      1. **Conservative Approach**: Reserve max resources at creation
         ```
         Create resource type R:
           reserve max_instances from system pool
         Destroy R:
           return max_instances to pool
         ```
      
      2. **Dynamic Detection**: 
         - Recompute RAG after each resource create/destroy
         - More frequent detection runs
         - Cache invalidation on topology change
      
      3. **Hierarchical Allocation**:
         - Parent process "owns" child resources
         - Child destruction auto-releases resources
         - Prevents orphaned resources
      
      4. **Reference Counting**:
         - Track resource references
         - Auto-destroy when count reaches 0
         - Circular references still problematic
      
      5. **Best Practice**:
         - Limit dynamic resource creation
         - Use resource pools instead
         - Explicit cleanup phases
         - Garbage collection for orphaned resources

20. **Compare deadlock handling in Windows vs Linux.**
    - Answer:
      **Windows**:
      - Mostly ignores deadlock (Ostrich algorithm)
      - Relies on threads using timeout on wait operations
      - Critical sections have optional timeout (TryEnterCriticalSection)
      - Deadlock detection in kernel for IRQLs (interrupt request levels)
      - Wait Chain Traversal (WCT) API for debugging
      - User-space: Developer responsibility
      
      **Linux**:
      - Also mostly ignores (Ostrich algorithm)
      - Lockdep: Kernel lock validator (compile-time + runtime checking)
      - Detects potential deadlocks in lock ordering
      - Spinlocks have deadlock potential if interrupts not disabled
      - Futex (fast userspace mutex) has optional timeout
      - User-space: pthread_mutex_timedlock() for timeout
      - OOM killer as last resort (not deadlock-specific)
      
      **Both**:
      - Prevention: Encourage good practices (lock ordering)
      - Detection: Debugging tools, not runtime in production
      - Recovery: Usually requires intervention (reboot, kill process)
      - User-space: Application developer's responsibility
      
      **Real-time variants**:
      - RT-Linux, Windows RTOS: Priority inheritance protocols
      - Stricter deadlock prevention for deterministic behavior

---

**End of Deadlock Notes**
