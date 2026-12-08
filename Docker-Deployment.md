# Docker Deployment (PostgreSQL + Redis)

The official Docker image (`ghcr.io/herrcht/herrcht-server`) runs with the `docker` Spring profile active by default. For production environments, we recommend running it alongside **PostgreSQL** (persistent game state) and **Redis** (distributed sessions and rate-limit counters).

* Official PostgreSQL Docker documentation: [hub.docker.com/_/postgres](https://hub.docker.com/_/postgres)
* Official Redis Docker documentation: [hub.docker.com/_/redis](https://hub.docker.com/_/redis)

---

## 1. Host Directory Permissions (`UID 1000 / GID 1000`)

The container executes as a non-root user (`herrcht`, `UID 1000` / `GID 1000`). If you bind-mount a host directory for `HERRCHT_DOCS_DIR` (e.g., `./docs:/app/docs`), create the directory and set ownership **before** starting the stack so the server can generate default `welcome.md`, `motd.md`, and `rules.md` files:

```bash
mkdir -p ./docs
sudo chown -R 1000:1000 ./docs

```

---

## 2. Basic `docker-compose.yml` Example (PostgreSQL + Redis)

```yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: herrcht-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: herrcht
      POSTGRES_USER: herrcht
      POSTGRES_PASSWORD: change_me_in_prod
    volumes:
      - herrcht_pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U herrcht -d herrcht"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    container_name: herrcht-redis
    restart: unless-stopped
    command: ["redis-server", "--requirepass", "change_redis_pass"]
    volumes:
      - herrcht_redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "change_redis_pass", "ping"]
      interval: 5s
      timeout: 5s
      retries: 10

  server:
    image: ghcr.io/herrcht/herrcht-server:latest
    container_name: herrcht-server
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      # Database (PostgreSQL)
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/herrcht
      SPRING_DATASOURCE_USERNAME: herrcht
      SPRING_DATASOURCE_PASSWORD: change_me_in_prod

      # Cache & Session Backend (Redis)
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PORT: 6379
      SPRING_DATA_REDIS_PASSWORD: change_redis_pass
      HERRCHT_SESSION_STORE: redis
      HERRCHT_RATE_LIMIT_STORE: redis

      # Server Identity & Policies
      HERRCHT_SERVER_NAME: "My Herrcht Instance"
      HERRCHT_REGISTRATION_ENABLED: "true"
      HERRCHT_DOCS_DIR: /app/docs
      HERRCHT_CORS_ALLOWED_ORIGINS: [https://herrcht.github.io](https://herrcht.github.io)
      HERRCHT_LINK_HOMEPAGE: ""
      HERRCHT_LINK_TOS: ""
      HERRCHT_LINK_COC: ""

      # Rate Limiting & Proxy Trust
      HERRCHT_RATE_LIMIT_ENABLED: "true"
      HERRCHT_RATE_LIMIT_RPM: 60
      HERRCHT_TRUSTED_PROXIES: "127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"

      # Update Check
      HERRCHT_UPDATE_CHECK_ENABLED: "true"
      HERRCHT_UPDATE_CHECK_URL: [https://herrcht.github.io/herrcht-server/version.json](https://herrcht.github.io/herrcht-server/version.json)
    volumes:
      - ./docs:/app/docs

volumes:
  herrcht_pgdata:
  herrcht_redisdata:

```

Start the services:

```bash
docker compose up -d

```

*(Note: If you prefer not to run Redis, remove the `redis` service and set `HERRCHT_SESSION_STORE=jdbc` and `HERRCHT_RATE_LIMIT_STORE=memory`.)*

---

## 3. Environment Variables Reference

### Database & Redis

| Variable | Default (`docker` profile) | Description |
| --- | --- | --- |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/herrcht` | PostgreSQL JDBC connection URL. |
| `SPRING_DATASOURCE_USERNAME` | `herrcht` | PostgreSQL database username. |
| `SPRING_DATASOURCE_PASSWORD` | `herrcht_secret` | PostgreSQL database password. |
| `SPRING_DATA_REDIS_HOST` | `localhost` | Redis server hostname (used when session or rate-limit store is `redis`). |
| `SPRING_DATA_REDIS_PORT` | `6379` | Redis server TCP port. |
| `SPRING_DATA_REDIS_PASSWORD` | *(empty)* | Redis authentication password (leave empty if Redis has no password). |
| `HERRCHT_SESSION_STORE` | `jdbc` | HTTP session storage backend: `jdbc` (PostgreSQL) or `redis`. |

### Server Identity, Documents & CORS

| Variable | Default (`docker` profile) | Description |
| --- | --- | --- |
| `HERRCHT_SERVER_NAME` | `Herrcht Instance` | Public instance name returned by `/api/v1/status`. |
| `HERRCHT_REGISTRATION_ENABLED` | `true` | Allows (`true`) or blocks (`false`) new player registrations. |
| `HERRCHT_DOCS_DIR` | `./config/docs` (`/app/docs` in compose) | Directory containing `welcome.md`, `motd.md`, and `rules.md`. |
| `HERRCHT_CORS_ALLOWED_ORIGINS` | `https://herrcht.github.io` | Comma-separated list of allowed browser origins. **Never use `*`.** |
| `HERRCHT_LINK_HOMEPAGE` | *(empty)* | External URL to your community website or portal. |
| `HERRCHT_LINK_TOS` | *(empty)* | External URL to your instance's Terms of Service. |
| `HERRCHT_LINK_COC` | *(empty)* | External URL to your instance's Code of Conduct. |

### Rate Limiting, Reverse Proxy & Updates

| Variable | Default (`docker` profile) | Description |
| --- | --- | --- |
| `HERRCHT_RATE_LIMIT_ENABLED` | `true` | Enables (`true`) or disables (`false`) per-IP request rate limiting. |
| `HERRCHT_RATE_LIMIT_STORE` | `memory` | Rate-limit counter backend: `memory` (single-node in-memory) or `redis` (shared across replicas). |
| `HERRCHT_RATE_LIMIT_RPM` | `60` | Maximum allowed requests per minute per client IP. |
| `HERRCHT_TRUSTED_PROXIES` | `127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16` | Comma-separated CIDR ranges of reverse proxies trusted to forward `X-Forwarded-For` client IPs. |
| `HERRCHT_UPDATE_CHECK_ENABLED` | `true` | Enables or disables remote release manifest awareness. |
| `HERRCHT_UPDATE_CHECK_URL` | `https://herrcht.github.io/herrcht-server/version.json` | URL of the release version manifest. |
> **Advanced Gameplay Tuning (`herrcht.game.*`):** Parameters such as world acceleration (`herrcht.game.acceleration`) and starter colony resources/buildings are configured via `application.yml` — see [Standalone `.jar` & `application.yml](Standalone-JAR-Deployment)`.