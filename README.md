# Chat Messenger

[English version](./README.en.md)

Чат в реальном времени с поддержкой комнат, историей сообщений и авторизацией.

Проект запускается через **Docker/Podman Compose** и в **Kubernetes (k3s)**. Рабочий деплой в k3s идёт через манифесты из `k3s/` и `kubectl set image`. Каталог `chart/` — Helm-скаффолд, пока не подключённый к CI.

## Стек

- **Backend:** Node.js, Express (REST) + Socket.IO (WebSocket), PostgreSQL
- **Redis:** адаптер Socket.IO (pub/sub) для нескольких реплик бэкенда
- **Frontend:** HTML/CSS/JS, Nginx
- **БД/Кэш:** PostgreSQL, Redis
- **CI/CD:** GitHub Actions, self-hosted runner
- **Оркестрация:** Kubernetes (k3s), Docker Compose, Podman Compose, Helm (скаффолд)

## Структура

```text
.
├── backend/                  # Express + Socket.IO, Dockerfile, test_chat.js
├── frontend/                 # статика + nginx.conf, Dockerfile
├── k3s/                      # рабочие манифесты для k3s
├── chart/                    # Helm-скаффолд (не подключён к CI)
├── .github/workflows/ci.yml  # lint + smoke + WebSocket-тесты + deploy
├── docker-compose.yml
├── .env.example
└── PROJECT.md                # исходное ТЗ
```

## Состав сервисов

Имена — из `docker-compose.yml`.

| Сервис | Порт хоста | Зависит от | Том |
|--------|------------|------------|-----|
| `front` | `7890:80` | `back` | — |
| `back` | `4000:4000` | `bd` (healthy) | — |
| `bd` | внутренний `5432` | — | `postgres_data` |
| `redis` | внутренний `6379` | — | `rediska` |
| `pgadmin` | `5679:80` | `bd` (healthy) | `pgadmin` |

## Быстрый старт

```bash
cp .env.example .env     # заполни значения, если нужно
podman-compose up -d     # или docker-compose up -d
```

Затем:

- **Чат:** http://localhost:7890
- **Backend API и WebSocket:** http://localhost:4000 (health — `GET /health`)
- **pgAdmin:** http://localhost:5679

## Как работает

- Браузер ходит на backend **напрямую** (порт 4000) — и по REST, и по WebSocket. Одного наличия backend в общей docker-сети недостаточно, порт проброшен на хост.
- История сообщений хранится в PostgreSQL; таблица создаётся кодом при первом старте.
- Redis обеспечивает pub/sub между репликами Socket.IO (`--scale back=2`).

## CI/CD

Workflow: [`.github/workflows/ci.yml`](./.github/workflows/ci.yml).

| Job | Что делает |
|-----|------------|
| `lint` | yamllint, hadolint, shellcheck, `kubeconform -strict k3s/` |
| `onestage` | compose build/up, ожидание `/health`, `node test_chat.js`, push образов с `latest` и `${GITHUB_SHA::7}` |
| `deploy` | `kubectl set image deployment/back|front ...:${GITHUB_SHA::7}`, `rollout status`, откат при ошибке |

GitHub Secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `KUBECONFIG`.

### Откат

Если `rollout status` не завершился за 120 секунд, job выполняет `kubectl rollout undo` для соответствующего deployment и падает:

```bash
kubectl -n chat-messenger rollout undo deployment/back
kubectl -n chat-messenger rollout undo deployment/front
```

## Известные ловушки / TODO

1. **Healthcheck Postgres** исправлен на `pg_isready -d ${POSTGRES_DB}`; раньше использовался `-d ${POSTGRES_PASSWORD}` — невалидно.
2. **Redis без healthcheck**: `back` не ждёт готовности Redis через `condition: service_healthy`. Перед scale-запуском добавь healthcheck и зависимость.
3. **Секреты**: используй `k3s/secret.yaml.example`; реальный `k3s/secret.yaml` не должен попадать в git.
4. `nginx.conf` в `frontend` проксирует `/api` на `http://localhost:4000` — внутри docker-сети backend доступен как `back:4000`. Проверь при использовании reverse-proxy.

## Задания для дальнейшей практики

- Reverse proxy: единый вход через nginx, без двух наружных портов
- `podman-compose up -d --scale back=2` + проверка доставки сообщений через redis-adapter
- Добавить healthcheck для Redis и `condition: service_healthy`
- Подключить Helm-чарт `chart/` к пайплайну вместо прямого `kubectl set image`

Подробное техническое задание — в [`PROJECT.md`](./PROJECT.md).
