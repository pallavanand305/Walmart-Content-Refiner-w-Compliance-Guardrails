# Walmart Content Refiner w/ Compliance Guardrails

A Python project for refining content with compliance/guardrail checks (repository includes source, tests, and a Streamlit-related component).

## What it does

- Contains application/source code under `src/` and tests under `tests/`.
- Includes a `streamlit_app/` directory for a UI/frontend layer.
- Includes configuration and policy-related files (`guardrails.yaml`, `config/`, `data/`).

The repository is structured for content transformation/refinement workflows with guardrail rules; see `src/` and `streamlit_app/` for the exact entry points.

## Tech stack

- Python
- Streamlit (app folder present)
- Pytest / tooling configs (`pytest.ini`, `pyproject.toml`)

## Project layout

- `src/` – core application logic
- `streamlit_app/` – Streamlit app/UI
- `tests/` – tests
- `config/` – configuration
- `data/` – data/assets
- `guardrails.yaml` – guardrail rules/config

## Setup

### Prerequisites

- Python 3.x

### Install

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Run

If using the Streamlit app, run the app file inside `streamlit_app/` (check the folder for the exact entry script), for example:

```bash
streamlit run streamlit_app/app.py
```

## Usage example

Open the local Streamlit URL shown in the terminal and use the UI to submit content for refinement/checking.

## Tests

```bash
pytest
```
