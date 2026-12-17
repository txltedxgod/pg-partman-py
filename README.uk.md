# pg-partman-py

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/pg-partman-py/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/pg-partman-py/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

CLI-утиліта та планувальник на **Python** і **psycopg** для автоматичного створення щоденних декларативних партицій PostgreSQL (`CREATE TABLE ... PARTITION OF`) та видалення застарілих партицій за політикою зберігання.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
config.example.yaml
pg_partman/ (main.py, manager.py, sql_templates.py)
pyproject.toml
requirements.txt
tests/ (test_partman.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt && pip install -e .
pg-partman --config=config.example.yaml --once
```

### Docker

```bash
docker build -t pg-partman-py .
```

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
