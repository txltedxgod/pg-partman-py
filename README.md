# pg-partman-py

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/pg-partman-py/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/pg-partman-py/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

graph LR

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
config.example.yaml
pg_partman/ (main.py, manager.py, sql_templates.py)
pyproject.toml
requirements.txt
tests/ (test_partman.py)
```

## Quick start

```bash
pip install -r requirements.txt && pip install -e .
pg-partman --config=config.example.yaml --once
```

### Docker

```bash
docker build -t pg-partman-py .
```

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
