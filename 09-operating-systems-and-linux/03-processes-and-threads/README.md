# 03 - Processes and Threads

[← Back to Operating Systems and Linux Repository](https://github.com/Priya200227/computer-networking/tree/main/09-operating-systems-and-linux)

![Process address spaces and thread state](../assets/03-process-thread.svg)

## 1. Program, process and thread

These terms describe different things:

- **Program:** executable code and associated static data stored on disk.
- **Process:** a running instance of a program, with an OS-managed identity, virtual address space and resources.
- **Thread:** an execution stream inside a process. A thread has its own program counter/register state and stack, while threads in one process share the process's address space and many resources.

A program can have multiple process instances. One process can have multiple threads.

## 2. What belongs to a process and what belongs to a thread?

| Mostly process-level | Per-thread execution state |
|---|---|
| Virtual address space | Program counter / instruction pointer |
| Code, heap and global data mappings | CPU registers |
| Open file descriptors (shared by threads) | Stack |
| Credentials and process identity | Thread-local storage / thread identity |
| Many OS resources and signal dispositions | Scheduling state and signal mask (platform details vary) |

The table is a useful conceptual model; exact OS data structures and semantics vary.

## 3. Why threads share memory-and why that is dangerous

Threads in one process can exchange data through shared objects without serializing and sending messages to a separate process. This can reduce communication overhead.

But shared writable state creates concurrency hazards:
- **Race condition:** the result depends on the timing/interleaving of operations.
- **Data race:** conflicting concurrent memory accesses without proper synchronization (language/runtime definition matters).
- **Deadlock:** threads wait indefinitely for resources held by one another.
- **Lock contention:** threads spend time waiting for a synchronization primitive.

Use locks, queues, immutable data, or other deliberate coordination mechanisms. Do not assume that shared memory automatically means safe coordination.

## 4. Processes vs threads: practical trade-offs

| Dimension | Separate processes | Threads in one process |
|---|---|---|
| Memory | Separate virtual address spaces by default | Shared address space |
| Fault isolation | Usually stronger | A fatal process failure affects all its threads |
| Communication | IPC, sockets, pipes, shared memory | Shared objects, queues, locks |
| Startup/resource cost | Often higher | Often lower |
| State sharing | Explicit | Convenient but must be synchronized |
| Common use | Service workers, process pools, isolation | I/O concurrency, parallel work where runtime permits |

Python note: CPython's traditional GIL limits simultaneous execution of Python bytecode in threads within one interpreter build, but threads remain useful for I/O-bound concurrency. Multiprocessing uses separate processes. Python implementations/build configurations can differ; do not reduce the general OS thread model to the GIL.

## 5. Observe processes and threads on Linux

```bash
ps -ef
ps -T -p <PID>       # show threads for a process
top -H -p <PID>      # per-thread view in top
```

Python example:

```python
import os
import threading

print("PID:", os.getpid())
print("Thread:", threading.current_thread().name)
```

## 6. Check your understanding

1. If two threads modify the same Python list, what makes the operation unsafe?
2. Why does one process generally have better fault isolation than threads within one process?
3. When might you choose a process pool rather than a thread pool?

