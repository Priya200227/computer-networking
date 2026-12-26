# 01 — Operating System

![Operating system resource-management view](../assets/01-os-overview.svg)

## 1. What problem does an OS solve?

An operating system is the privileged software layer that coordinates access to hardware and exposes stable abstractions to applications. Applications should not need to know the details of a particular SSD controller, network adapter, memory controller or CPU scheduling policy.

The OS offers abstractions such as:
- **Process:** an executing program with an isolated virtual address space and operating-system-managed resources.
- **File:** a named, persistent byte stream with permissions and metadata.
- **Virtual memory:** a process-visible address space translated and protected by the OS/hardware.
- **Socket:** an endpoint for communicating over a network.
- **System call:** a controlled entry point through which a process requests a kernel service.

## 2. Trace a simple application operation

Suppose a Python service executes `open("config.json")`:
1. Python's runtime/library prepares the request.
2. The process invokes an OS interface that ultimately uses a system call.
3. The kernel checks the request in the process's context and consults filesystem state and permissions.
4. The filesystem/device layers obtain the required data, possibly from cache rather than physical storage.
5. The result or an error is returned to the process.

The key point is that the application asks for an operation; the kernel mediates access and enforces rules. The application does not directly operate the storage controller.

## 3. Major responsibilities

| Responsibility | What it manages | Example you will encounter |
|---|---|---|
| Process management | Creation, termination, scheduling, signals | Running `python app.py`, `ps`, `kill` |
| Memory management | Address spaces, allocation, virtual memory | Separate memory of two Python processes |
| File systems | Names, directories, permissions, storage | `open()`, `ls`, file permissions |
| I/O and devices | Drivers, buffering, interrupts | Reading a file or using a network interface |
| Networking | Sockets and protocol implementation | A FastAPI server listening on a port |
| Protection | Isolation, users, permissions, privilege | A process cannot arbitrarily read another process's memory |

## 4. OS, kernel, shell and applications are not synonyms

- **Kernel:** the core privileged component that manages resources and provides system-call services.
- **Operating system:** commonly includes the kernel plus system libraries, utilities, services, configuration and user-facing tools.
- **Shell:** a user-space command interpreter that launches programs and connects their input/output.
- **Application:** user-space software using OS-provided abstractions.

Linux is technically the kernel; a Linux distribution combines that kernel with user-space tools and applications.

## 5. Practical inspection

```bash
uname -a       # kernel and machine information
whoami         # current effective user
ps -ef         # process listing
free -h        # memory summary
df -h          # filesystem capacity
```

These commands expose different OS views; they do not themselves represent the kernel.

## 6. Check your understanding

1. Why does a Python application use an OS interface instead of directly reading sectors from a disk?
2. What is the difference between an OS and a kernel?
3. When two unrelated applications run, which layer prevents one from freely overwriting the other's memory?

**Scope:** Understand the role and abstractions. You do not need to study scheduler algorithms or memory-management implementation at this stage.

