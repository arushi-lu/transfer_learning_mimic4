# Project Setup Guide

## Quick Start (this project)

```powershell
# 1. Clone / open the project folder
cd TransferLearningPark

# 2. Install everything (Python + all packages) in one command
uv sync

# 3. Open the notebook in VS Code and select the .venv kernel
```

That's it. `uv sync` reads `pyproject.toml` and `uv.lock`, creates a `.venv/`, installs the exact Python version and all packages.

---

## How to set up ANY new project from scratch

### Step 1: Initialize
```powershell
cd your-project-folder
uv init --python 3.11    # creates pyproject.toml + .python-version
```

### Step 2: Add dependencies
```powershell
uv add numpy scipy scikit-learn matplotlib tqdm ipykernel
```

For PyTorch with CUDA, add it with the GPU index:
```powershell
uv add torch --index https://download.pytorch.org/whl/cu128
```

Or just edit `pyproject.toml` directly (see this project's file for the pattern).

### Step 3: Install
```powershell
uv sync
```

### Step 4: Use in VS Code notebooks
1. Open your `.ipynb` file
2. Click "Select Kernel" in the top-right
3. Choose "Python Environments" → `.venv (Python 3.11.x)`

---

## Key files explained

| File | Purpose |
|------|---------|
| `pyproject.toml` | Project metadata + dependency list |
| `uv.lock` | Exact locked versions (commit this!) |
| `.python-version` | Which Python version to use |
| `.venv/` | Virtual environment (auto-created, don't commit) |

## Common commands

```powershell
uv add <package>        # Add a new dependency
uv remove <package>     # Remove a dependency
uv sync                 # Install/update everything from lock file
uv run python script.py # Run a script in the project's venv
uv run jupyter lab      # Run Jupyter in the project's venv
```

## Moving to another PC

Just copy the project folder (or clone from git) and run:
```powershell
uv sync
```
It will recreate the exact same environment. No conda export/import, no requirements.txt juggling.

## .gitignore recommendation

```
.venv/
data/
models/
*.pth
```
