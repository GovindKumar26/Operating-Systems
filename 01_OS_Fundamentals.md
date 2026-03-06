# Operating System Fundamentals

## Table of Contents
1. [What is an Operating System?](#what-is-an-operating-system)
2. [Types of Operating Systems](#types-of-operating-systems)
3. [Components of Operating System](#components-of-operating-system)
4. [I/O Optimization Techniques](#io-optimization-techniques)
5. [System Calls in Operating System](#system-calls-in-operating-system)
6. [System Interrupts](#system-interrupts)
7. [How Operating System Boots Up](#how-operating-system-boots-up)
8. [Difference between 32-bit & 64-bit Operating System](#difference-between-32-bit--64-bit-operating-system)
9. [Interview Questions](#interview-questions)

---

## What is an Operating System?

An **Operating System (OS)** is system software that acts as an intermediary between computer hardware and the user. It manages hardware resources and provides services for application programs.

### Key Functions:
1. **Resource Management**: CPU, Memory, Storage, I/O devices
2. **Process Management**: Creating, scheduling, and terminating processes
3. **Memory Management**: Allocating and deallocating memory
4. **File System Management**: Organizing and storing data
5. **Security and Access Control**: Protecting system resources
6. **User Interface**: Providing CLI or GUI for user interaction

### Example:
When you open a web browser:
- OS allocates memory to the browser process
- Schedules CPU time for the browser
- Manages network I/O for internet connections
- Handles file operations when downloading files
- Provides window management (GUI)

### Goals of an OS:
- **Convenience**: Make the computer easier to use
- **Efficiency**: Optimize resource utilization
- **Ability to Evolve**: Allow updates without disrupting services

---

## Types of Operating Systems

### 1. Batch Operating System
- **Description**: Groups similar jobs together and executes them without user interaction
- **Characteristics**: 
  - No direct interaction with computer
  - Jobs are submitted in batches
  - One job at a time
- **Example**: Early IBM mainframe systems, Payroll processing systems

**Advantages**:
- Reduced idle time
- Easy to manage large repetitive work

**Disadvantages**:
- Lack of interaction
- Debugging is difficult
- A job failure affects entire batch

### 2. Time-Sharing Operating System
- **Description**: Multiple users share computer resources simultaneously
- **Characteristics**:
  - CPU time divided among multiple users
  - Quick response time
  - Context switching
- **Example**: Multics, UNIX, Linux

**Advantages**:
- Better resource utilization
- Reduced idle time
- Multiple users can work simultaneously

**Disadvantages**:
- Security concerns
- Data communication overhead
- Reliability issues

### 3. Distributed Operating System
- **Description**: Multiple independent computers communicate and appear as a single system
- **Characteristics**:
  - Resource sharing across network
  - Improved computation speed
  - Fault tolerance
- **Example**: Google's internal infrastructure, Apache Hadoop, Kubernetes

**Advantages**:
- High scalability
- Resource sharing
- Better reliability (no single point of failure)

**Disadvantages**:
- Complex implementation
- Network dependency
- Security challenges

### 4. Real-Time Operating System (RTOS)
- **Description**: Processes data as it comes in, typically without buffer delays
- **Types**:
  - **Hard RTOS**: Strict time constraints (Air traffic control, Medical systems)
  - **Soft RTOS**: Flexible time constraints (Video streaming, Online gaming)

**Example**: VxWorks (Mars Rover), FreeRTOS, QNX (automotive systems)

**Advantages**:
- Maximum utilization
- Predictable behavior
- Error-free operation

**Disadvantages**:
- Limited tasks can run
- Complex algorithms
- Expensive

### 5. Network Operating System
- **Description**: Provides services to computers connected on a network
- **Characteristics**:
  - File sharing
  - Printer access
  - User management
- **Example**: Windows Server, Linux Server, Novell NetWare

**Advantages**:
- Centralized management
- Security features
- Easy to add new clients

**Disadvantages**:
- Server dependency
- Costly infrastructure
- Regular maintenance required

### 6. Mobile Operating System
- **Description**: Designed specifically for mobile devices
- **Characteristics**:
  - Touch interface
  - Battery optimization
  - Wireless connectivity
- **Example**: Android, iOS, HarmonyOS

---

## Multitasking vs Multithreading

### Multitasking
**Definition**: The ability of an OS to execute multiple processes concurrently by rapidly switching between them.

**Types**:
1. **Preemptive Multitasking**: OS decides when to switch (Windows, Linux)
2. **Cooperative Multitasking**: Process decides when to yield control (Old Mac OS)

**Example**:
```
Process 1: Web Browser
Process 2: Music Player
Process 3: Text Editor

OS switches between these processes so quickly that they appear to run simultaneously
```

**Characteristics**:
- Each process has its own memory space
- More overhead for context switching
- Better isolation (one process crash doesn't affect others)
- Heavyweight

### Multithreading
**Definition**: The ability to execute multiple threads within a single process concurrently.

**Example**:
```
Web Browser Process:
├── Thread 1: Rendering UI
├── Thread 2: Downloading images
├── Thread 3: Executing JavaScript
└── Thread 4: Handling user input
```

**Characteristics**:
- Threads share the same memory space
- Less overhead for switching
- One thread crash can affect entire process
- Lightweight

### Comparison Table:

| Feature | Multitasking | Multithreading |
|---------|--------------|----------------|
| **Definition** | Multiple processes | Multiple threads in one process |
| **Memory** | Separate memory space | Shared memory space |
| **Overhead** | High | Low |
| **Communication** | IPC (complex) | Direct (simple) |
| **Isolation** | High isolation | Low isolation |
| **Creation Time** | Longer | Shorter |
| **Example** | Running Chrome + VS Code | Multiple tabs in a browser |

---

## Components of Operating System

### 1. Kernel
**Definition**: The core component that manages system resources and communication between hardware and software.

**Types**:
- **Monolithic Kernel**: All OS services run in kernel space (Linux, Unix)
  - Advantages: Fast, direct access
  - Disadvantages: Large size, less modular
  
- **Microkernel**: Minimal services in kernel, rest in user space (Minix, QNX)
  - Advantages: Modular, stable
  - Disadvantages: Slower (more context switches)
  
- **Hybrid Kernel**: Combines both approaches (Windows NT, macOS)
  - Advantages: Balance of speed and modularity

**Responsibilities**:
- Process management
- Memory management
- Device drivers
- System calls

### 2. Process Management
- **Process Creation & Termination**
- **Process Scheduling**
- **Process Synchronization**
- **Inter-Process Communication (IPC)**

**Example**:
```c
// Creating a process in Unix/Linux
pid_t pid = fork();
if (pid == 0) {
    // Child process
    execl("/bin/ls", "ls", NULL);
} else {
    // Parent process
    wait(NULL);
}
```

### 3. Memory Management
- **Memory Allocation**: Allocating memory to processes
- **Memory Deallocation**: Freeing memory
- **Virtual Memory**: Using disk as extended RAM
- **Memory Protection**: Preventing unauthorized access

**Techniques**:
- Paging
- Segmentation
- Swapping

### 4. File System Management
- **File Creation, Deletion, Reading, Writing**
- **Directory Management**
- **File Permissions**
- **File Organization** (FAT32, NTFS, ext4, APFS)

**Example**:
```
/home/user/
├── documents/
│   ├── report.pdf
│   └── notes.txt
├── downloads/
└── pictures/
```

### 5. I/O System Management
- **Device Drivers**: Software that controls hardware devices
- **I/O Scheduling**: Deciding order of I/O operations
- **Buffering**: Temporary storage for I/O data
- **Spooling**: Simultaneous Peripheral Operations OnLine (printing)

### 6. Secondary Storage Management
- **Disk Scheduling**: Optimizing disk access (FCFS, SSTF, SCAN)
- **Disk Formatting**
- **Boot Block Management**
- **Free Space Management**

### 7. Command Interpreter (Shell)
- **Definition**: Interface between user and OS
- **Types**: 
  - CLI: bash, zsh, PowerShell
  - GUI: Windows Explorer, GNOME, KDE

**Example**:
```bash
# CLI commands
ls -la              # List files
cd /home/user       # Change directory
ps aux              # List processes
kill -9 1234        # Kill process
```

### 8. Security & Protection
- **Authentication**: User login (passwords, biometrics)
- **Authorization**: Access control (file permissions)
- **Encryption**: Data protection
- **Firewall**: Network protection

---

## I/O Optimization Techniques

These are fundamental techniques used by operating systems to optimize I/O operations, improve performance, and manage the speed mismatch between fast CPU and slow I/O devices.

---

### Buffering

**Definition**: Buffering is the technique of storing data temporarily in a buffer (memory area) while it's being transferred between two devices or between a device and an application.

#### Purpose:
1. **Speed Mismatch**: Bridge gap between fast producer and slow consumer
2. **Reduce Context Switches**: Accumulate data before processing
3. **Improve Throughput**: Optimize I/O operations
4. **Data Integrity**: Ensure complete data transfers

#### Types of Buffering:

##### 1. Single Buffering

**Concept**: One buffer between producer and consumer.

```
Disk → [Buffer] → CPU

Time to fill buffer: T_fill
Time to process: T_process
Time to empty: T_empty

Total time per block = T_fill + max(T_process, T_empty)
```

**Example**:
```c
// Single buffer for reading file
#define BUFFER_SIZE 4096
char buffer[BUFFER_SIZE];

int fd = open("data.txt", O_RDONLY);
while (1) {
    // Fill buffer from disk
    ssize_t bytes_read = read(fd, buffer, BUFFER_SIZE);
    if (bytes_read <= 0) break;
    
    // Process buffer
    process_data(buffer, bytes_read);
    // CPU waits while disk reads next block
}
close(fd);
```

**Timeline**:
```
Disk:  [Read 1] _____ [Read 2] _____ [Read 3]
CPU:   _____ [Process 1] _____ [Process 2] _____ [Process 3]
       ↑ idle        ↑ idle
```

##### 2. Double Buffering (Buffer Swapping)

**Concept**: Two buffers - while one is being filled, the other is being processed.

```
Disk → [Buffer A] ⟷ CPU
       [Buffer B] ⟷

Switch buffers to overlap I/O and processing
```

**Example**:
```c
#define BUFFER_SIZE 4096
char buffer1[BUFFER_SIZE];
char buffer2[BUFFER_SIZE];

int fd = open("data.txt", O_RDONLY);

// Fill first buffer
ssize_t bytes_read1 = read(fd, buffer1, BUFFER_SIZE);

while (bytes_read1 > 0) {
    // Start reading into buffer2 while processing buffer1
    ssize_t bytes_read2 = read(fd, buffer2, BUFFER_SIZE);
    
    // Process buffer1 (parallel with reading buffer2)
    process_data(buffer1, bytes_read1);
    
    if (bytes_read2 <= 0) break;
    
    // Swap: read into buffer1 while processing buffer2
    bytes_read1 = read(fd, buffer1, BUFFER_SIZE);
    process_data(buffer2, bytes_read2);
}
close(fd);
```

**Timeline** (Overlapped I/O):
```
Disk:  [Read 1] [Read 2] [Read 3] [Read 4]
CPU:   _____ [Process 1] [Process 2] [Process 3]
              ↑ overlapped!
```

**Performance Comparison**:
```
Assume:
- Read time: 10 ms
- Process time: 8 ms

Single Buffer:
  Block 1: 10 ms (read) + 8 ms (process) = 18 ms
  Block 2: 10 ms + 8 ms = 18 ms
  Total for 2 blocks: 36 ms

Double Buffer:
  Block 1: 10 ms (read) + 8 ms (process) = 18 ms
  Block 2: max(10 ms, 8 ms) = 10 ms (overlapped!)
  Total for 2 blocks: 28 ms
  
Speedup: 36/28 = 1.29x (29% faster)
```

##### 3. Circular Buffering (Ring Buffer)

**Concept**: Multiple buffers arranged in a circular fashion.

```
    [Buffer 3]
   ↗          ↖
[Buffer 2]  [Buffer 4]
   ↖          ↗
    [Buffer 1]

Producer writes → Consumer reads
```

**Implementation**:
```c
#define BUFFER_COUNT 4
#define BUFFER_SIZE 4096

typedef struct {
    char data[BUFFER_SIZE];
    size_t size;
    bool full;
} Buffer;

typedef struct {
    Buffer buffers[BUFFER_COUNT];
    int write_index;  // Producer index
    int read_index;   // Consumer index
    pthread_mutex_t mutex;
    pthread_cond_t not_empty;
    pthread_cond_t not_full;
} CircularBuffer;

// Producer thread
void* producer(void* arg) {
    CircularBuffer* cb = (CircularBuffer*)arg;
    int fd = open("input.dat", O_RDONLY);
    
    while (1) {
        pthread_mutex_lock(&cb->mutex);
        
        // Wait if buffer is full
        while (cb->buffers[cb->write_index].full) {
            pthread_cond_wait(&cb->not_full, &cb->mutex);
        }
        
        // Fill buffer
        ssize_t bytes = read(fd, 
                            cb->buffers[cb->write_index].data, 
                            BUFFER_SIZE);
        if (bytes <= 0) {
            pthread_mutex_unlock(&cb->mutex);
            break;
        }
        
        cb->buffers[cb->write_index].size = bytes;
        cb->buffers[cb->write_index].full = true;
        cb->write_index = (cb->write_index + 1) % BUFFER_COUNT;
        
        pthread_cond_signal(&cb->not_empty);
        pthread_mutex_unlock(&cb->mutex);
    }
    close(fd);
    return NULL;
}

// Consumer thread
void* consumer(void* arg) {
    CircularBuffer* cb = (CircularBuffer*)arg;
    
    while (1) {
        pthread_mutex_lock(&cb->mutex);
        
        // Wait if buffer is empty
        while (!cb->buffers[cb->read_index].full) {
            pthread_cond_wait(&cb->not_empty, &cb->mutex);
        }
        
        // Process buffer
        Buffer* buf = &cb->buffers[cb->read_index];
        process_data(buf->data, buf->size);
        
        buf->full = false;
        cb->read_index = (cb->read_index + 1) % BUFFER_COUNT;
        
        pthread_cond_signal(&cb->not_full);
        pthread_mutex_unlock(&cb->mutex);
    }
    return NULL;
}
```

**Advantages**:
- **Smooth flow**: Producer and consumer work independently
- **Efficient memory**: Fixed memory allocation
- **No copying**: Data stays in place

#### Real-World Buffering Examples:

**1. Video Streaming**:
```
Network → [Buffer: 10 seconds of video] → Video Player

If network slows down temporarily, playback continues from buffer
```

**2. Keyboard Input**:
```
Keyboard → [Keyboard Buffer: 16 keys] → Application

Type fast: keys stored in buffer, processed when app ready
```

**3. Disk I/O (Page Cache)**:
```c
// Linux page cache buffers disk I/O
write(fd, data, size);  // Writes to buffer
fsync(fd);              // Forces flush to disk
```

---

### Caching

**Definition**: Caching stores frequently accessed data in fast memory (cache) to reduce access time to slower storage.

**Difference from Buffering**:
- **Buffering**: Temporary storage during transfer (data passes through once)
- **Caching**: Stores copy for repeated access (data reused multiple times)

```
Buffering: Write-through pipeline
  Data: A → [Buffer] → B  (one-way flow)

Caching: Reusable storage
  Data: A ← [Cache] → B  (bidirectional, repeated access)
```

#### Cache Hierarchy:

```
CPU
 ↓
L1 Cache (32-64 KB, 1-2 cycles, per core)
 ↓
L2 Cache (256-512 KB, 3-10 cycles, per core)
 ↓
L3 Cache (8-32 MB, 20-40 cycles, shared)
 ↓
RAM (8-64 GB, 100-200 cycles)
 ↓
SSD (256 GB-2 TB, 10,000-50,000 cycles)
 ↓
HDD (1-10 TB, 10,000,000 cycles)
```

#### Cache Operations:

##### 1. Cache Hit
**Data found in cache** → Fast access

```
CPU requests address 0x1000
  ↓
Check cache: FOUND!
  ↓
Return data (1-10 cycles)
```

##### 2. Cache Miss
**Data not in cache** → Fetch from slower memory

```
CPU requests address 0x2000
  ↓
Check cache: NOT FOUND
  ↓
Fetch from RAM (100 cycles)
  ↓
Store in cache (for future access)
  ↓
Return data
```

#### Cache Performance Metrics:

```
Hit Ratio = Cache Hits / Total Accesses
Miss Ratio = 1 - Hit Ratio

Effective Access Time = Hit_Ratio × Cache_Time + Miss_Ratio × (Cache_Time + Memory_Time)

Example:
  Cache time: 1 ns
  Memory time: 100 ns
  Hit ratio: 95%
  
  EAT = 0.95 × 1 + 0.05 × (1 + 100)
      = 0.95 + 5.05
      = 6 ns
  
  Without cache: 100 ns
  Speedup: 100/6 = 16.7x
```

#### Cache Replacement Policies:

When cache is full, which entry to evict?

**1. LRU (Least Recently Used)**
```c
typedef struct CacheEntry {
    void* key;
    void* value;
    time_t last_access;
    struct CacheEntry* next;
} CacheEntry;

void* cache_get(Cache* cache, void* key) {
    CacheEntry* entry = find_entry(cache, key);
    if (entry) {
        entry->last_access = time(NULL);  // Update access time
        return entry->value;  // Cache hit
    }
    
    // Cache miss: fetch from storage
    void* value = fetch_from_storage(key);
    
    // If cache full, evict LRU
    if (cache->size >= cache->capacity) {
        CacheEntry* lru = find_least_recently_used(cache);
        remove_entry(cache, lru);
    }
    
    // Insert new entry
    insert_entry(cache, key, value, time(NULL));
    return value;
}
```

**2. LFU (Least Frequently Used)**
```c
typedef struct CacheEntry {
    void* key;
    void* value;
    int access_count;  // Frequency counter
} CacheEntry;

// Evict entry with lowest access_count
```

**3. FIFO (First In First Out)**
```c
// Evict oldest entry (simple queue)
```

#### Types of Caches in OS:

##### 1. CPU Cache (Hardware)
```
L1 Cache: Instruction cache + Data cache
L2 Cache: Unified cache
L3 Cache: Shared among cores
```

##### 2. Disk Cache (OS Page Cache)
```c
// Linux page cache
int fd = open("data.txt", O_RDONLY);

// First read: disk → cache → app (slow)
read(fd, buf1, 1024);  // 10 ms

// Second read: cache → app (fast)
lseek(fd, 0, SEEK_SET);
read(fd, buf2, 1024);  // 0.01 ms (from cache!)
```

**Linux Page Cache Operations**:
```bash
# View cache statistics
free -h
              total        used        free      shared  buff/cache
Mem:           15Gi       2.3Gi       8.1Gi       234Mi       5.2Gi
                                                           ↑ page cache

# Clear page cache (requires root)
sync; echo 3 > /proc/sys/vm/drop_caches
```

##### 3. Web Cache (Browser)
```
Browser requests: http://example.com/logo.png
  ↓
Check browser cache: FOUND (cached yesterday)
  ↓
Display from cache (no network request)
```

##### 4. DNS Cache
```
Resolve: www.google.com → IP address
  ↓
Check DNS cache: FOUND
  ↓
Return: 142.250.80.46 (instant)

Without cache: Query DNS server (50-100 ms)
```

##### 5. Translation Lookaside Buffer (TLB)
```
Virtual Address → TLB (cache of page table) → Physical Address

TLB Hit: 1 ns
TLB Miss: 100 ns (access page table in memory)
```

#### Write Policies:

**1. Write-Through Cache**
```
Write to cache AND memory simultaneously

Advantages: Data consistency (cache = memory)
Disadvantages: Slow writes (wait for memory)

Example:
write(addr, value)
  ↓
Cache[addr] = value
  AND
Memory[addr] = value  ← both updated
```

**2. Write-Back Cache** (Write-Behind)
```
Write to cache only, update memory later

Advantages: Fast writes
Disadvantages: Complexity, data loss risk

Example:
write(addr, value)
  ↓
Cache[addr] = value
mark_dirty(addr)  ← remember to write back
  ↓
[Later, when evicted]
if (dirty) Memory[addr] = Cache[addr]
```

**3. Write-Around Cache**
```
Write directly to memory, bypass cache

Use case: Large sequential writes (won't be reused soon)
```

#### Cache Coherence (Multiprocessor):

**Problem**: Multiple CPUs with separate caches

```
CPU 0 Cache: [X = 10]
CPU 1 Cache: [X = 10]
Memory: [X = 10]

CPU 0 writes X = 20:
CPU 0 Cache: [X = 20]  ← updated
CPU 1 Cache: [X = 10]  ← stale!
Memory: [X = ?]
```

**Solution**: Cache coherence protocols (MESI, MOESI)

```
MESI States:
M = Modified (dirty, exclusive)
E = Exclusive (clean, only copy)
S = Shared (clean, multiple copies)
I = Invalid

CPU 0 writes X:
  CPU 0: X = M (modified)
  CPU 1: X = I (invalidated)
  CPU 1 must re-fetch X
```

---

### Spooling

**SPOOL**: **S**imultaneous **P**eripheral **O**perations **O**n-**L**ine

**Definition**: Spooling is a technique where data is temporarily stored in a queue (usually on disk) for a device that cannot accept multiple requests simultaneously.

**Purpose**:
1. **Handle slow devices** (printers, batch processors)
2. **Allow multiple requests** to queue
3. **Decouple processes** from slow I/O devices
4. **Improve CPU utilization** (don't wait for device)

#### Spooling vs Buffering:

| Feature | Buffering | Spooling |
|---------|-----------|----------|
| **Storage** | RAM (volatile) | Disk (persistent) |
| **Size** | Small (KB-MB) | Large (MB-GB) |
| **Purpose** | Speed mismatch | Queue multiple jobs |
| **Overlap** | I/O with processing | Multiple users' jobs |
| **Example** | Keyboard input | Print queue |
| **Access** | Direct (producer-consumer) | Indirect (via spooler process) |

#### How Spooling Works:

```
         Application 1 ──┐
         Application 2 ──┼──→ [Spool Directory] ──→ Spooler Process ──→ Device
         Application 3 ──┘     (Disk storage)        (Daemon)         (Printer)
                                                                        (Slow)

1. Applications write to spool (fast)
2. Applications continue execution (don't wait)
3. Spooler reads from spool (FIFO queue)
4. Spooler sends to device (slow)
5. Device processes one job at a time
```

#### Print Spooling (Classic Example):

**Without Spooling**:
```
User 1 prints (50 pages, 5 minutes)
  ↓
User 1 waits 5 minutes (blocked)
  ↓
User 2 prints (10 pages, 1 minute)
  ↓
User 2 waits 1 minute (blocked)

Total wait time: 6 minutes
Applications blocked during printing!
```

**With Spooling**:
```
User 1: print command → writes to spool (0.1 sec) → returns to work
User 2: print command → writes to spool (0.1 sec) → returns to work
  ↓
Spooler daemon processes queue:
  1. User 1's job (5 minutes)
  2. User 2's job (1 minute)
  
Applications free immediately!
Printing happens in background
```

#### Implementation Example (Linux Print Spooler):

**CUPS (Common Unix Printing System)**:

```bash
# User prints document
lpr document.pdf

# What happens behind the scenes:
# 1. lpr writes to spool directory
cp document.pdf /var/spool/cups/dXXXXX

# 2. Creates job file with metadata
cat > /var/spool/cups/cXXXXX << EOF
JobId: 123
User: john
Document: document.pdf
Copies: 1
Pages: 10
EOF

# 3. Notifies cupsd daemon
kill -HUP $(cat /var/run/cups/cupsd.pid)

# 4. cupsd processes queue in background
cupsd reads job → converts to printer language → sends to printer
```

**View Print Queue**:
```bash
# List print jobs
lpq
Rank    Owner   Job     File(s)                 Total Size
active  john    123     document.pdf            1024000 bytes
1st     sarah   124     report.pdf              2048000 bytes
2nd     mike    125     presentation.pdf        512000 bytes

# Cancel job
lprm 123
```

#### Spooling Process Components:

```c
// Simplified spooler implementation

// 1. Spool structure
typedef struct SpoolJob {
    int job_id;
    char* user;
    char* filename;
    size_t size;
    time_t submitted;
    enum { QUEUED, PRINTING, DONE, ERROR } status;
    struct SpoolJob* next;
} SpoolJob;

typedef struct {
    SpoolJob* head;
    SpoolJob* tail;
    int job_count;
    pthread_mutex_t lock;
    pthread_cond_t job_available;
} SpoolQueue;

// 2. Submit job (user process)
int submit_print_job(const char* filename) {
    // Copy file to spool directory
    char spool_file[256];
    snprintf(spool_file, sizeof(spool_file), 
             "/var/spool/printer/job_%d", next_job_id++);
    
    if (copy_file(filename, spool_file) < 0)
        return -1;
    
    // Add to queue
    SpoolJob* job = malloc(sizeof(SpoolJob));
    job->job_id = next_job_id;
    job->user = strdup(getenv("USER"));
    job->filename = strdup(spool_file);
    job->status = QUEUED;
    job->submitted = time(NULL);
    job->next = NULL;
    
    pthread_mutex_lock(&queue.lock);
    if (queue.tail)
        queue.tail->next = job;
    else
        queue.head = job;
    queue.tail = job;
    queue.job_count++;
    pthread_cond_signal(&queue.job_available);
    pthread_mutex_unlock(&queue.lock);
    
    printf("Job %d submitted\n", job->job_id);
    return job->job_id;
}

// 3. Spooler daemon (background process)
void* spooler_daemon(void* arg) {
    while (1) {
        pthread_mutex_lock(&queue.lock);
        
        // Wait for job
        while (queue.head == NULL) {
            pthread_cond_wait(&queue.job_available, &queue.lock);
        }
        
        // Get next job
        SpoolJob* job = queue.head;
        queue.head = job->next;
        if (queue.head == NULL)
            queue.tail = NULL;
        queue.job_count--;
        
        job->status = PRINTING;
        pthread_mutex_unlock(&queue.lock);
        
        // Print job (slow operation, outside lock)
        printf("Printing job %d: %s\n", job->job_id, job->filename);
        print_to_device(job->filename);
        
        // Clean up
        job->status = DONE;
        unlink(job->filename);  // Delete spool file
        free(job->filename);
        free(job->user);
        free(job);
        
        printf("Job %d completed\n", job->job_id);
    }
    return NULL;
}
```

#### Other Spooling Examples:

**1. Batch Processing (Mainframes)**
```
Users submit batch jobs → Spool to disk → Batch processor executes → Results spooled back

Example: Payroll processing
- 1000 employees
- Each job: compute salary, taxes, deductions
- Spool all jobs, process overnight
```

**2. Email Systems**
```
Send email → Local mail spool → SMTP server → Recipient spool → Delivery
                  ↓
         Retry if recipient offline
         
Spool directory: /var/spool/mail/username
```

**3. Disk Scheduling with Spool**
```
Multiple processes request disk I/O → Spool requests → Disk scheduler optimizes order

Example: SCAN algorithm
- Collect all requests in spool
- Sort by cylinder number
- Service in order (elevator algorithm)
```

#### Advantages of Spooling:

1. **Concurrency**: Multiple users can submit jobs simultaneously
2. **No waiting**: Applications return immediately
3. **Device independence**: Applications don't interact with device directly
4. **Prioritization**: Jobs can be reordered (priority queue)
5. **Fault tolerance**: Jobs survive system crashes (on disk)
6. **Monitoring**: Easy to view queue, cancel jobs

#### Disadvantages:

1. **Disk space**: Requires storage for spool files
2. **Overhead**: Spooler daemon consumes resources
3. **Latency**: Jobs wait in queue
4. **Complexity**: Additional layer of abstraction

---

### Comparison Summary:

| Technique | Storage | Purpose | Size | Volatility | Use Case |
|-----------|---------|---------|------|------------|----------|
| **Buffering** | RAM | Smooth data flow | KB-MB | Volatile | Keyboard input, disk I/O |
| **Caching** | RAM/Disk | Fast repeated access | MB-GB | Mixed | Frequently used data |
| **Spooling** | Disk | Queue jobs for slow device | MB-GB | Persistent | Printing, batch jobs |

**Visual Comparison**:
```
Buffering:
  Producer → [Buffer] → Consumer  (temporary staging)

Caching:
  Request → [Cache?] → Yes: return (fast)
             ↓ No
          Storage → [Cache] ← store copy
                      ↓
                   return (slower first time, fast later)

Spooling:
  User 1 ──┐
  User 2 ──┼→ [Queue on Disk] → Spooler → Slow Device
  User 3 ──┘     (FIFO/Priority)           (one at a time)
```

---

## System Calls in Operating System

**Definition**: System calls are programming interfaces through which user programs request services from the OS kernel.

### Why System Calls?
- Direct hardware access is restricted to kernel mode
- User programs run in user mode (limited privileges)
- System calls provide a controlled way to access kernel services

### Process:
```
User Program → System Call Interface → Kernel Mode → Hardware → Return to User Mode
```

### Types of System Calls:

#### 1. Process Control System Calls
| System Call | Description | Example (Unix/Linux) |
|-------------|-------------|----------------------|
| **fork()** | Create new process | `pid_t pid = fork();` |
| **exec()** | Execute program | `execl("/bin/ls", "ls", NULL);` |
| **wait()** | Wait for process | `wait(&status);` |
| **exit()** | Terminate process | `exit(0);` |
| **kill()** | Send signal | `kill(pid, SIGTERM);` |

**Example**:
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();  // Process Control System Call
    
    if (pid == 0) {
        printf("Child process\n");
        exit(0);  // Process Control System Call
    } else {
        wait(NULL);  // Process Control System Call
        printf("Parent process\n");
    }
    return 0;
}
```

#### 2. File Management System Calls
| System Call | Description | Example |
|-------------|-------------|---------|
| **open()** | Open file | `int fd = open("file.txt", O_RDONLY);` |
| **read()** | Read from file | `read(fd, buffer, size);` |
| **write()** | Write to file | `write(fd, data, size);` |
| **close()** | Close file | `close(fd);` |
| **lseek()** | Reposition offset | `lseek(fd, 0, SEEK_SET);` |

**Example**:
```c
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd = open("example.txt", O_RDWR | O_CREAT, 0644);
    if (fd == -1) return 1;
    
    char data[] = "Hello, World!";
    write(fd, data, sizeof(data));
    
    close(fd);
    return 0;
}
```

#### 3. Device Management System Calls
| System Call | Description |
|-------------|-------------|
| **ioctl()** | Device control |
| **read()** | Read from device |
| **write()** | Write to device |

#### 4. Information Maintenance System Calls
| System Call | Description | Example |
|-------------|-------------|---------|
| **getpid()** | Get process ID | `pid_t pid = getpid();` |
| **getppid()** | Get parent PID | `pid_t ppid = getppid();` |
| **time()** | Get current time | `time_t t = time(NULL);` |
| **sleep()** | Suspend execution | `sleep(5);` |

#### 5. Communication System Calls
| System Call | Description |
|-------------|-------------|
| **pipe()** | Create pipe |
| **shmget()** | Shared memory |
| **mmap()** | Memory mapping |
| **socket()** | Create socket |
| **send()** | Send data |
| **recv()** | Receive data |

**Example - Pipe Communication**:
```c
#include <unistd.h>
#include <stdio.h>

int main() {
    int pipefd[2];
    pipe(pipefd);  // Communication System Call
    
    if (fork() == 0) {
        // Child writes
        close(pipefd[0]);
        write(pipefd[1], "Hello", 5);
        close(pipefd[1]);
    } else {
        // Parent reads
        close(pipefd[1]);
        char buf[10];
        read(pipefd[0], buf, 5);
        printf("Received: %s\n", buf);
        close(pipefd[0]);
    }
    return 0;
}
```

### System Call Mechanism:

1. **User Mode → Kernel Mode Transition**:
   - User program calls library function (e.g., `printf()`)
   - Library function prepares system call
   - Triggers software interrupt (trap)
   - CPU switches to kernel mode
   - Kernel executes the request
   - Returns result to user mode

2. **System Call Number**:
   - Each system call has a unique number
   - Stored in a system call table
   - Kernel uses this number to identify the service

**Example Flow**:
```
write() → libc wrapper → trap/interrupt → kernel checks call number → 
execute write service → copy data → return to user mode → return value to program
```

---

## System Interrupts

**Interrupt**: A signal that temporarily stops the current program execution to handle an urgent event. It's a hardware or software mechanism to get the CPU's attention.

### Why Interrupts?

**Without Interrupts (Polling)**:
```c
// CPU constantly checks device status (wasteful!)
while (1) {
    if (keyboard_has_data()) {
        process_keyboard();
    }
    if (disk_operation_complete()) {
        process_disk();
    }
    // Check hundreds of devices...
}
```
**Problems**: Wastes CPU cycles, inefficient, delays response.

**With Interrupts**:
```c
// CPU does useful work
while (1) {
    execute_user_program();
    // When interrupt occurs, CPU automatically jumps to handler
}

void keyboard_interrupt_handler() {
    process_keyboard();
    // Return to user program
}
```
**Benefits**: Efficient, fast response, CPU utilization optimized.

---

### Types of Interrupts:

#### 1. Hardware Interrupts (Asynchronous)

Generated by **external hardware** devices.

**Examples**:
- **Keyboard**: Key pressed
- **Mouse**: Button clicked
- **Timer**: Regular clock tick
- **Disk**: I/O operation completed
- **Network Card**: Packet arrived
- **Printer**: Job finished

**Characteristics**:
- Asynchronous (occur at unpredictable times)
- Can occur during any instruction
- Device sends signal via **Interrupt Request (IRQ)** line

**IRQ Lines** (x86 Architecture):
```
IRQ 0:  System Timer
IRQ 1:  Keyboard
IRQ 2:  Cascade (for IRQ 8-15)
IRQ 3:  COM2/COM4 (Serial ports)
IRQ 4:  COM1/COM3
IRQ 5:  LPT2 (Parallel port) / Sound Card
IRQ 6:  Floppy Disk
IRQ 7:  LPT1 (Printer)
IRQ 8:  Real-Time Clock (RTC)
IRQ 9:  ACPI / Available
IRQ 10: Available
IRQ 11: Available
IRQ 12: PS/2 Mouse
IRQ 13: Math Coprocessor / FPU
IRQ 14: Primary IDE Controller
IRQ 15: Secondary IDE Controller
```

**Modern Systems**: Use **Advanced Programmable Interrupt Controller (APIC)** with 256 interrupt vectors.

#### 2. Software Interrupts (Synchronous)

Generated by **executing instructions** (also called **Traps** or **Exceptions**).

**Examples**:
- **System Calls**: `int 0x80` (Linux), `syscall` instruction
- **Exceptions**: Division by zero, page fault, invalid opcode
- **Breakpoints**: Debugger breakpoints (`int 3`)

**Characteristics**:
- Synchronous (occur at specific instruction)
- Predictable
- Intentional (system calls) or errors (exceptions)

**System Call Example**:
```c
// User program calls write()
write(1, "Hello", 5);

// Assembly (x86-64 Linux):
mov rax, 1        ; System call number (write)
mov rdi, 1        ; File descriptor (stdout)
mov rsi, msg      ; Buffer address
mov rdx, 5        ; Count
syscall           ; Software interrupt (triggers kernel)
```

#### 3. Exceptions (Faults, Traps, Aborts)

**Fault**: Correctable error, can resume.
```c
int arr[10];
arr[1000] = 42;  // Page fault → OS loads page → Restarts instruction
```

**Trap**: Intentional, for debugging or system calls.
```c
write(1, "test", 4);  // Trap to kernel → Execute → Return
```

**Abort**: Fatal error, cannot recover.
```c
// Hardware failure, double fault
// OS terminates process or panics
```

---

### Interrupt Handling Process:

```
1. Device raises interrupt signal
   |
2. CPU finishes current instruction
   |
3. CPU checks interrupt flag (IF)
   |  (If disabled, ignore; if enabled, continue)
   |
4. CPU identifies interrupt source (IRQ number)
   |
5. Save current execution context:
   - Program Counter (PC)
   - CPU registers
   - Processor flags
   |
6. Disable interrupts (prevent nested interrupts)
   |
7. Look up Interrupt Vector Table (IVT)
   - Get handler address for IRQ
   |
8. Switch to kernel mode (if not already)
   |
9. Execute Interrupt Service Routine (ISR)
   - Minimal work: acknowledge interrupt, save data
   |
10. Schedule bottom half (deferred work)
    |
11. Send End of Interrupt (EOI) signal to controller
    |
12. Re-enable interrupts
    |
13. Restore saved context
    |
14. Resume interrupted program
```

**Example Interrupt Handler** (Linux Kernel Style):
```c
// Top Half (ISR) - Fast, runs with interrupts disabled
static irqreturn_t keyboard_interrupt(int irq, void *dev_id) {
    // Read scancode from keyboard port
    unsigned char scancode = inb(KEYBOARD_DATA_PORT);
    
    // Store in buffer (minimal work)
    keyboard_buffer[buffer_index++] = scancode;
    
    // Schedule bottom half for processing
    tasklet_schedule(&keyboard_tasklet);
    
    // Acknowledge interrupt
    outb(0x20, 0x20);  // Send EOI to PIC
    
    return IRQ_HANDLED;
}

// Bottom Half (Tasklet) - Slower, runs with interrupts enabled
void keyboard_tasklet_func(unsigned long data) {
    // Process scancode (convert to keycode)
    // Update key state
    // Send to input subsystem
    // Can be interrupted by new interrupts
}
```

---

### Interrupt Vector Table (IVT):

**Purpose**: Maps interrupt numbers to handler addresses.

**x86 Real Mode IVT** (Legacy):
- Located at memory address `0x00000`
- 256 entries (4 bytes each: segment:offset)
- Total size: 1 KB

**Examples**:
```
INT 0x00: Divide by Zero
INT 0x01: Single Step (Debug)
INT 0x03: Breakpoint
INT 0x08: System Timer
INT 0x09: Keyboard
INT 0x0E: Page Fault
INT 0x80: Linux System Call (legacy)
```

**x86-64 Interrupt Descriptor Table (IDT)** (Modern):
- 256 entries
- Each entry: 16 bytes
- Contains:
  - Handler address (64-bit)
  - Segment selector
  - Flags (privilege level, gate type)

**Setting Up IDT Entry** (Simplified):
```c
typedef struct {
    uint16_t offset_low;    // Handler address bits 0-15
    uint16_t selector;      // Code segment
    uint8_t  ist;           // Interrupt Stack Table
    uint8_t  flags;         // Type and attributes
    uint16_t offset_mid;    // Handler address bits 16-31
    uint32_t offset_high;   // Handler address bits 32-63
    uint32_t reserved;
} __attribute__((packed)) IDTEntry;

IDTEntry idt[256];

void set_idt_entry(int vector, void (*handler)(), uint8_t flags) {
    uint64_t addr = (uint64_t)handler;
    idt[vector].offset_low  = addr & 0xFFFF;
    idt[vector].offset_mid  = (addr >> 16) & 0xFFFF;
    idt[vector].offset_high = (addr >> 32) & 0xFFFFFFFF;
    idt[vector].selector = 0x08;  // Kernel code segment
    idt[vector].flags = flags;
    idt[vector].ist = 0;
    idt[vector].reserved = 0;
}

// Load IDT
void load_idt() {
    struct {
        uint16_t limit;
        uint64_t base;
    } __attribute__((packed)) idtr;
    
    idtr.limit = sizeof(idt) - 1;
    idtr.base = (uint64_t)&idt;
    
    __asm__ volatile("lidt %0" : : "m"(idtr));
}
```

---

### Interrupt Priority:

**Priority Levels** (High to Low):
1. **Machine Check** (Hardware failure)
2. **Non-Maskable Interrupt (NMI)** (Critical hardware, cannot be disabled)
3. **Double Fault** (Exception while handling exception)
4. **External Hardware Interrupts** (Disk, network, etc.)
5. **Software Interrupts** (System calls)

**Nested Interrupts**:
```
User Program
    ↓
[Interrupt 1 occurs]
    ↓
ISR for Interrupt 1
    ↓
    [Higher priority Interrupt 2 occurs]
        ↓
    ISR for Interrupt 2
        ↓
    [Interrupt 2 completes]
    ↓
ISR for Interrupt 1 resumes
    ↓
[Interrupt 1 completes]
    ↓
User Program resumes
```

**Disabling Interrupts**:
```c
// Disable interrupts (critical section)
unsigned long flags;
local_irq_save(flags);     // Save current state and disable

// Critical code (non-preemptible)
shared_variable++;

local_irq_restore(flags);  // Restore previous state

// Assembly:
cli     ; Clear Interrupt Flag (disable)
// critical code
sti     ; Set Interrupt Flag (enable)
```

---

### Interrupt Controllers:

#### 1. Programmable Interrupt Controller (PIC) - Legacy

**8259 PIC**:
- Handles 8 IRQ lines
- Two PICs cascaded (Master + Slave) = 16 IRQs
- Ports: `0x20-0x21` (Master), `0xA0-0xA1` (Slave)

**Initialization**:
```c
// Initialize Master PIC
outb(0x20, 0x11);  // ICW1: Initialize
outb(0x21, 0x20);  // ICW2: Vector offset (IRQ0 = INT 0x20)
outb(0x21, 0x04);  // ICW3: Slave on IRQ2
outb(0x21, 0x01);  // ICW4: 8086 mode

// Initialize Slave PIC
outb(0xA0, 0x11);
outb(0xA1, 0x28);  // Vector offset (IRQ8 = INT 0x28)
outb(0xA1, 0x02);  // ICW3: Cascade identity
outb(0xA1, 0x01);

// Unmask all interrupts
outb(0x21, 0x00);
outb(0xA1, 0x00);
```

**Send EOI (End of Interrupt)**:
```c
void send_eoi(int irq) {
    if (irq >= 8)
        outb(0xA0, 0x20);  // Send to slave
    outb(0x20, 0x20);      // Send to master
}
```

#### 2. Advanced Programmable Interrupt Controller (APIC) - Modern

**Features**:
- **Local APIC**: One per CPU core
- **I/O APIC**: Handles external devices
- **256 interrupt vectors** (vs 16 for PIC)
- **Inter-Processor Interrupts (IPI)**: CPU-to-CPU communication
- **Better interrupt distribution** (load balancing)

**Advantages**:
- Symmetric Multiprocessing (SMP) support
- More interrupts
- Per-CPU interrupt handling
- Message-based (no IRQ lines)

**IPI Example** (SMP systems):
```c
// CPU 0 sends IPI to CPU 1
void send_ipi(int target_cpu, int vector) {
    // Write to Local APIC registers
    apic_write(APIC_ICR_HIGH, target_cpu << 24);
    apic_write(APIC_ICR_LOW, vector | APIC_ICR_FIXED);
}

// Use case: TLB shootdown
// CPU 0 changes page table, must invalidate CPU 1's TLB
send_ipi(1, TLB_INVALIDATE_VECTOR);
```

---

### Interrupt Latency:

**Interrupt Latency**: Time between interrupt signal and start of ISR.

**Components**:
```
Latency = Finish Current Instruction 
        + Save Context 
        + Identify Interrupt 
        + Look up IVT 
        + Mode Switch 
        + Jump to Handler

Typical: 1-10 microseconds
```

**Reducing Latency**:
1. **Fast context save** (only essential registers)
2. **Efficient IVT lookup** (hardware support)
3. **Short ISRs** (top half/bottom half split)
4. **Real-time kernels** (predictable ISR execution)

---

### Top Half vs Bottom Half:

**Problem**: ISRs must be fast (interrupts disabled).

**Solution**: Split work into two parts.

#### Top Half (Hard IRQ):
- **Executes immediately** when interrupt occurs
- **Interrupts disabled** (or at high priority)
- **Minimal work**:
  - Acknowledge hardware
  - Read/save urgent data
  - Schedule bottom half
- **Fast** (microseconds)

#### Bottom Half (Soft IRQ):
- **Executes later** (deferred)
- **Interrupts enabled**
- **Can be interrupted** by new interrupts
- **Heavy processing**:
  - Data processing
  - Protocol handling
  - Wake up processes
- **Slower** (milliseconds)

**Linux Mechanisms**:
1. **Softirqs**: High-priority bottom half
2. **Tasklets**: Built on softirqs, simpler API
3. **Work Queues**: Run in process context (can sleep)

**Example - Network Packet**:
```c
// TOP HALF (Hard IRQ)
irqreturn_t network_interrupt(int irq, void *dev) {
    // 1. Acknowledge hardware
    ack_hardware();
    
    // 2. Disable device interrupts
    disable_nic_interrupts();
    
    // 3. Schedule bottom half
    napi_schedule(&dev->napi);  // NAPI = New API
    
    return IRQ_HANDLED;
}
// Time: ~1-5 microseconds

// BOTTOM HALF (Softirq/NAPI)
int network_poll(struct napi_struct *napi, int budget) {
    // 4. Read packets from NIC
    for (int i = 0; i < budget; i++) {
        struct sk_buff *skb = receive_packet();
        if (!skb) break;
        
        // 5. Process packet (protocol layers)
        netif_receive_skb(skb);  // → IP → TCP → Socket
    }
    
    // 6. Re-enable interrupts
    if (all_packets_processed()) {
        enable_nic_interrupts();
        napi_complete(napi);
    }
    
    return packets_processed;
}
// Time: ~100-1000 microseconds
```

---

### Interrupt Coalescing:

**Problem**: Too many interrupts (e.g., 1 interrupt per network packet at 1 Gbps = 1.5M interrupts/sec!).

**Solution**: Batch multiple events into single interrupt.

**Techniques**:
1. **Time-based**: Interrupt every N microseconds
2. **Count-based**: Interrupt after N packets
3. **Adaptive**: Adjust based on load

**Example** (Network Card):
```
Without Coalescing:
1 packet → 1 interrupt → 1000 packets/ms → 1000 interrupts/ms
Overhead: 50% CPU (context switches)

With Coalescing (10 packets/interrupt):
10 packets → 1 interrupt → 100 interrupts/ms
Overhead: 5% CPU
Trade-off: Slightly higher latency (acceptable for throughput)
```

---

### Real-World Examples:

#### Example 1: Timer Interrupt (Scheduler)
```c
// Timer fires every 1ms (HZ=1000)
void timer_interrupt_handler() {
    // Top half
    jiffies++;  // Increment kernel tick counter
    
    // Check if current process exhausted time slice
    if (--current->time_slice == 0) {
        current->need_resched = 1;  // Mark for rescheduling
    }
    
    // Update process accounting
    update_process_times();
    
    // Schedule softirq for timer callbacks
    raise_softirq(TIMER_SOFTIRQ);
}
// Called 1000 times per second on each CPU
```

#### Example 2: Page Fault (Exception)
```c
void page_fault_handler(struct pt_regs *regs, unsigned long error_code) {
    // Get faulting address
    unsigned long address = read_cr2();
    
    // Check if valid access
    struct vm_area_struct *vma = find_vma(current->mm, address);
    if (!vma || address < vma->vm_start) {
        // Invalid access → SIGSEGV
        send_signal(SIGSEGV, current);
        return;
    }
    
    // Valid access, page not present
    if (!(error_code & PAGE_PRESENT)) {
        // Demand paging: allocate and map page
        struct page *page = alloc_page(GFP_KERNEL);
        map_page(current->mm, address, page);
        
        // If file-backed, read from disk
        if (vma->vm_file) {
            read_page_from_file(vma->vm_file, address, page);
        }
    }
    
    // Restart instruction
}
```

#### Example 3: Keyboard Interrupt
```c
// Minimal ISR
irqreturn_t keyboard_isr(int irq, void *dev_id) {
    unsigned char scancode = inb(0x60);  // Read from keyboard
    keyboard_buffer[head++] = scancode;
    head %= BUFFER_SIZE;
    
    wake_up_interruptible(&keyboard_wait);
    return IRQ_HANDLED;
}

// User space read blocks until key pressed
ssize_t keyboard_read(struct file *file, char __user *buf, 
                      size_t count, loff_t *ppos) {
    // Sleep until interrupt wakes us
    wait_event_interruptible(keyboard_wait, head != tail);
    
    // Copy data to user space
    unsigned char scancode = keyboard_buffer[tail++];
    tail %= BUFFER_SIZE;
    
    copy_to_user(buf, &scancode, 1);
    return 1;
}
```

---

### Interrupt vs Polling:

| Feature | Interrupt | Polling |
|---------|-----------|----------|
| **CPU Usage** | Efficient (CPU free until event) | Wasteful (constantly checking) |
| **Response Time** | Fast (immediate notification) | Depends on polling frequency |
| **Complexity** | Complex (context switching) | Simple |
| **Overhead** | Context switch overhead | Polling loop overhead |
| **Best For** | Infrequent events (keyboard) | High-frequency events (busy NIC) |
| **Power** | Low power (CPU can sleep) | High power (CPU always active) |

**Hybrid Approach (NAPI - Linux Network)**:
```
Low traffic: Interrupt-driven (efficient)
High traffic: Switch to polling (avoid interrupt storm)
```

---

### Common Interrupt Numbers (x86):

```
0-31:   CPU Exceptions (Reserved by Intel)
  0:    Divide by Zero
  1:    Debug
  3:    Breakpoint
  6:    Invalid Opcode
  8:    Double Fault
  13:   General Protection Fault
  14:   Page Fault
  
32-47:  Hardware Interrupts (PIC mapping)
  32:   Timer (IRQ 0)
  33:   Keyboard (IRQ 1)
  44:   Mouse (IRQ 12)
  46:   Primary IDE (IRQ 14)
  
48-255: Available for OS use
  128:  Legacy Linux system call (0x80)
  129:  Used by some drivers
  ...
```

---

## How Operating System Boots Up?

**Boot Process** (also called **Bootstrapping**) is the sequence of operations that loads the OS into memory when the computer is powered on.

### Boot Process Steps:

#### 1. Power On Self Test (POST)
- **Performed by**: BIOS/UEFI firmware
- **Purpose**: Check hardware components
- **Actions**:
  - Tests CPU, RAM, keyboard, display
  - Checks for hardware errors
  - Beeps indicate errors (1 beep = success, multiple = error)
- **Duration**: Few seconds

#### 2. BIOS/UEFI Initialization
- **BIOS** (Basic Input/Output System) - Legacy
- **UEFI** (Unified Extensible Firmware Interface) - Modern

**Functions**:
- Initialize hardware components
- Configure system settings
- Identify boot device (HDD, SSD, USB, Network)
- Load boot loader

**Boot Device Priority**:
```
1st: USB Drive
2nd: Hard Disk
3rd: CD/DVD
4th: Network Boot
```

#### 3. Master Boot Record (MBR) / GUID Partition Table (GPT)
- **Location**: First sector of boot disk (512 bytes for MBR)
- **Contains**:
  - Boot loader code
  - Partition table
  - Boot signature (0x55AA)

**MBR Structure**:
```
[446 bytes: Bootstrap code]
[64 bytes: Partition table]
[2 bytes: Boot signature]
```

**GPT** (Modern, used with UEFI):
- Supports larger disks (>2TB)
- More partitions (128 vs 4 primary)
- Better redundancy

#### 4. Boot Loader Execution
**Examples**: 
- **GRUB** (Grand Unified Bootloader) - Linux
- **Windows Boot Manager** - Windows
- **BootX** - macOS

**Functions**:
- Display boot menu (for multi-OS)
- Load kernel into memory
- Pass control to kernel

**GRUB Menu Example**:
```
Ubuntu
Advanced options for Ubuntu
Windows Boot Manager
Memory test (memtest86+)
```

#### 5. Kernel Loading
- Boot loader loads kernel into RAM
- Kernel decompresses itself
- Initializes hardware drivers
- Mounts root file system

**Linux Kernel Loading**:
```bash
# Kernel image location
/boot/vmlinuz-5.15.0-generic

# Initial RAM disk (contains drivers)
/boot/initrd.img-5.15.0-generic
```

#### 6. Init Process (PID 1)
- **First process** started by kernel
- **Parent** of all other processes
- **Types**:
  - **SysV init** - Traditional (uses runlevels)
  - **systemd** - Modern Linux (parallel startup)
  - **Upstart** - Ubuntu (older versions)
  - **launchd** - macOS

**systemd Example**:
```bash
# systemd is PID 1
ps -p 1
# Output: 1 ?   Ss   0:01 /sbin/init

# systemd starts services
systemctl list-units --type=service
```

#### 7. System Initialization
- Start system services (daemons)
- Mount file systems
- Configure network
- Start login manager

**Runlevels (SysV init)**:
```
0 - Halt
1 - Single user mode
2 - Multi-user mode (no networking)
3 - Multi-user mode (with networking)
4 - Unused
5 - Multi-user mode (with GUI)
6 - Reboot
```

**systemd Targets** (equivalent to runlevels):
```
poweroff.target    → Runlevel 0
rescue.target      → Runlevel 1
multi-user.target  → Runlevel 3
graphical.target   → Runlevel 5
reboot.target      → Runlevel 6
```

#### 8. User Login
- Display login screen (GUI) or login prompt (CLI)
- Authenticate user
- Start user session
- Launch desktop environment

**Example - Linux Login**:
```
1. Display Manager (GDM, LightDM) starts
2. User enters credentials
3. PAM (Pluggable Authentication Modules) validates
4. Shell initialized (~/.bashrc, ~/.profile)
5. Desktop environment starts (GNOME, KDE)
```

### Complete Boot Sequence Diagram:

```
Power On
    ↓
POST (BIOS/UEFI)
    ↓
Boot Device Selection
    ↓
MBR/GPT Read
    ↓
Boot Loader (GRUB/Windows Boot Manager)
    ↓
Kernel Loading
    ↓
Hardware Initialization
    ↓
Root File System Mount
    ↓
Init Process (systemd/init)
    ↓
System Services Start
    ↓
User Login
    ↓
Desktop Environment
```

### Boot Logs:
**Linux**:
```bash
# View boot messages
dmesg | less

# View systemd boot time
systemd-analyze time

# View service startup times
systemd-analyze blame
```

**Windows**:
- Event Viewer → Windows Logs → System
- Filter by Event ID 12, 13 (boot events)

---

## Difference between 32-bit & 64-bit Operating System

### Architecture Basics:
- **32-bit**: Processor can handle 32 bits of data at once
- **64-bit**: Processor can handle 64 bits of data at once

### Key Differences:

| Feature | 32-bit OS | 64-bit OS |
|---------|-----------|-----------|
| **Maximum RAM** | 4 GB (2³² bytes) | 16 Exabytes (2⁶⁴ bytes) theoretically<br>Practical: 128 GB to 6 TB |
| **CPU Registers** | 32-bit wide | 64-bit wide |
| **Addressable Memory** | 2³² = 4,294,967,296 addresses | 2⁶⁴ = 18,446,744,073,709,551,616 addresses |
| **Performance** | Slower for large data | Faster for large computations |
| **File System** | FAT32 (4 GB file limit) | NTFS, ext4 (16 EB file limit) |
| **Software Compatibility** | Can't run 64-bit apps | Can run both 32-bit and 64-bit apps |
| **Security** | Less secure | More secure (ASLR, DEP) |

### Memory Addressing Example:

**32-bit**:
```
Maximum addressable memory = 2^32 bytes = 4 GB

Memory addresses: 0x00000000 to 0xFFFFFFFF

Even if you have 8 GB RAM, OS can only use 4 GB
(Actually ~3.5 GB due to hardware reservations)
```

**64-bit**:
```
Maximum addressable memory = 2^64 bytes = 16 Exabytes

Memory addresses: 0x0000000000000000 to 0xFFFFFFFFFFFFFFFF

Modern CPUs use 48-bit addressing (256 TB) for practical purposes
```

### Performance Comparison:

**32-bit Integer Range**:
- Signed: -2,147,483,648 to 2,147,483,647
- Unsigned: 0 to 4,294,967,295

**64-bit Integer Range**:
- Signed: -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807
- Unsigned: 0 to 18,446,744,073,709,551,615

### Program Files Location:

**Windows**:
```
32-bit OS:
- C:\Program Files\           (32-bit programs only)

64-bit OS:
- C:\Program Files\           (64-bit programs)
- C:\Program Files (x86)\     (32-bit programs)
```

### Checking Your System:

**Windows**:
```cmd
# Command Prompt
wmic os get osarchitecture

# PowerShell
(Get-WmiObject Win32_OperatingSystem).OSArchitecture
```

**Linux**:
```bash
# Check architecture
uname -m
# Output: x86_64 (64-bit) or i686/i386 (32-bit)

# Check OS
getconf LONG_BIT
# Output: 64 or 32

# Detailed info
lscpu | grep "CPU op-mode"
# Output: CPU op-mode(s): 32-bit, 64-bit
```

**macOS**:
```bash
uname -m
# x86_64 (Intel 64-bit) or arm64 (Apple Silicon)
```

### WoW64 (Windows on Windows 64):
- **Purpose**: Allows 32-bit applications to run on 64-bit Windows
- **How**: Translation layer that converts 32-bit calls to 64-bit
- **Performance**: Slight overhead, but generally good compatibility

**Example**:
```
32-bit app → WoW64 layer → 64-bit Windows kernel → 64-bit hardware
```

### Advantages of 64-bit:

1. **More RAM**: Support for >4 GB memory
2. **Better Performance**: 
   - Larger CPU registers
   - More efficient processing of large datasets
   - Better for video editing, 3D rendering, scientific computing
3. **Enhanced Security**:
   - **Kernel Patch Protection** (PatchGuard)
   - **Address Space Layout Randomization** (ASLR)
   - **Data Execution Prevention** (DEP)
   - **Hardware DEP** required for 64-bit Windows
4. **Future-Proof**: Modern software targets 64-bit

### Disadvantages of 64-bit:

1. **Increased Memory Usage**: 
   - Pointers are 8 bytes instead of 4 bytes
   - Programs use slightly more RAM
2. **Driver Compatibility**: 
   - 32-bit drivers don't work on 64-bit OS
   - Can be issue with older hardware
3. **Legacy Software**: 
   - Some old programs may not work
   - 16-bit applications cannot run on 64-bit Windows

### Practical Example - Memory Usage:

**C Code**:
```c
#include <stdio.h>

int main() {
    printf("Size of int: %zu bytes\n", sizeof(int));
    printf("Size of long: %zu bytes\n", sizeof(long));
    printf("Size of pointer: %zu bytes\n", sizeof(void*));
    return 0;
}
```

**Output on 32-bit**:
```
Size of int: 4 bytes
Size of long: 4 bytes
Size of pointer: 4 bytes
```

**Output on 64-bit**:
```
Size of int: 4 bytes
Size of long: 8 bytes
Size of pointer: 8 bytes
```

### Migration Considerations:

**When to use 32-bit**:
- Old hardware (pre-2003 CPUs)
- Limited RAM (<4 GB)
- Legacy software requirements
- Embedded systems with resource constraints

**When to use 64-bit**:
- Modern hardware (post-2010)
- RAM >4 GB
- Resource-intensive applications (gaming, video editing, VMs)
- Security requirements
- Latest software support

---

## Interview Questions

### Basic Level:

1. **What is an interrupt? Why are interrupts important in OS?**
   - Answer: An interrupt is a signal that temporarily stops current program execution to handle an urgent event. Interrupts are important because they enable efficient I/O handling without wasting CPU cycles on polling, allow timely response to external events, and enable multitasking through timer interrupts.

2. **What is the difference between hardware and software interrupts?**
   - Answer: Hardware interrupts are generated by external devices (keyboard, disk, network card) and are asynchronous. Software interrupts (traps) are generated by executing instructions (system calls, exceptions) and are synchronous. Hardware interrupts improve I/O efficiency; software interrupts provide controlled access to kernel services.

3. **What is an operating system and why is it needed?**
   - Answer: OS is system software that manages hardware resources and provides services for applications. It's needed to: abstract hardware complexity, manage resources efficiently, provide user interface, ensure security, and enable multitasking.

2. **Explain the main functions of an operating system.**
   - Answer: Process management, memory management, file system management, I/O management, security and protection, user interface provision.

3. **What is the difference between 32-bit and 64-bit OS?**
   - Answer: 32-bit can address 4 GB RAM max (2³² addresses), 64-bit can address much more (theoretically 16 EB). 64-bit has larger registers, better performance, enhanced security, but uses more memory per application.

4. **What are the different types of operating systems?**
   - Answer: Batch OS, Time-sharing OS, Distributed OS, Real-Time OS (Hard/Soft), Network OS, Mobile OS.

5. **What is the difference between buffering and caching?**
   - Answer: Buffering is temporary storage during data transfer (data passes through once, like keyboard input buffer). Caching stores frequently accessed data for repeated use (data reused multiple times, like web page cache). Buffering handles speed mismatch; caching improves access time.

6. **What is spooling? Give an example.**
   - Answer: Spooling (Simultaneous Peripheral Operations On-Line) queues jobs for slow devices on disk. Example: Print spooling - multiple users send print jobs to queue; printer processes them one at a time. Users don't wait; jobs are stored on disk until printer is ready.

7. **What is a kernel? Name different types.**
   - Answer: Kernel is the core of OS that manages system resources. Types: Monolithic (all services in kernel space), Microkernel (minimal services in kernel), Hybrid (combination of both).

### Intermediate Level:

6. **Explain the interrupt handling process. What are the steps involved?**
   - Answer: (1) Device raises interrupt signal, (2) CPU finishes current instruction, (3) CPU saves context (PC, registers, flags), (4) Disables interrupts, (5) Looks up Interrupt Vector Table for handler address, (6) Switches to kernel mode, (7) Executes ISR (top half), (8) Sends EOI signal, (9) Schedules bottom half if needed, (10) Re-enables interrupts, (11) Restores context, (12) Resumes interrupted program.

7. **What is the difference between top half and bottom half in interrupt handling?**
   - Answer: Top half (hard IRQ) executes immediately with interrupts disabled, does minimal work (acknowledge hardware, save data, schedule bottom half), very fast (~1-5 μs). Bottom half (soft IRQ) executes later with interrupts enabled, handles heavy processing, can be interrupted, slower (~100-1000 μs). This split prevents long ISR execution from blocking other interrupts.

8. **Compare single buffering and double buffering. Which is more efficient?**
   - Answer: Single buffering uses one buffer; CPU waits while filling buffer (read time + process time per block). Double buffering uses two buffers; one fills while other processes, overlapping I/O and computation (max(read, process) time). Double buffering is more efficient. Example: If read=10ms, process=8ms: Single=18ms/block, Double=10ms/block (1.8x faster).

9. **Explain cache hit ratio and effective access time. Calculate EAT for 90% hit ratio, 1ns cache, 100ns memory.**
   - Answer: Hit ratio = cache hits / total accesses. EAT = hit_ratio × cache_time + miss_ratio × (cache_time + memory_time). 
   Calculation: EAT = 0.9 × 1 + 0.1 × (1 + 100) = 0.9 + 10.1 = 11 ns. Without cache: 100ns. Speedup: 9.1x.

10. **Explain the difference between multitasking and multithreading.**
   - Answer: Multitasking = multiple processes running concurrently, each with separate memory space. Multithreading = multiple threads within a single process sharing the same memory space. Multithreading has lower overhead but less isolation.

11. **What is a system call? Give examples.**
   - Answer: System call is an interface for user programs to request kernel services. Examples: fork() for process creation, open()/read()/write() for file operations, socket() for network communication.

12. **How does an OS boot up? Explain the sequence.**
   - Answer: POST → BIOS/UEFI initialization → Boot device selection → MBR/GPT read → Boot loader execution → Kernel loading → Hardware initialization → Root FS mount → Init process → System services → User login.

13. **What is the difference between BIOS and UEFI?**
   - Answer: BIOS (legacy) uses MBR, 16-bit mode, limited to 2 TB disks. UEFI (modern) uses GPT, 32/64-bit mode, supports >2 TB disks, faster boot, secure boot feature, better UI.

14. **What are the components of an operating system?**
    - Answer: Kernel, Process Management, Memory Management, File System, I/O System, Secondary Storage Management, Command Interpreter (Shell), Security & Protection.

### Advanced Level:

15. **Compare PIC and APIC interrupt controllers. Why did modern systems move to APIC?**
    - Answer: PIC (8259) supports only 16 IRQ lines, single CPU, no priority flexibility. APIC provides 256 interrupt vectors, per-CPU Local APIC, I/O APIC for devices, Inter-Processor Interrupts (IPI) for SMP, better load balancing, message-based (no physical IRQ lines). Modern systems use APIC for multicore support, more devices, and better interrupt distribution.

16. **Explain interrupt coalescing and when it's beneficial.**
    - Answer: Interrupt coalescing batches multiple events into single interrupt (e.g., network card waits for 10 packets or 100 μs before interrupting). Benefits: Reduces interrupt overhead (fewer context switches), improves throughput, lowers CPU usage. Trade-off: Slightly higher latency. Beneficial for high-throughput scenarios (network, disk I/O). At 1 Gbps, without coalescing = 1.5M interrupts/sec (50% CPU overhead); with coalescing = 150K interrupts/sec (5% overhead).

17. **Compare write-through, write-back, and write-around cache policies.**
    - Answer:
      - Write-through: Write to cache AND memory simultaneously. Pros: Consistency, no data loss. Cons: Slow writes.
      - Write-back: Write to cache only, mark dirty, write to memory on eviction. Pros: Fast writes. Cons: Complex, data loss risk if crash.
      - Write-around: Write directly to memory, bypass cache. Pros: Good for large sequential writes. Cons: Cache miss on next read.
      Real systems use write-back for performance with battery-backed cache or journaling for safety.

18. **Explain cache coherence problem in multiprocessor systems and MESI protocol.**
    - Answer: Problem: Multiple CPUs with separate caches can have inconsistent copies of same data. Example: CPU0 cache has X=10, CPU1 cache has X=10. CPU0 writes X=20. CPU1's copy is now stale.
      MESI states: M=Modified (dirty, exclusive), E=Exclusive (clean), S=Shared (multiple copies), I=Invalid. When CPU writes, other CPUs' copies invalidated. They must re-fetch. Ensures consistency via snooping or directory-based protocols.

19. **Explain the system call mechanism. How does transition from user mode to kernel mode happen?**
    - Answer: User program calls library wrapper → Library prepares system call → Triggers software interrupt/trap → CPU switches to kernel mode → Kernel identifies call using system call number → Executes service → Returns to user mode → Result returned to program.

20. **Compare Monolithic, Microkernel, and Hybrid kernel architectures.**
    - Answer: 
      - Monolithic: All services in kernel space. Pros: Fast, direct access. Cons: Large, less modular, one crash can bring down system. Example: Linux.
      - Microkernel: Minimal services in kernel, rest in user space. Pros: Modular, stable, secure. Cons: Slower due to more context switches. Example: Minix, QNX.
      - Hybrid: Combines both. Pros: Balance of speed and modularity. Cons: Complex design. Example: Windows NT, macOS.

21. **What is WoW64? How does it work?**
    - Answer: Windows on Windows 64 is a compatibility layer that allows 32-bit applications to run on 64-bit Windows. It translates 32-bit system calls to 64-bit equivalents, manages separate 32-bit registry views, and redirects file system access to appropriate directories.

22. **Why can't a 32-bit OS utilize more than 4 GB of RAM even if installed?**
    - Answer: 32-bit address space can represent 2³² = 4,294,967,296 unique memory addresses. Each address points to 1 byte, so maximum addressable memory is 4 GB. Even with Physical Address Extension (PAE), individual processes are limited to 4 GB address space.

23. **Explain the boot process for a dual-boot system (Windows + Linux).**
    - Answer: BIOS/UEFI → GRUB bootloader loads (typically installed by Linux) → GRUB displays menu with OS options → User selects OS → If Linux: GRUB loads Linux kernel → If Windows: GRUB chainloads Windows Boot Manager → Windows Boot Manager loads Windows kernel → Respective OS boots.

### Scenario-Based Questions:

24. **A high-frequency trading system experiences latency spikes. Investigation shows interrupt storms from network card (10M interrupts/sec). How would you solve this?**
    - Answer: Solutions: (1) Enable interrupt coalescing on NIC (batch 16-32 packets per interrupt), (2) Use NAPI polling (switch to polling mode under high load), (3) Dedicate CPU cores to interrupt handling (IRQ affinity), (4) Increase interrupt mitigation timer, (5) Use kernel bypass techniques (DPDK, SR-IOV) to poll in user space without interrupts. Expected result: Reduce interrupts to ~300K/sec, lower latency from 50 μs to <10 μs.

25. **Video streaming application stutters despite fast network. Analysis shows network delivers data in bursts. How does buffering help?**
    - Answer: Implement circular buffer (10-30 seconds). Network fills buffer faster than playback consumes during bursts. During slow periods, playback continues from buffer. Buffer smooths variable network throughput. Implementation: Producer thread reads from network into ring buffer, consumer thread decodes from buffer. Use mutexes/condition variables for synchronization. Result: Smooth playback despite network variability.

26. **Database queries are slow despite fast SSD. EXPLAIN shows table scans. What caching strategy would help?**
    - Answer: Implement query result cache (LRU eviction). Cache frequently accessed rows/query results in memory. For read-heavy workload: (1) Check cache on query, (2) If miss, query SSD and cache result, (3) If cache full, evict LRU entry. Add indexes to avoid table scans. Use write-through or write-back with WAL for consistency. Expected: 10-100x speedup for repeated queries (memory access vs SSD access).

27. **Print server crashes during high load, losing all queued jobs. How would you prevent this?**
    - Answer: Robust spooling system: (1) Store spool files on disk (/var/spool/printer), not RAM, (2) Write job metadata to persistent queue before accepting, (3) Use transaction log for atomicity, (4) Implement crash recovery: on restart, scan spool directory and rebuild queue, (5) Add priority levels for urgent jobs, (6) Implement job status tracking (queued, printing, done, error). Use separate spooler daemon process that auto-restarts on crash. Result: Jobs survive crashes, can be resumed.

28. **A user complains that their newly installed 8 GB RAM shows only 3.5 GB usable. What could be the issue?**
    - Answer: Most likely running 32-bit OS which can only address ~4 GB, with some reserved for hardware (video memory, BIOS). Solution: Install 64-bit OS.

29. **During boot, the computer beeps multiple times and doesn't start. What could be the issue?**
    - Answer: POST failure. Different beep patterns indicate specific hardware issues (RAM failure, CPU error, graphics card issue). Check BIOS/motherboard manual for beep code meanings. Could need hardware inspection/replacement.

30. **You need to run a 16-bit application on modern Windows. What are your options?**
    - Answer: 16-bit apps don't run natively on 64-bit Windows. Options: Use 32-bit Windows, use virtual machine with older OS, use DOSBox emulator, use compatibility tools, or modernize the application.

31. **Compare the boot time optimization techniques in modern OS vs traditional OS.**
    - Answer: Modern: Parallel service startup (systemd), hybrid boot/fast startup (Windows), SSD optimization, preloading frequently used services, kernel compression. Traditional: Sequential startup (SysV init), all services loaded at boot, HDD optimization, no preloading.

32. **A system has 16 GB RAM but applications are still slow. As an OS developer, what aspects would you investigate?**
    - Answer: 
      - Check memory usage (free/used/cached)
      - Verify 64-bit OS is installed
      - Check for memory leaks
      - Analyze swapping/paging activity
      - Review process priorities
      - Check CPU bottlenecks
      - Inspect disk I/O (HDD vs SSD)
      - Review kernel memory management settings
      - Check for malware/background processes

---

**End of OS Fundamentals Notes**
