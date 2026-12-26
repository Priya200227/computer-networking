# 06 - Python Virtual Environments

[← Back to Operating Systems and Linux Repository](https://github.com/Priya200227/computer-networking/tree/main/09-operating-systems-and-linux)

![Activation and interpreter selection flow](../assets/06-python-runtime.svg)

## 1. Why a venv exists

Python projects can require different versions of the same package. Installing every dependency into one global interpreter creates conflicts and makes project reproduction harder.

A virtual environment gives a project its own package-installation location and interpreter entry point. It is dependency isolation, not a virtual computer.

## 2. Create and activate

From the project directory:

```bash
python -m venv .venv
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Then install project dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install fastapi uvicorn
```

Using `python -m pip` ties pip to the interpreter selected by `python`, reducing the chance of installing into a different Python installation.

## 3. Verify which interpreter is active

Linux/macOS:

```bash
which python
python -c "import sys; print(sys.executable)"
python -m pip --version
```

Windows:

```powershell
where.exe python
python -c "import sys; print(sys.executable)"
python -m pip --version
```

The resolved executable should point inside the project's `.venv` directory. An IDE such as VS Code or a notebook kernel may need the venv interpreter selected separately.

## 4. Dependency records

For a simple requirements workflow:

```bash
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

For projects using `pyproject.toml`, declare direct dependencies there and use the project's chosen build/dependency tool. Do not treat `pip freeze` as a perfect dependency strategy for every project: it records the installed environment, including transitive packages.

## 5. Common mistakes

| Symptom | Likely cause | What to check |
|---|---|---|
| `pip install` succeeds but import fails | pip and Python point to different interpreters | `python -m pip --version` |
| IDE cannot import installed package | IDE uses another interpreter | Select `.venv` interpreter |
| Notebook kernel missing | Kernel not registered or IDE points elsewhere | Select interpreter / install `ipykernel` if needed |
| Works only on one machine | Dependencies or Python version not declared | Dependency manifest and Python version |
| `.venv` appears in Git changes | Ignore rule missing | Add `.venv/` to `.gitignore` |

A common `.gitignore` entry:

```gitignore
.venv/
__pycache__/
.env
```

Do not commit the venv directory. Recreate it from dependency declarations.

## 6. Deactivate

```bash
deactivate
```

This restores the shell's prior command-resolution context. The environment directory remains on disk.

## 7. Connection to Docker

A container can already package an OS-level filesystem and Python runtime dependencies. It is common to install packages directly into the container image's Python environment rather than nesting a venv. A venv inside a container is possible, but do it for a reason, not by habit.

