# Monument management · Local infrastructure

This repository contains the database and cache configuration for local development. The application code is maintained separately.

| Service | Host port | Persistence | Health check |
| --- | --- | --- | --- |
| PostgreSQL 17 | 5432 | postgres_data | pg_isready |
| Redis 7 | 6379 | redis_data | redis-cli ping |

## Start a development environment

Use Docker Compose on a trusted development machine. The supplied configuration publishes both ports on all interfaces. For local-only access, prefix each port mapping with `127.0.0.1:` and replace the sample database password before the first start. Keep local credentials out of commits.

```sh
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose exec postgres psql -U monument -d monument_management -c 'SELECT 1'
docker compose exec redis redis-cli ping
```

Both services should report healthy. The SQL query returns 1 and Redis returns PONG. Stop the containers with `docker compose down`. Named volumes retain data between runs.
