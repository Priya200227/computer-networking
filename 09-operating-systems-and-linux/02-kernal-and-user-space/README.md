# 02 - Kernel and User Space

[← Back to Operating Systems and Linux Repository](https://github.com/Priya200227/computer-networking/tree/main/09-operating-systems-and-linux)

![Privilege boundary and system-call path](../assets/02-kernel-user-space.svg)

## 1. Two execution modes

Modern CPUs provide privilege levels. On a typical OS, ordinary application code executes with restricted privileges (user mode), while the kernel executes with elevated privileges (kernel mode).

This separation is a security and reliability boundary:
- User code cannot execute privileged instructions or directly control hardware.
- Kernel code can manage address translation, devices, interrupts and process scheduling.
- A failure in a user process is usually contained to that process; a kernel failure can affect the entire system.

## 2. What happens during a system call?

Consider a process that wants to read from a file descriptor:

```python
with open("report.csv", "r", encoding="utf-8") as file:
    first_line = file.readline()
```

The Python-level call is not necessarily one system call. The runtime/library may buffer data and issue lower-level operations. At the OS boundary, the conceptual path is:

1. The process requests an operation through a library/API.
2. A system-call instruction transfers control to a kernel entry point.
3. The kernel validates arguments and permissions, performs the requested operation, and handles possible blocking.
4. A return value or error is delivered to the process; execution resumes in user mode.

A **system call is the controlled interface**. It is not permission for the process to execute arbitrary kernel code.

## 3. Examples of system-call families

| Need | Representative Linux interfaces | Why an application needs them |
|---|---|---|
| Process creation/execution | `fork`, `execve`, `clone` | Start another program or execution context |
| Files | `openat`, `read`, `write`, `close` | Access files and streams |
| Memory | `mmap`, `munmap`, `brk` | Establish or release memory mappings |
| Networking | `socket`, `connect`, `accept`, `sendto` | Build network services and clients |
| Waiting/signals | `wait4`, `poll`, `rt_sigaction` | Coordinate processes and events |

Names are Linux-specific examples; APIs differ across operating systems.

## 4. Why this matters for Python and backend work

- A Python process still runs in user space.
- `open()`, sockets, subprocesses and many runtime operations eventually rely on OS services.
- A permission error can be enforced by the kernel even when the Python code itself is valid.
- A process blocked on I/O may not be using CPU while it waits.
- Container processes are still ordinary processes managed by the host kernel (for typical Linux containers).

## 5. Inspect without entering kernel internals

```bash
strace -f -e trace=openat,read,write python -c "print('hello')"
```

On Linux, `strace` can show system calls made by a process. It may not be installed, and output varies by Python version and environment. Use it to observe the boundary, not to memorize every call.

## 6. Check your understanding

1. Why is user mode not allowed to issue privileged device instructions?
2. Does a Python function call always equal one system call?
3. What is the difference between a library API and the kernel system-call interface?

