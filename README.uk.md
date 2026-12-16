# pg-partman-py

[English](README.md) · [Українська](README.uk.md)

CLI-утиліта та планувальник на **Python** і **psycopg** для автоматичного створення щоденних декларативних партицій PostgreSQL (`CREATE TABLE ... PARTITION OF`) та видалення застарілих партицій за політикою зберігання.

---

## Швидкий старт

```bash
pip install -r requirements.txt
pip install -e .
pg-partman --config=config.example.yaml --once
```

### Docker

```bash
docker build -t pg-partman-py .
docker run --rm -v $(pwd)/config.example.yaml:/etc/pg-partman/config.yaml pg-partman-py
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
