# 04 - Environment Variables

[← Back to Operating Systems and Linux Repository](https://github.com/Priya200227/computer-networking/tree/main/09-operating-systems-and-linux)

![Environment inheritance across process creation](../assets/04-environment-variables.svg)

## 1. What they are

An environment is a process-associated collection of string key/value pairs. Environment variables are a common way to provide configuration to a program at startup without hard-coding environment-specific values in source code.

Examples:
- `PATH`: where a shell searches for executable commands.
- `HOME`: a user's home directory on many Unix-like systems.
- `PYTHONPATH`: additional Python module search locations.
- `DATABASE_URL`: an application-defined configuration value.
- `APP_ENV`: an application-defined deployment/environment label.

Names and conventions are not all standardized; many are application or platform conventions.

## 2. Process inheritance is the important detail

When a process starts another process, the child normally receives an environment supplied by its parent. On POSIX systems, `execve` receives an explicit environment array. Shells typically pass their exported variables.

This is not a live shared dictionary:
- If a parent changes its environment after launching a child, that does not automatically change the child's already-created environment.
- A child modifying its own environment does not modify the parent.
- A process manager, shell, container runtime or orchestration system can provide a different environment when starting a process.

## 3. Inspect and set values

Linux/macOS shell:

```bash
echo "$PATH"
export APP_ENV=development
export DATABASE_URL="postgresql://localhost:5432/app"
env
```

PowerShell:

```powershell
$env:APP_ENV = "development"
$env:PATH
```

Python:

```python
import os

app_env = os.getenv("APP_ENV", "development")
database_url = os.environ.get("DATABASE_URL")

if database_url is None:
    raise RuntimeError("DATABASE_URL is required")
```

## 4. Configuration vs secrets

Environment variables are convenient, but they are not automatically a secure secret vault. Values may be exposed through process inspection, diagnostics, crash reports, logs or deployment tooling, depending on platform and permissions.

Good practice:
- Never commit credentials, API keys or production `.env` files.
- Validate required settings at startup.
- Avoid printing secrets in logs.
- For production, use your platform's secret-management facilities where appropriate.
- Keep a `.env.example` with placeholder values, not real secrets.

## 5. Connection to virtual environments and Docker

- Activating a Python virtual environment modifies the current shell's environment (notably `PATH` and often `VIRTUAL_ENV`).
- Docker can inject environment variables into a container process.
- A systemd service can define environment values for the service process.
- None of these make environment variables a global machine-wide live state.

## 6. Existing notes

Your Python-specific detailed home is [`python-learning/12_environment_variables_&_secrets`](https://github.com/Priya200227/python-learning/tree/main/12_environment_variables_&_secrets). Keep language/API examples there; use this page for the OS process-inheritance model.
