# 07 - Linux Process Execution: Shell, fork and exec

[← Back to Operating Systems and Linux Repository](https://github.com/Priya200227/computer-networking/tree/main/09-operating-systems-and-linux)

![Process creation and execution lifecycle](../assets/07-linux-process-lifecycle.svg)

## 1. From a command to a process

When you type:

```bash
python app.py
```

the shell parses the command, resolves the executable using `PATH` (unless a path is supplied), prepares arguments and environment, and starts the program. The shell may use optimized paths in some cases, but the Unix/Linux process model is commonly taught through `fork()` followed by `exec()`.

## 2. `fork()` and `exec()` have different jobs

- `fork()` creates a child process. The child begins as a logical copy of the calling process, with a new process ID. Modern systems commonly use copy-on-write so memory pages are not eagerly duplicated.
- `execve()` replaces the current process image with a new program. It does not create another process and does not change the PID.
- `wait()` / `waitpid()` lets a parent collect a terminated child's status.
- `exit()` terminates a process and makes its status available to the parent.

Do not say “exec creates a process.” The usual pattern is that the process is created first, then its program image is replaced.

## 3. Arguments and environment

At program start, the new program receives:
- `argv`: command-line arguments.
- `envp`: environment strings (such as `PATH` or `APP_ENV`).
- Initial process state established by the OS/runtime.

Example:

```bash
APP_ENV=development python app.py --port 8000
```

The shell arranges for the child program to receive the environment variable and command-line arguments.

## 4. Observe process relationships

```bash
ps -o pid,ppid,stat,comm -p $$
pstree -p
sleep 60 &
jobs
ps -ef | grep '[s]leep'
```

- PID identifies a process.
- PPID identifies its parent process.
- `&` starts a command asynchronously in the shell.
- `pstree` shows parent/child relationships when installed.

## 5. Zombie and orphan - only the operational distinction

A child that exits while its parent has not yet collected its termination status can remain as a **zombie**: it has terminated, but a small process-table entry remains until reaped. An **orphan** is a still-running process whose parent has exited; it is adopted/re-parented by an appropriate system process (details depend on init/subreaper configuration).

For this learning phase, know how to identify the terms; do not dive into kernel process-table internals.

## 6. Why this matters for backend and data engineering

- Process managers launch and supervise services.
- A web server may use worker processes.
- Python's `subprocess` module starts external programs.
- Data pipelines often launch commands and wait for exit codes.
- Containers are usually launched as isolated processes with a configured command/entrypoint.

Python example:

```python
import subprocess

result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True,
    check=True,
)
print(result.stdout or result.stderr)
```

## 7. Check your understanding

1. Which operation creates the child process?
2. Which operation replaces a process's program image?
3. Does `execve()` change the process ID?
4. Why does a parent call `wait()`?

