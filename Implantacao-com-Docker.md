# Implantação com Docker (PostgreSQL + Redis)

A imagem Docker oficial (`ghcr.io/herrcht/herrcht-server`) executa por padrão com o perfil Spring `docker` ativo. Para ambientes de produção, recomendamos executá-la em conjunto com **PostgreSQL** (persistência do estado do jogo) e **Redis** (armazenamento distribuído de sessões e contadores de *rate limit*).

* Documentação oficial do PostgreSQL no Docker: [hub.docker.com/_/postgres](https://hub.docker.com/_/postgres)
* Documentação oficial do Redis no Docker: [hub.docker.com/_/redis](https://hub.docker.com/_/redis)

---

## 1. Permissões de Diretório no Host (`UID 1000 / GID 1000`)

O contêiner executa como usuário não-root (`herrcht`, `UID 1000` / `GID 1000`). Caso você mapeie um diretório local do host para `HERRCHT_DOCS_DIR` (ex.: `./docs:/app/docs`), crie a pasta e ajuste o proprietário **antes** de subir os contêineres para que o servidor consiga gerar automaticamente os arquivos `welcome.md`, `motd.md` e `rules.md`:

```bash
mkdir -p ./docs
sudo chown -R 1000:1000 ./docs

```

---

## 2. Exemplo Básico de `docker-compose.yml` (PostgreSQL + Redis)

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
      # Banco de Dados (PostgreSQL)
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/herrcht
      SPRING_DATASOURCE_USERNAME: herrcht
      SPRING_DATASOURCE_PASSWORD: change_me_in_prod

      # Cache, Sessões e Rate Limit (Redis)
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PORT: 6379
      SPRING_DATA_REDIS_PASSWORD: change_redis_pass
      HERRCHT_SESSION_STORE: redis
      HERRCHT_RATE_LIMIT_STORE: redis

      # Identidade e Políticas da Instância
      HERRCHT_SERVER_NAME: "Minha Instância Herrcht"
      HERRCHT_REGISTRATION_ENABLED: "true"
      HERRCHT_DOCS_DIR: /app/docs
      HERRCHT_CORS_ALLOWED_ORIGINS: [https://herrcht.github.io](https://herrcht.github.io)
      HERRCHT_LINK_HOMEPAGE: ""
      HERRCHT_LINK_TOS: ""
      HERRCHT_LINK_COC: ""

      # Rate Limiting e Proxies Confiáveis
      HERRCHT_RATE_LIMIT_ENABLED: "true"
      HERRCHT_RATE_LIMIT_RPM: 60
      HERRCHT_TRUSTED_PROXIES: "127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"

      # Verificação de Atualizações
      HERRCHT_UPDATE_CHECK_ENABLED: "true"
      HERRCHT_UPDATE_CHECK_URL: [https://herrcht.github.io/herrcht-server/version.json](https://herrcht.github.io/herrcht-server/version.json)
    volumes:
      - ./docs:/app/docs

volumes:
  herrcht_pgdata:
  herrcht_redisdata:

```

Inicie os serviços:

```bash
docker compose up -d

```

*(Nota: Caso prefira não subir o Redis, remova o serviço `redis` e configure `HERRCHT_SESSION_STORE=jdbc` e `HERRCHT_RATE_LIMIT_STORE=memory`.)*

---

## 3. Referência de Variáveis de Ambiente

### Banco de Dados e Redis

| Variável | Padrão (perfil `docker`) | Descrição |
| --- | --- | --- |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/herrcht` | URL de conexão JDBC do PostgreSQL. |
| `SPRING_DATASOURCE_USERNAME` | `herrcht` | Usuário do banco PostgreSQL. |
| `SPRING_DATASOURCE_PASSWORD` | `herrcht_secret` | Senha do banco PostgreSQL. |
| `SPRING_DATA_REDIS_HOST` | `localhost` | Endereço do servidor Redis (usado quando sessão ou *rate limit* usa `redis`). |
| `SPRING_DATA_REDIS_PORT` | `6379` | Porta TCP do Redis. |
| `SPRING_DATA_REDIS_PASSWORD` | *(vazio)* | Senha de autenticação do Redis (deixe vazio se não houver senha). |
| `HERRCHT_SESSION_STORE` | `jdbc` | Backend de armazenamento de sessões HTTP: `jdbc` (PostgreSQL) ou `redis`. |

### Identidade do Servidor, Documentos e CORS

| Variável | Padrão (perfil `docker`) | Descrição |
| --- | --- | --- |
| `HERRCHT_SERVER_NAME` | `Herrcht Instance` | Nome público da instância retornado em `/api/v1/status`. |
| `HERRCHT_REGISTRATION_ENABLED` | `true` | Habilita (`true`) ou bloqueia (`false`) o registro de novas contas. |
| `HERRCHT_DOCS_DIR` | `./config/docs` (`/app/docs` no compose) | Diretório contendo os arquivos `welcome.md`, `motd.md` e `rules.md`. |
| `HERRCHT_CORS_ALLOWED_ORIGINS` | `https://herrcht.github.io` | Lista separada por vírgula de origens web autorizadas. **Nunca use `*`.** |
| `HERRCHT_LINK_HOMEPAGE` | *(vazio)* | URL externa do site ou portal da comunidade. |
| `HERRCHT_LINK_TOS` | *(vazio)* | URL externa dos Termos de Serviço da instância. |
| `HERRCHT_LINK_COC` | *(vazio)* | URL externa do Código de Conduta da instância. |

### Rate Limiting, Proxy Reverso e Atualizações

| Variável | Padrão (perfil `docker`) | Descrição |
| --- | --- | --- |
| `HERRCHT_RATE_LIMIT_ENABLED` | `true` | Ativa (`true`) ou desativa (`false`) o limite de requisições por IP. |
| `HERRCHT_RATE_LIMIT_STORE` | `memory` | Backend dos contadores de *rate limit*: `memory` (em memória) ou `redis` (compartilhado entre réplicas). |
| `HERRCHT_RATE_LIMIT_RPM` | `60` | Máximo de requisições por minuto permitidas por IP de cliente. |
| `HERRCHT_TRUSTED_PROXIES` | `127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16` | Faixas CIDR (separadas por vírgula) de proxies reversos confiáveis para encaminhar o cabeçalho `X-Forwarded-For`. |
| `HERRCHT_UPDATE_CHECK_ENABLED` | `true` | Habilita ou desativa a verificação remota de manifesto de versão. |
| `HERRCHT_UPDATE_CHECK_URL` | `https://herrcht.github.io/herrcht-server/version.json` | URL do manifesto de versão do servidor. |

> **Ajustes Avançados de Jogo (`herrcht.game.*`):** Parâmetros como aceleração do mundo (`herrcht.game.acceleration`) e recursos/construções iniciais da colônia são configurados via `application.yml` — consulte [Execução Standalone `.jar` & `application.yml`](Implantacao-Standalone-JAR)`.