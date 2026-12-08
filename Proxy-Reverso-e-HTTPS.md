# Proxy Reverso & HTTPS (Nginx, Traefik, Caddy)

Instâncias públicas do `herrcht-server` **devem** ser servidas via **HTTPS** para que o `herrcht-client` se conecte com segurança e para que o servidor possa ser listado no `herrcht-metaserver`.

Como o `herrcht-server` aplica limite de requisições por IP (`HERRCHT_RATE_LIMIT_RPM`), o proxy reverso precisa encaminhar o IP real do jogador através do cabeçalho `X-Forwarded-For`, e a faixa de rede do proxy deve constar em `HERRCHT_TRUSTED_PROXIES` (por padrão, loopback e redes privadas RFC 1918 `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` já são confiáveis).

---

## Opção 1: Nginx + Certbot (Let's Encrypt)

Ideal para servidores dedicados ou VPS executando o `herrcht-server` localmente em `127.0.0.1:8080`.

### 1. Instalar Nginx e Certbot (Debian / Ubuntu)
```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx

```

### 2. Configurar o Virtual Host (`/etc/nginx/sites-available/herrcht`)

Substitua `play.seu-dominio.example` pelo domínio apontando para o IP público do servidor:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name play.seu-dominio.example;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 60s;
        proxy_connect_timeout 10s;
    }
}

```

Ative a configuração e recarregue o Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/herrcht /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

```

### 3. Habilitar HTTPS com Certbot (Let's Encrypt)

Execute o Certbot para emitir gratuitamente o certificado TLS, configurar a porta `443` (HTTPS) e agendar a renovação automática:

```bash
sudo certbot --nginx -d play.seu-dominio.example

```

Teste a renovação automática do certificado:

```bash
sudo certbot renew --dry-run

```

---

## Opção 2: Traefik (Labels Docker + Let's Encrypt)

Ideal para ambientes baseados em Docker onde o Traefik gerencia o certificado TLS automaticamente via labels dos contêineres.

### 1. Criar a Rede Externa do Proxy

```bash
docker network create proxy

```

### 2. `docker-compose.yml` com Traefik e `herrcht-server`

```yaml
services:
  traefik:
    image: traefik:v3.3
    container_name: traefik
    restart: unless-stopped
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.web.http.redirections.entryPoint.to=websecure"
      - "--entrypoints.web.http.redirections.entryPoint.scheme=https"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.tlschallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.email=admin@seu-dominio.example"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik_letsencrypt:/letsencrypt
    networks:
      - proxy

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
    networks:
      - internal

  server:
    image: ghcr.io/herrcht/herrcht-server:latest
    container_name: herrcht-server
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/herrcht
      SPRING_DATASOURCE_USERNAME: herrcht
      SPRING_DATASOURCE_PASSWORD: change_me_in_prod
      HERRCHT_SERVER_NAME: "Minha Instância Herrcht"
      HERRCHT_CORS_ALLOWED_ORIGINS: https://herrcht.github.io
      HERRCHT_DOCS_DIR: /app/docs
    volumes:
      - ./docs:/app/docs
    labels:
      - "traefik.enable=true"
      - "traefik.docker.network=proxy"
      - "traefik.http.routers.herrcht.rule=Host(`play.seu-dominio.example`)"
      - "traefik.http.routers.herrcht.entrypoints=websecure"
      - "traefik.http.routers.herrcht.tls.certresolver=letsencrypt"
      - "traefik.http.services.herrcht.loadbalancer.server.port=8080"
    networks:
      - internal
      - proxy

volumes:
  traefik_letsencrypt:
  herrcht_pgdata:

networks:
  internal:
  proxy:
    external: true

```

*(Nota: Quando roteado pelo Traefik na rede Docker `proxy`, o serviço `server` não precisa expor `ports: ["8080:8080"]` diretamente no host.)*

---

## Opção 3: Caddy (HTTPS Automático sem Configuração Extra)

O Caddy emite e renova certificados Let's Encrypt automaticamente com configuração mínima e já repassa os cabeçalhos `X-Forwarded-For` e `X-Forwarded-Proto` por padrão.

### 1. Instalar o Caddy (Debian / Ubuntu)

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy

```

### 2. Configurar `/etc/caddy/Caddyfile`

```caddyfile
play.seu-dominio.example {
    reverse_proxy 127.0.0.1:8080
}

```

Recarregue o Caddy:

```bash
sudo systemctl reload caddy

```

---

## Checklist de Segurança e Firewall

1. **Bloquear Acesso Direto à Porta `8080`:** Se estiver rodando Nginx ou Caddy na mesma máquina, vincule o `herrcht-server` apenas à interface local `127.0.0.1:8080` (`ports: ["127.0.0.1:8080:8080"]` no Docker Compose ou `server.address=127.0.0.1` no `application.yml`). Isso impede que clientes contornem o proxy reverso e falsifiquem cabeçalhos `X-Forwarded-For`.
2. **Conferir `HERRCHT_TRUSTED_PROXIES`:** Caso seu proxy reverso opere em um IP externo fora das faixas `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12` ou `192.168.0.0/16`, adicione o CIDR correspondente em `HERRCHT_TRUSTED_PROXIES`.
3. **Validar o Endpoint:** Teste com `curl -i https://play.seu-dominio.example/api/v1/status` para garantir resposta `HTTP/2 200` com certificado TLS válido antes de submeter a instância ao `herrcht-metaserver`.