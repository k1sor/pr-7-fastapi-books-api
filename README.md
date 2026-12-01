# Практическая работа № 8. FastAPI

API для работы с книгами на FastAPI. Данные хранятся в файле `src/fastapiprac/data.json`.

## Запуск

```bash
uv run python src/fastapiprac/main.py
```

Документация после запуска: http://localhost:8000/docs

## Методы

- `GET /books` — получить все книги
- `GET /books/{book_id}` — получить книгу по id
- `POST /books` — добавить книгу
- `PUT /books/{book_id}` — обновить книгу
- `DELETE /books/{book_id}` — удалить книгу
