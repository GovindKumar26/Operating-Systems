# Concurrency and Synchronization

## Table of Contents
1. [What is Concurrency?](#what-is-concurrency)
2. [Critical Section Problem](#critical-section-problem)
3. [Synchronization Mechanisms](#synchronization-mechanisms)
4. [Classic Synchronization Problems](#classic-synchronization-problems)
5. [LeetCode Concurrency Problems](#leetcode-concurrency-problems)
6. [Interview Questions](#interview-questions)

---

## What is Concurrency?

**Concurrency**: Multiple processes/threads executing during overlapping time periods. They may not execute at the same instant, but their execution times overlap.

### Concurrency vs Parallelism:

```
CONCURRENCY (Single Core):
Time →
Core: |--P1--|--P2--|--P1--|--P3--|--P2--|--P1--|
      (Interleaved execution, context switching)

PARALLELISM (Multi-Core):
Time →
Core 1: |------P1------|------P1------|
Core 2: |------P2------|------P2------|
Core 3: |------P3------|------P3------|
        (True simultaneous execution)
```

| Feature | Concurrency | Parallelism |
|---------|-------------|-------------|
| **Definition** | Multiple tasks in progress | Multiple tasks executing simultaneously |
| **Requirement** | Single or multi-core | Multi-core required |
| **Execution** | Interleaved | Simultaneous |
| **Purpose** | Structure program | Performance |
| **Example** | OS multitasking on single core | Matrix multiplication on GPU |

### Why Concurrency?

1. **Better CPU Utilization**: While one process waits for I/O, another can use CPU
2. **Improved Responsiveness**: UI remains responsive during long operations
3. **Resource Sharing**: Multiple threads share memory efficiently
4. **Performance**: Parallel execution on multi-core systems

### Challenges of Concurrency:

1. **Race Conditions**: Multiple threads access shared data simultaneously
2. **Deadlock**: Processes wait for each other indefinitely
3. **Starvation**: Process never gets resources
4. **Priority Inversion**: Low-priority process holds resource needed by high-priority

### Race Condition Example:

```c
#include <pthread.h>
#include <stdio.h>

int counter = 0;  // Shared variable

void* increment(void* arg) {
    for (int i = 0; i < 100000; i++) {
        counter++;  // NOT ATOMIC! Race condition!
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;
    
    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);
    
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    
    printf("Counter: %d\n", counter);  
    // Expected: 200000
    // Actual: Less than 200000 (race condition!)
    // Example output: 187453
    
    return 0;
}
```

**Why Race Condition?**

```assembly
# counter++ translates to:
LOAD R1, counter      # Read value
ADD R1, R1, 1         # Increment
STORE R1, counter     # Write back

# With two threads:
Thread 1: LOAD R1, counter    (R1 = 0)
Thread 2: LOAD R2, counter    (R2 = 0)  ← Race!
Thread 1: ADD R1, R1, 1        (R1 = 1)
Thread 2: ADD R2, R2, 1        (R2 = 1)
Thread 1: STORE R1, counter   (counter = 1)
Thread 2: STORE R2, counter   (counter = 1)  ← Lost update!

# Both threads incremented but counter only increased by 1!
```

---

## Critical Section Problem

**Critical Section**: Part of code where shared resources are accessed. Only one process should execute critical section at a time.

### Structure of Process:

```c
do {
    // Entry Section
    // Request permission to enter critical section
    
    // CRITICAL SECTION
    // Access shared resources
    
    // Exit Section
    // Release permission
    
    // Remainder Section
    // Other code
} while (TRUE);
```

### Requirements for Solution:

#### 1. Mutual Exclusion
Only one process can execute in critical section at a time.

#### 2. Progress
If no process is in critical section and some want to enter, only those not in remainder section can participate in decision. Selection cannot be postponed indefinitely.

#### 3. Bounded Waiting
There must be a limit on number of times other processes can enter critical section after a process has requested entry.

### Solution Attempts:

#### Attempt 1: Using Turn Variable (WRONG)

```c
// Shared variable
int turn = 0;  // 0 or 1

// Process P0:
while (turn != 0);  // Wait
// Critical section
turn = 1;
// Remainder section

// Process P1:
while (turn != 1);  // Wait
// Critical section
turn = 0;
// Remainder section
```

**Problem**: Violates progress! If P0 never wants to enter again, P1 is blocked even though no one is in critical section.

#### Attempt 2: Using Boolean Flags (WRONG)

```c
// Shared variables
boolean flag[2] = {FALSE, FALSE};

// Process P0:
flag[0] = TRUE;         // I want to enter
while (flag[1]);        // Wait if P1 wants to enter
// Critical section
flag[0] = FALSE;
// Remainder section

// Process P1:
flag[1] = TRUE;
while (flag[0]);
// Critical section
flag[1] = FALSE;
// Remainder section
```

**Problem**: Deadlock! Both can set flags before checking, both wait forever.

#### Attempt 3: Peterson's Solution (CORRECT)

```c
// Shared variables
boolean flag[2] = {FALSE, FALSE};
int turn;

// Process Pi:
flag[i] = TRUE;         // I want to enter
turn = j;               // Give priority to other
while (flag[j] && turn == j);  // Wait
// Critical section
flag[i] = FALSE;
// Remainder section
```

**Why it works**:
- **Mutual Exclusion**: If both in critical section, turn can only be i or j (not both)
- **Progress**: If Pj not interested, flag[j]=FALSE, Pi enters
- **Bounded Waiting**: If Pj waiting, turn will be set to i after Pi exits

**Complete Implementation**:

```c
#include <pthread.h>
#include <stdio.h>
#include <stdbool.h>

bool flag[2] = {false, false};
int turn;
int counter = 0;

void* process0(void* arg) {
    for (int i = 0; i < 100000; i++) {
        // Entry section
        flag[0] = true;
        turn = 1;
        while (flag[1] && turn == 1);
        
        // Critical section
        counter++;
        
        // Exit section
        flag[0] = false;
    }
    return NULL;
}

void* process1(void* arg) {
    for (int i = 0; i < 100000; i++) {
        // Entry section
        flag[1] = true;
        turn = 0;
        while (flag[0] && turn == 0);
        
        // Critical section
        counter++;
        
        // Exit section
        flag[1] = false;
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;
    
    pthread_create(&t1, NULL, process0, NULL);
    pthread_create(&t2, NULL, process1, NULL);
    
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    
    printf("Counter: %d\n", counter);  // Always 200000!
    
    return 0;
}
```

**Limitation**: Only works for 2 processes, busy waiting (wastes CPU).

---

## Synchronization Mechanisms

### 1. Locks (Mutex)

**Mutex** (Mutual Exclusion): Binary lock for critical section protection.

**Operations**:
- `acquire()` or `lock()`: Enter critical section
- `release()` or `unlock()`: Exit critical section

**Example**:

```c
#include <pthread.h>
#include <stdio.h>

pthread_mutex_t lock;
int counter = 0;

void* increment(void* arg) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&lock);    // Acquire lock
        counter++;                     // Critical section
        pthread_mutex_unlock(&lock);  // Release lock
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;
    pthread_mutex_init(&lock, NULL);
    
    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);
    
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    
    pthread_mutex_destroy(&lock);
    printf("Counter: %d\n", counter);  // Always 200000!
    
    return 0;
}
```

**Types of Locks**:

1. **Spinlock**: Busy-wait (keeps checking, wastes CPU)
   ```c
   while (lock == 1);  // Spin
   lock = 1;
   // Critical section
   lock = 0;
   ```

2. **Blocking Lock**: Sleeps until available (better for long waits)
   ```c
   pthread_mutex_lock();  // Blocks if locked
   ```

---

### 2. Semaphores

**Semaphore**: Integer variable accessed through two atomic operations.

**Operations**:
- `wait()` or `P()` or `down()`: Decrement, block if negative
- `signal()` or `V()` or `up()`: Increment, wake up waiting process

**Types**:

#### Binary Semaphore (Similar to Mutex)
- Value: 0 or 1
- Used for mutual exclusion

```c
semaphore mutex = 1;

wait(mutex);
// Critical section
signal(mutex);
```

#### Counting Semaphore
- Value: 0 to N
- Used for resource counting

```c
semaphore resources = 5;  // 5 resources available

wait(resources);    // Acquire resource
// Use resource
signal(resources);  // Release resource
```

**Implementation**:

```c
typedef struct {
    int value;
    struct process *list;  // Queue of waiting processes
} semaphore;

void wait(semaphore *S) {
    S->value--;
    if (S->value < 0) {
        // Add this process to S->list
        block();  // Sleep
    }
}

void signal(semaphore *S) {
    S->value++;
    if (S->value <= 0) {
        // Remove a process P from S->list
        wakeup(P);  // Wake up process
    }
}
```

**Example with POSIX Semaphores**:

```c
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>

sem_t semaphore;
int counter = 0;

void* increment(void* arg) {
    for (int i = 0; i < 100000; i++) {
        sem_wait(&semaphore);  // P operation
        counter++;
        sem_post(&semaphore);  // V operation
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;
    sem_init(&semaphore, 0, 1);  // Initialize to 1 (binary semaphore)
    
    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);
    
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    
    sem_destroy(&semaphore);
    printf("Counter: %d\n", counter);
    
    return 0;
}
```

---

### 3. Condition Variables

**Condition Variable**: Allows threads to wait for certain conditions.

**Operations**:
- `wait(cond, mutex)`: Release mutex, sleep until signaled, reacquire mutex
- `signal(cond)`: Wake up one waiting thread
- `broadcast(cond)`: Wake up all waiting threads

**Always used with mutex!**

**Example**:

```c
#include <pthread.h>
#include <stdio.h>
#include <stdbool.h>

pthread_mutex_t lock;
pthread_cond_t cond;
bool ready = false;

void* waiter(void* arg) {
    pthread_mutex_lock(&lock);
    
    while (!ready) {  // Always use while, not if!
        printf("Waiting...\n");
        pthread_cond_wait(&cond, &lock);  // Releases lock, sleeps, reacquires
    }
    
    printf("Condition met!\n");
    pthread_mutex_unlock(&lock);
    return NULL;
}

void* signaler(void* arg) {
    sleep(2);  // Simulate work
    
    pthread_mutex_lock(&lock);
    ready = true;
    pthread_cond_signal(&cond);  // Wake up waiter
    pthread_mutex_unlock(&lock);
    return NULL;
}

int main() {
    pthread_t t1, t2;
    
    pthread_mutex_init(&lock, NULL);
    pthread_cond_init(&cond, NULL);
    
    pthread_create(&t1, NULL, waiter, NULL);
    pthread_create(&t2, NULL, signaler, NULL);
    
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    
    pthread_cond_destroy(&cond);
    pthread_mutex_destroy(&lock);
    
    return 0;
}
```

**Why `while` instead of `if`?**

Spurious wakeups can occur (thread wakes up without signal). Always recheck condition.

---

### 4. Monitors

**Monitor**: High-level abstraction that combines mutex and condition variables.

**Characteristics**:
- Only one process can be active in monitor at a time
- Implicit mutual exclusion
- Built into some languages (Java `synchronized`)

**Java Example**:

```java
public class Counter {
    private int count = 0;
    
    // Synchronized method - implicit monitor
    public synchronized void increment() {
        count++;
    }
    
    public synchronized int getCount() {
        return count;
    }
}

// Usage
Counter counter = new Counter();

Thread t1 = new Thread(() -> {
    for (int i = 0; i < 100000; i++)
        counter.increment();
});

Thread t2 = new Thread(() -> {
    for (int i = 0; i < 100000; i++)
        counter.increment();
});

t1.start();
t2.start();
t1.join();
t2.join();

System.out.println(counter.getCount());  // Always 200000!
```

---

## Classic Synchronization Problems

### 1. Producer-Consumer Problem (Bounded Buffer)

**Scenario**: Producers create items, consumers consume items. Shared buffer with limited size.

**Constraints**:
1. Producer must wait if buffer is full
2. Consumer must wait if buffer is empty
3. Only one thread can access buffer at a time

**Solution with Semaphores**:

```c
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>
#include <stdlib.h>

#define BUFFER_SIZE 5

int buffer[BUFFER_SIZE];
int in = 0;   // Producer index
int out = 0;  // Consumer index

sem_t empty;  // Count empty slots
sem_t full;   // Count full slots
pthread_mutex_t mutex;

void* producer(void* arg) {
    int item;
    for (int i = 0; i < 10; i++) {
        item = rand() % 100;  // Produce item
        
        sem_wait(&empty);            // Wait for empty slot
        pthread_mutex_lock(&mutex);  // Enter critical section
        
        // Add item to buffer
        buffer[in] = item;
        printf("Produced: %d at %d\n", item, in);
        in = (in + 1) % BUFFER_SIZE;
        
        pthread_mutex_unlock(&mutex);  // Exit critical section
        sem_post(&full);               // Increment full count
    }
    return NULL;
}

void* consumer(void* arg) {
    int item;
    for (int i = 0; i < 10; i++) {
        sem_wait(&full);             // Wait for full slot
        pthread_mutex_lock(&mutex);  // Enter critical section
        
        // Remove item from buffer
        item = buffer[out];
        printf("Consumed: %d from %d\n", item, out);
        out = (out + 1) % BUFFER_SIZE;
        
        pthread_mutex_unlock(&mutex);  // Exit critical section
        sem_post(&empty);              // Increment empty count
        
        // Consume item
        usleep(100000);  // Simulate consumption
    }
    return NULL;
}

int main() {
    pthread_t prod, cons;
    
    sem_init(&empty, 0, BUFFER_SIZE);  // Initially all empty
    sem_init(&full, 0, 0);             // Initially none full
    pthread_mutex_init(&mutex, NULL);
    
    pthread_create(&prod, NULL, producer, NULL);
    pthread_create(&cons, NULL, consumer, NULL);
    
    pthread_join(prod, NULL);
    pthread_join(cons, NULL);
    
    sem_destroy(&empty);
    sem_destroy(&full);
    pthread_mutex_destroy(&mutex);
    
    return 0;
}
```

**Solution with Condition Variables**:

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

#define BUFFER_SIZE 5

int buffer[BUFFER_SIZE];
int count = 0;
int in = 0, out = 0;

pthread_mutex_t mutex;
pthread_cond_t not_full;
pthread_cond_t not_empty;

void* producer(void* arg) {
    for (int i = 0; i < 10; i++) {
        int item = rand() % 100;
        
        pthread_mutex_lock(&mutex);
        
        while (count == BUFFER_SIZE) {
            pthread_cond_wait(&not_full, &mutex);  // Wait if full
        }
        
        buffer[in] = item;
        printf("Produced: %d\n", item);
        in = (in + 1) % BUFFER_SIZE;
        count++;
        
        pthread_cond_signal(&not_empty);  // Signal consumers
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

void* consumer(void* arg) {
    for (int i = 0; i < 10; i++) {
        pthread_mutex_lock(&mutex);
        
        while (count == 0) {
            pthread_cond_wait(&not_empty, &mutex);  // Wait if empty
        }
        
        int item = buffer[out];
        printf("Consumed: %d\n", item);
        out = (out + 1) % BUFFER_SIZE;
        count--;
        
        pthread_cond_signal(&not_full);  // Signal producers
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}
```

---

### 2. Reader-Writer Problem

**Scenario**: Multiple readers can read simultaneously, but writers need exclusive access.

**Constraints**:
1. Multiple readers can read at same time
2. Writer has exclusive access (no readers or other writers)
3. Readers have priority (writers may starve) - First solution
4. Writers have priority - Second solution

**Solution 1: Readers Priority**

```c
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>

int read_count = 0;
sem_t mutex;       // Protects read_count
sem_t write_lock;  // Protects the data

void* reader(void* arg) {
    int id = *(int*)arg;
    
    while (1) {
        // Entry section
        sem_wait(&mutex);
        read_count++;
        if (read_count == 1) {
            sem_wait(&write_lock);  // First reader locks writers
        }
        sem_post(&mutex);
        
        // Critical section (reading)
        printf("Reader %d is reading\n", id);
        sleep(1);
        
        // Exit section
        sem_wait(&mutex);
        read_count--;
        if (read_count == 0) {
            sem_post(&write_lock);  // Last reader unlocks writers
        }
        sem_post(&mutex);
        
        sleep(1);  // Rest
    }
    return NULL;
}

void* writer(void* arg) {
    int id = *(int*)arg;
    
    while (1) {
        // Entry section
        sem_wait(&write_lock);
        
        // Critical section (writing)
        printf("Writer %d is writing\n", id);
        sleep(2);
        
        // Exit section
        sem_post(&write_lock);
        
        sleep(1);  // Rest
    }
    return NULL;
}

int main() {
    pthread_t readers[5], writers[2];
    int ids[7];
    
    sem_init(&mutex, 0, 1);
    sem_init(&write_lock, 0, 1);
    
    for (int i = 0; i < 5; i++) {
        ids[i] = i + 1;
        pthread_create(&readers[i], NULL, reader, &ids[i]);
    }
    
    for (int i = 0; i < 2; i++) {
        ids[i + 5] = i + 1;
        pthread_create(&writers[i], NULL, writer, &ids[i + 5]);
    }
    
    for (int i = 0; i < 5; i++)
        pthread_join(readers[i], NULL);
    for (int i = 0; i < 2; i++)
        pthread_join(writers[i], NULL);
    
    return 0;
}
```

**Solution 2: Writers Priority**

```c
int read_count = 0;
int write_count = 0;
sem_t read_mutex;   // Protects read_count
sem_t write_mutex;  // Protects write_count
sem_t read_try;     // Queues readers
sem_t resource;     // Protects resource

void* reader(void* arg) {
    while (1) {
        sem_wait(&read_try);        // Queue for reading
        sem_wait(&read_mutex);
        read_count++;
        if (read_count == 1)
            sem_wait(&resource);    // First reader locks resource
        sem_post(&read_mutex);
        sem_post(&read_try);
        
        // Reading
        printf("Reading\n");
        sleep(1);
        
        sem_wait(&read_mutex);
        read_count--;
        if (read_count == 0)
            sem_post(&resource);    // Last reader unlocks
        sem_post(&read_mutex);
        
        sleep(1);
    }
}

void* writer(void* arg) {
    while (1) {
        sem_wait(&write_mutex);
        write_count++;
        if (write_count == 1)
            sem_wait(&read_try);    // First writer blocks new readers
        sem_post(&write_mutex);
        
        sem_wait(&resource);
        
        // Writing
        printf("Writing\n");
        sleep(2);
        
        sem_post(&resource);
        
        sem_wait(&write_mutex);
        write_count--;
        if (write_count == 0)
            sem_post(&read_try);    // Last writer allows readers
        sem_post(&write_mutex);
        
        sleep(1);
    }
}
```

---

### 3. Dining Philosophers Problem

**Scenario**: 5 philosophers sit around table. Between each pair is a chopstick. Philosopher needs both adjacent chopsticks to eat.

**Problem**: Deadlock if all pick up left chopstick simultaneously.

```
        Chopstick
           |
      P0  | P1
         \|/
     C0 ----- C1
      |       |
    P4         P2
      |       |
     C4 ----- C2
         /|\
      P3  | 
          |
      Chopstick
```

**Solution 1: Limit Diners (Using Semaphore)**

Only allow 4 philosophers to attempt eating at once.

```c
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>

#define N 5

sem_t chopsticks[N];
sem_t room;  // Limits to 4 philosophers

void* philosopher(void* arg) {
    int id = *(int*)arg;
    int left = id;
    int right = (id + 1) % N;
    
    while (1) {
        // Thinking
        printf("Philosopher %d is thinking\n", id);
        sleep(1);
        
        // Enter room (max 4)
        sem_wait(&room);
        
        // Pick up chopsticks
        sem_wait(&chopsticks[left]);
        sem_wait(&chopsticks[right]);
        
        // Eating
        printf("Philosopher %d is eating\n", id);
        sleep(2);
        
        // Put down chopsticks
        sem_post(&chopsticks[left]);
        sem_post(&chopsticks[right]);
        
        // Leave room
        sem_post(&room);
    }
    return NULL;
}

int main() {
    pthread_t philosophers[N];
    int ids[N];
    
    sem_init(&room, 0, 4);  // Allow only 4
    for (int i = 0; i < N; i++)
        sem_init(&chopsticks[i], 0, 1);
    
    for (int i = 0; i < N; i++) {
        ids[i] = i;
        pthread_create(&philosophers[i], NULL, philosopher, &ids[i]);
    }
    
    for (int i = 0; i < N; i++)
        pthread_join(philosophers[i], NULL);
    
    return 0;
}
```

**Solution 2: Asymmetric (Ordering)**

Odd philosophers pick left first, even philosophers pick right first.

```c
void* philosopher(void* arg) {
    int id = *(int*)arg;
    int left = id;
    int right = (id + 1) % N;
    
    while (1) {
        printf("Philosopher %d thinking\n", id);
        sleep(1);
        
        if (id % 2 == 0) {
            // Even: pick left first
            sem_wait(&chopsticks[left]);
            sem_wait(&chopsticks[right]);
        } else {
            // Odd: pick right first
            sem_wait(&chopsticks[right]);
            sem_wait(&chopsticks[left]);
        }
        
        printf("Philosopher %d eating\n", id);
        sleep(2);
        
        sem_post(&chopsticks[left]);
        sem_post(&chopsticks[right]);
    }
}
```

**Solution 3: All or Nothing**

Pick up both chopsticks atomically or none.

```c
pthread_mutex_t lock;

void* philosopher(void* arg) {
    int id = *(int*)arg;
    int left = id;
    int right = (id + 1) % N;
    
    while (1) {
        printf("Philosopher %d thinking\n", id);
        sleep(1);
        
        pthread_mutex_lock(&lock);
        
        // Try to get both chopsticks
        if (sem_trywait(&chopsticks[left]) == 0) {
            if (sem_trywait(&chopsticks[right]) == 0) {
                pthread_mutex_unlock(&lock);
                
                // Eating
                printf("Philosopher %d eating\n", id);
                sleep(2);
                
                sem_post(&chopsticks[left]);
                sem_post(&chopsticks[right]);
            } else {
                // Couldn't get right, release left
                sem_post(&chopsticks[left]);
                pthread_mutex_unlock(&lock);
            }
        } else {
            pthread_mutex_unlock(&lock);
        }
    }
}
```

---

## LeetCode Concurrency Problems

### Problem 1: Print in Order (LeetCode 1114)

**Problem**: Three threads print "first", "second", "third" in order.

```c
typedef struct {
    pthread_mutex_t lock_second;
    pthread_mutex_t lock_third;
} Foo;

Foo* fooCreate() {
    Foo* obj = (Foo*)malloc(sizeof(Foo));
    pthread_mutex_init(&obj->lock_second, NULL);
    pthread_mutex_init(&obj->lock_third, NULL);
    pthread_mutex_lock(&obj->lock_second);  // Lock initially
    pthread_mutex_lock(&obj->lock_third);   // Lock initially
    return obj;
}

void first(Foo* obj) {
    printf("first");
    pthread_mutex_unlock(&obj->lock_second);  // Allow second
}

void second(Foo* obj) {
    pthread_mutex_lock(&obj->lock_second);   // Wait for first
    printf("second");
    pthread_mutex_unlock(&obj->lock_third);  // Allow third
}

void third(Foo* obj) {
    pthread_mutex_lock(&obj->lock_third);    // Wait for second
    printf("third");
}

void fooFree(Foo* obj) {
    pthread_mutex_destroy(&obj->lock_second);
    pthread_mutex_destroy(&obj->lock_third);
    free(obj);
}
```

### Problem 2: Print FooBar Alternately (LeetCode 1115)

**Problem**: Two threads print "foo" and "bar" alternately n times.

```c
typedef struct {
    int n;
    sem_t foo_sem;
    sem_t bar_sem;
} FooBar;

FooBar* fooBarCreate(int n) {
    FooBar* obj = malloc(sizeof(FooBar));
    obj->n = n;
    sem_init(&obj->foo_sem, 0, 1);  // foo can start
    sem_init(&obj->bar_sem, 0, 0);  // bar must wait
    return obj;
}

void foo(FooBar* obj) {
    for (int i = 0; i < obj->n; i++) {
        sem_wait(&obj->foo_sem);
        printf("foo");
        sem_post(&obj->bar_sem);
    }
}

void bar(FooBar* obj) {
    for (int i = 0; i < obj->n; i++) {
        sem_wait(&obj->bar_sem);
        printf("bar");
        sem_post(&obj->foo_sem);
    }
}
```

### Problem 3: Print Zero Even Odd (LeetCode 1116)

**Problem**: Three threads print sequence: 0, 1, 0, 2, 0, 3, ...

```c
typedef struct {
    int n;
    sem_t zero_sem;
    sem_t even_sem;
    sem_t odd_sem;
} ZeroEvenOdd;

ZeroEvenOdd* zeroEvenOddCreate(int n) {
    ZeroEvenOdd* obj = malloc(sizeof(ZeroEvenOdd));
    obj->n = n;
    sem_init(&obj->zero_sem, 0, 1);  // Zero starts
    sem_init(&obj->even_sem, 0, 0);  // Even waits
    sem_init(&obj->odd_sem, 0, 0);   // Odd waits
    return obj;
}

void zero(ZeroEvenOdd* obj) {
    for (int i = 1; i <= obj->n; i++) {
        sem_wait(&obj->zero_sem);
        printf("0");
        if (i % 2 == 1)
            sem_post(&obj->odd_sem);   // Next is odd
        else
            sem_post(&obj->even_sem);  // Next is even
    }
}

void even(ZeroEvenOdd* obj) {
    for (int i = 2; i <= obj->n; i += 2) {
        sem_wait(&obj->even_sem);
        printf("%d", i);
        sem_post(&obj->zero_sem);
    }
}

void odd(ZeroEvenOdd* obj) {
    for (int i = 1; i <= obj->n; i += 2) {
        sem_wait(&obj->odd_sem);
        printf("%d", i);
        sem_post(&obj->zero_sem);
    }
}
```

---

## Interview Questions

### Basic Level:

1. **What is concurrency? How is it different from parallelism?**
   - Answer: Concurrency = multiple tasks making progress in overlapping time periods (may share single core via time-slicing). Parallelism = multiple tasks executing simultaneously (requires multiple cores). Concurrency is about structure, parallelism is about execution.

2. **What is a race condition? Give example.**
   - Answer: Race condition occurs when multiple threads access shared data simultaneously and at least one modifies it, leading to unpredictable results. Example: Two threads incrementing counter++ simultaneously. counter++ involves read-modify-write, not atomic. Both may read same value, increment, and write back, losing one update.

3. **What are the three requirements for critical section solution?**
   - Answer: (1) Mutual Exclusion: Only one process in critical section at a time. (2) Progress: If no one in critical section, selection of next process cannot be postponed indefinitely. (3) Bounded Waiting: Limit on how many times others can enter before a waiting process gets in.

4. **What is the difference between mutex and semaphore?**
   - Answer: Mutex is binary lock (0 or 1), used for mutual exclusion, can only be unlocked by thread that locked it. Semaphore can be counting (0 to N), used for signaling and resource counting, can be signaled by any thread. Mutex = ownership, Semaphore = signaling.

5. **Explain the Producer-Consumer problem.**
   - Answer: Producers create items, put in bounded buffer. Consumers take items from buffer. Producer waits if buffer full, consumer waits if empty. Need synchronization to prevent race conditions on buffer access and handle full/empty conditions. Solved using semaphores (empty, full) and mutex.

### Intermediate Level:

6. **Explain Peterson's Solution for critical section problem.**
   - Answer: Two-process solution using two flags (interested) and one turn variable. Process sets its flag true (interested), sets turn to other process (gives priority), waits while other is interested AND it's other's turn. Satisfies all three requirements: mutual exclusion (turn can't be both values), progress (if other not interested, proceeds), bounded waiting (turn ensures alternation).

7. **What is the difference between spinlock and blocking lock?**
   - Answer: Spinlock: Thread continuously checks (busy-waits) until lock available, wastes CPU but low latency. Blocking lock: Thread sleeps until lock available, saves CPU but higher latency due to context switch. Spinlock better for short waits (<context switch time), blocking better for long waits.

8. **Why use `while` instead of `if` when checking condition variable?**
   - Answer: Spurious wakeups can occur - thread wakes without explicit signal (OS implementation, signals). Also, condition may change between signal and actual wakeup (another thread consumed resource). `while` rechecks condition after wakeup, ensuring condition still holds. `if` would proceed incorrectly.

9. **Explain the Reader-Writer problem and its two variants.**
   - Answer: Multiple readers can read simultaneously, writers need exclusive access. 
   Variant 1 (Readers-priority): New readers can enter while reading, writers may starve. Use read_count + mutex + write_lock. First reader locks writers, last unlocks.
   Variant 2 (Writers-priority): Writer blocks new readers, prevents writer starvation. Uses additional write_count + read_try semaphore.

10. **How does the Dining Philosophers problem demonstrate deadlock?**
    - Answer: 5 philosophers, 5 chopsticks. Each needs 2 adjacent chopsticks. If all pick up left chopstick simultaneously, all wait for right chopstick forever = deadlock. Solutions: (1) Limit to 4 diners, (2) Odd pick left-right, even pick right-left (breaks circular wait), (3) Pick both atomically or none.

### Advanced Level:

11. **Compare mutex, semaphore, and monitor. When to use each?**
    - Answer:
      - Mutex: Binary lock, ownership, mutual exclusion. Use: Protecting critical section, short operations.
      - Semaphore: Counter, signaling, resource management. Use: Producer-consumer, resource pools, ordering.
      - Monitor: High-level, implicit locking, condition variables. Use: Complex synchronization, OOP languages.
      Example: Bank account (mutex for balance), Print queue (semaphore for printers), Bounded buffer (monitor for all operations).

12. **Implement a thread-safe singleton in C using double-checked locking.**
    - Answer:
      ```c
      static MyClass *instance = NULL;
      static pthread_once_t once = PTHREAD_ONCE_INIT;
      
      void create_instance() {
          instance = malloc(sizeof(MyClass));
          // Initialize
      }
      
      MyClass* get_instance() {
          pthread_once(&once, create_instance);
          return instance;
      }
      
      // Or with double-checked locking:
      MyClass* get_instance_DCL() {
          if (instance == NULL) {  // First check (no lock)
              pthread_mutex_lock(&lock);
              if (instance == NULL) {  // Second check (with lock)
                  instance = malloc(sizeof(MyClass));
                  // Initialize
              }
              pthread_mutex_unlock(&lock);
          }
          return instance;
      }
      ```

13. **What are memory barriers? Why are they needed in concurrent programming?**
    - Answer: Memory barriers (fences) prevent compiler/CPU from reordering memory operations. CPUs reorder instructions for performance but breaks assumptions in concurrent code.
      Example without barrier:
      ```c
      data = 42;
      flag = true;  // Signal data ready
      ```
      CPU may execute flag=true before data=42! Reader sees flag=true but data still 0.
      
      Solution:
      ```c
      data = 42;
      __sync_synchronize();  // Memory barrier
      flag = true;
      ```
      Barriers ensure: (1) Acquire: loads after barrier not moved before, (2) Release: stores before barrier not moved after, (3) Full: both directions.

14. **Explain the ABA problem and its solution.**
    - Answer: In lock-free algorithms using CAS (Compare-And-Swap):
      Thread 1: Reads A
      Thread 2: Changes A→B→A
      Thread 1: CAS succeeds (sees A) but state changed!
      
      Example (stack pop):
      ```
      Thread 1: top = A → Read A.next (B)
      Thread 2: Pop A, Pop B, Push A (reuses memory)
      Thread 1: CAS(top, A, B) succeeds but A is recycled!
      ```
      
      Solutions:
      1. Tagged pointers (version counter): Store {ptr, version}
      2. Hazard pointers: Mark pointers as in-use
      3. Garbage collection: Don't reuse memory immediately

15. **Design a lock-free queue using atomic operations.**
    - Answer:
      ```c
      typedef struct Node {
          int value;
          struct Node *next;
      } Node;
      
      typedef struct {
          Node *head;
          Node *tail;
      } Queue;
      
      void enqueue(Queue *q, int value) {
          Node *node = malloc(sizeof(Node));
          node->value = value;
          node->next = NULL;
          
          while (1) {
              Node *tail = q->tail;
              Node *next = tail->next;
              
              if (tail == q->tail) {  // Check consistency
                  if (next == NULL) {
                      // Tail still at end, try to link
                      if (__sync_bool_compare_and_swap(&tail->next, NULL, node)) {
                          // Success, move tail
                          __sync_bool_compare_and_swap(&q->tail, tail, node);
                          return;
                      }
                  } else {
                      // Tail behind, help move it
                      __sync_bool_compare_and_swap(&q->tail, tail, next);
                  }
              }
          }
      }
      ```

### Scenario-Based Questions:

16. **Database connection pool: max 10 connections. How to implement thread-safe pool?**
    - Answer:
      ```c
      #define MAX_CONNECTIONS 10
      
      Connection *pool[MAX_CONNECTIONS];
      sem_t available;  // Count available connections
      pthread_mutex_t mutex;
      
      void init_pool() {
          sem_init(&available, 0, MAX_CONNECTIONS);
          for (int i = 0; i < MAX_CONNECTIONS; i++) {
              pool[i] = create_connection();
          }
      }
      
      Connection* acquire() {
          sem_wait(&available);  // Wait for available connection
          
          pthread_mutex_lock(&mutex);
          for (int i = 0; i < MAX_CONNECTIONS; i++) {
              if (pool[i] != NULL) {
                  Connection *conn = pool[i];
                  pool[i] = NULL;  // Mark as in use
                  pthread_mutex_unlock(&mutex);
                  return conn;
              }
          }
          pthread_mutex_unlock(&mutex);
          return NULL;  // Should never reach
      }
      
      void release(Connection *conn) {
          pthread_mutex_lock(&mutex);
          for (int i = 0; i < MAX_CONNECTIONS; i++) {
              if (pool[i] == NULL) {
                  pool[i] = conn;
                  break;
              }
          }
          pthread_mutex_unlock(&mutex);
          sem_post(&available);  // Increment available
      }
      ```

17. **Design a barrier for N threads (all must reach barrier before any proceed).**
    - Answer:
      ```c
      typedef struct {
          int count;
          int n;
          pthread_mutex_t mutex;
          pthread_cond_t cond;
      } Barrier;
      
      void barrier_init(Barrier *b, int n) {
          b->count = 0;
          b->n = n;
          pthread_mutex_init(&b->mutex, NULL);
          pthread_cond_init(&b->cond, NULL);
      }
      
      void barrier_wait(Barrier *b) {
          pthread_mutex_lock(&b->mutex);
          b->count++;
          
          if (b->count == b->n) {
              // Last thread, wake all
              b->count = 0;  // Reset for reuse
              pthread_cond_broadcast(&b->cond);
          } else {
              // Wait for all
              while (b->count < b->n) {
                  pthread_cond_wait(&b->cond, &b->mutex);
              }
          }
          
          pthread_mutex_unlock(&b->mutex);
      }
      ```

18. **Implement reader-writer lock that prevents writer starvation.**
    - Answer:
      ```c
      typedef struct {
          int readers;
          int writers_waiting;
          bool writer_active;
          pthread_mutex_t mutex;
          pthread_cond_t readers_ok;
          pthread_cond_t writers_ok;
      } RWLock;
      
      void read_lock(RWLock *rw) {
          pthread_mutex_lock(&rw->mutex);
          // Wait if writer active or writers waiting (priority)
          while (rw->writer_active || rw->writers_waiting > 0) {
              pthread_cond_wait(&rw->readers_ok, &rw->mutex);
          }
          rw->readers++;
          pthread_mutex_unlock(&rw->mutex);
      }
      
      void read_unlock(RWLock *rw) {
          pthread_mutex_lock(&rw->mutex);
          rw->readers--;
          if (rw->readers == 0) {
              pthread_cond_signal(&rw->writers_ok);  // Wake writer
          }
          pthread_mutex_unlock(&rw->mutex);
      }
      
      void write_lock(RWLock *rw) {
          pthread_mutex_lock(&rw->mutex);
          rw->writers_waiting++;
          while (rw->readers > 0 || rw->writer_active) {
              pthread_cond_wait(&rw->writers_ok, &rw->mutex);
          }
          rw->writers_waiting--;
          rw->writer_active = true;
          pthread_mutex_unlock(&rw->mutex);
      }
      
      void write_unlock(RWLock *rw) {
          pthread_mutex_lock(&rw->mutex);
          rw->writer_active = false;
          if (rw->writers_waiting > 0) {
              pthread_cond_signal(&rw->writers_ok);  // Wake next writer
          } else {
              pthread_cond_broadcast(&rw->readers_ok);  // Wake all readers
          }
          pthread_mutex_unlock(&rw->mutex);
      }
      ```

19. **Bank transfer between accounts: transfer(from, to, amount). Make it thread-safe without deadlock.**
    - Answer:
      ```c
      typedef struct {
          int id;
          int balance;
          pthread_mutex_t lock;
      } Account;
      
      // Acquire locks in consistent order (by ID) to prevent deadlock
      void transfer(Account *from, Account *to, int amount) {
          Account *first = (from->id < to->id) ? from : to;
          Account *second = (from->id < to->id) ? to : from;
          
          pthread_mutex_lock(&first->lock);
          pthread_mutex_lock(&second->lock);
          
          // Critical section
          if (from->balance >= amount) {
              from->balance -= amount;
              to->balance += amount;
              printf("Transferred %d from %d to %d\n", 
                     amount, from->id, to->id);
          } else {
              printf("Insufficient funds\n");
          }
          
          pthread_mutex_unlock(&second->lock);
          pthread_mutex_unlock(&first->lock);
      }
      
      // Key: Always acquire locks in same order (by account ID)
      // Prevents circular wait condition
      ```

20. **Implement a thread-safe LRU cache with get() and put() operations.**
    - Answer:
      ```c
      typedef struct Node {
          int key;
          int value;
          struct Node *prev;
          struct Node *next;
      } Node;
      
      typedef struct {
          int capacity;
          int size;
          Node *head;  // MRU
          Node *tail;  // LRU
          Node **hash;  // Hash table
          pthread_mutex_t lock;
      } LRUCache;
      
      int get(LRUCache *cache, int key) {
          pthread_mutex_lock(&cache->lock);
          
          Node *node = cache->hash[key % HASH_SIZE];
          // Find node in hash table
          
          if (node) {
              // Move to front (MRU)
              remove_from_list(node);
              add_to_front(cache, node);
              
              int value = node->value;
              pthread_mutex_unlock(&cache->lock);
              return value;
          }
          
          pthread_mutex_unlock(&cache->lock);
          return -1;  // Not found
      }
      
      void put(LRUCache *cache, int key, int value) {
          pthread_mutex_lock(&cache->lock);
          
          Node *node = cache->hash[key % HASH_SIZE];
          
          if (node) {
              // Update existing
              node->value = value;
              remove_from_list(node);
              add_to_front(cache, node);
          } else {
              // Add new
              Node *new_node = create_node(key, value);
              
              if (cache->size >= cache->capacity) {
                  // Evict LRU
                  Node *lru = cache->tail;
                  remove_from_list(lru);
                  remove_from_hash(cache, lru);
                  free(lru);
                  cache->size--;
              }
              
              add_to_front(cache, new_node);
              add_to_hash(cache, new_node);
              cache->size++;
          }
          
          pthread_mutex_unlock(&cache->lock);
      }
      ```

---

**End of Concurrency and Synchronization Notes**
