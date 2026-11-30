# Chat Messenger

[Русская версия](./README.md)

Real-time chat with rooms, message history and authentication.

The project runs with **Docker/Podman Compose** and in **Kubernetes (k3s)**. The working k3s deployment uses manifests from `k3s/` plus `kubectl set image`. The `chart/` directory is a Helm scaffold not yet wired into CI.

## Stack

- **Backend:** Node.js, Express (REST) + Socket.IO (WebSocket), PostgreSQL
- **Redis:** Socket.IO adapter (pub/sub) for multiple backend replicas
- **Frontend:** HTML/CSS/JS, Nginx
- **DB/Cache:** PostgreSQL, Redis
- **CI/CD:** GitHub Actions, self-hosted runner
- **Orchestration:** Kubernetes (k3s), Docker Compose, Podman Compose, Helm (scaffold)

## Structure

```text
.
├── backend/                  # Express + Socket.IO, Dockerfile, test_chat.js
├── frontend/                 # static files + nginx.conf, Dockerfile
├── k3s/                      # working k3s manifests
├── chart/                    # Helm scaffold (not connected to CI)
├── .github/workflows/ci.yml  # lint + smoke + WebSocket tests + deploy
├── docker-compose.yml
├── .env.example
└── PROJECT.md                # original spec
```

## Services

Names come from `docker-compose.yml`.

| Service | Host port | Depends on | Volume |
|---------|-----------|------------|--------|
| `front` | `7890:80` | `back` | — |
| `back` | `4000:4000` | `bd` (healthy) | — |
| `bd` | internal `5432` | — | `postgres_data` |
| `redis` | internal `6379` | — | `rediska` |
| `pgadmin` | `5679:80` | `bd` (healthy) | `pgadmin` |

## Quick start

```bash
cp .env.example .env     # fill in if needed
podman-compose up -d     # or docker-compose up -d
```

Then:

- **Chat:** http://localhost:7890
- **Backend API and WebSocket:** http://localhost:4000 (health — `GET /health`)
- **pgAdmin:** http://localhost:5679

## How it works

- The browser talks to the backend **directly** on port 4000 for both REST and WebSocket. Being on the same docker network is not enough — the port is published to the host.
- Message history is stored in PostgreSQL; the table is created by the application on first start.
- Redis provides pub/sub between Socket.IO replicas (`--scale back=2`).

## CI/CD

Workflow: [`.github/workflows/ci.yml`](./.github/workflows/ci.yml).

| Job | What it does |
|-----|--------------|
| `lint` | yamllint, hadolint, shellcheck, `kubeconform -strict k3s/` |
| `onestage` | compose build/up, `/health` wait, `node test_chat.js`, push images with `latest` and `${GITHUB_SHA::7}` |
| `deploy` | `kubectl set image deployment/back|front ...:${GITHUB_SHA::7}`, `rollout status`, rollback on failure |

GitHub Secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `KUBECONFIG`.

### Rollback

If `rollout status` does not finish within 120 seconds, the job runs `kubectl rollout undo` for the affected deployment and fails:

```bash
kubectl -n chat-messenger rollout undo deployment/back
kubectl -n chat-messenger rollout undo deployment/front
```

## Known pitfalls / TODO

1. **Postgres healthcheck** was fixed to `pg_isready -d ${POSTGRES_DB}`; previously it used `-d ${POSTGRES_PASSWORD}` — invalid.
2. **Redis has no healthcheck**: `back` does not wait for Redis via `condition: service_healthy`. Add a healthcheck and dependency before scaling.
3. **Secrets**: use `k3s/secret.yaml.example`; the real `k3s/secret.yaml` must not be committed.
4. The frontend `nginx.conf` proxies `/api` to `http://localhost:4000`; inside the docker network the backend is reachable as `back:4000`. Check this when adding a reverse proxy.

## Further practice

- Single-entry reverse proxy with nginx, without two exposed ports
- `podman-compose up -d --scale back=2` and verify message delivery through the redis adapter
- Add a Redis healthcheck and `condition: service_healthy`
- Wire the `chart/` Helm chart into the pipeline instead of direct `kubectl set image`

The original spec is in [`PROJECT.md`](./PROJECT.md).
