# PostgreSQL Lessons

## Запуск проекта

```bash
docker compose up -d
```

## Зайти в контейнер из-под psql:

```bash
docker exec -it postgres_lesson psql -U student -d school_db
```

## Остановить проект

```bash
docker-compose down
```
