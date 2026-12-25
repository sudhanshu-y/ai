# AI Learning

AI learning notes, notebooks and experiments.

## Modules

| Folder | What |
|---|---|
| [python/](python/README.md) | Python: basics to advanced |

New topics (agents, LangChain, LangGraph, ...) get their own folder with its own `README.md`.

## Setup

Needs Python 3.10+ (macOS's built-in 3.9 is too old).

```bash
python3 -m venv .venv            # once, in the repo root
.venv/bin/pip install ipykernel pytest
code --install-extension ms-toolsai.jupyter
```

Open a notebook in VS Code → **Select Kernel** → `.venv` → **Run All**.
