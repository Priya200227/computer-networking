# Phase 1 — Operating Systems and Linux

A practical systems-foundation module for understanding how applications execute, receive configuration, and use machine resources. The aim is conceptual fluency for Python, APIs, data engineering and Docker—not kernel development.

## Learning sequence

| Order | Concept | Why it matters |
|---|---|---|
| 01 | [Operating system](01-operating-system/README.md) | Understand the layer that coordinates software and hardware. |
| 02 | [Kernel and user space](02-kernel-and-user-space/README.md) | Understand privilege boundaries and system calls. |
| 03 | [Process and thread](03-processes-and-threads/README.md) | Understand execution, concurrency, isolation and resource sharing. |
| 04 | [Environment variables](04-environment-variables/README.md) | Understand runtime configuration and process inheritance. |
| 05 | [Virtual machine vs container vs Python venv](05-isolation-vm-container-venv/README.md) | Distinguish hardware virtualization, OS-level isolation and dependency isolation. |
| 06 | [Python virtual environments](06-python-virtual-environments/README.md) | Understand interpreter selection, package isolation and activation. |
| 07 | [Linux process execution](07-linux-process-execution/README.md) | Connect shell commands to process creation and program execution. |

## The mental model

Applications run as processes. A process executes one or more threads in its own virtual address space. User-space code requests privileged services through system calls. The kernel schedules execution and mediates memory, files, devices and networking. The shell and service manager provide the environment and arguments used when a process starts.

## Scope boundary

This phase does **not** require deep study of CPU scheduling algorithms, page-replacement algorithms, kernel modules, device-driver development, hypervisor internals, cgroups internals or namespace implementation. Learn what these mechanisms accomplish and revisit implementation details only when a project requires them.

## Related repositories — keep concepts in the right place

- [python-learning](https://github.com/Priya200227/python-learning): your existing `12_environment_variables_&_secrets` section should remain the detailed Python-focused home for environment variables. Add a link from this OS module rather than copying that section.
- [docker](https://github.com/Priya200227/docker): keep Docker/container implementation, images, networking and volumes there. This OS module only explains the distinction between containers and VMs.
- [computer-networking](https://github.com/Priya200227/computer-networking): keep networking concepts there. OS networking internals are out of scope here.
- [api-and-backend-development](https://github.com/Priya200227/api-and-backend-development): do not put general OS notes inside the API/FastAPI learning sequence.

## Diagrams

All diagrams are in `assets/` and are linked from the topic READMEs. They are authored SVGs and can be viewed directly in GitHub.

## Study method

For each topic, explain it aloud, inspect the diagram, then run the small Linux/Python command examples where provided. Do not memorize lists without being able to trace what happens when a Python API starts, reads a configuration variable, creates a thread, or runs inside a container.

