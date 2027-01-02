# Installation and runtime prerequisites

## Core Python environment

The README requires Python 3.11+ and states that project installation includes:

- `h3`
- `duckdb`
- `matplotlib`
- `numpy`
- `pandas`

Install the project in an isolated environment from the repository root:

Linux/macOS:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
python examples/01-indexing/run.py
python examples/02-aggregation/run.py
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
python examples/01-indexing/run.py
python examples/02-aggregation/run.py
```

## DuckDB H3 extension

Pattern 05 loads the DuckDB H3 community extension at runtime. That operation requires a compatible DuckDB build and network access unless the matching extension binary is already available locally. Review extension provenance and version compatibility before running it; do not assume a successful Python package install implies the extension can load offline.

Use only synthetic fixtures for initial validation. Do not write outputs into shared datasets.

**Status: project package installation and two local example commands documented; extension-backed DuckDB integration requires separate validation.**
