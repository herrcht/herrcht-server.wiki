# Reverse Proxy & HTTPS (Nginx, Traefik, Caddy)

Public `herrcht-server` instances **must** be served over **HTTPS** so that `herrcht-client` can connect securely and list the server in `herrcht-metaserver`.

Because `herrcht-server` enforces per-IP rate limiting (`HERRCHT_RATE_LIMIT_RPM`), your reverse proxy must forward the real client IP via `X-Forwarded-For`, and its internal IP/subnet must be included in `HERRCHT_TRUSTED_PROXIES` (by default, loopback and private RFC 1918 networks `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` are already trusted).

---

## Option 1: Nginx + Certbot (Let's Encrypt)

Ideal for bare-metal or VPS servers running `herrcht-server` on `127.0.0.1:8080`.

### 1. Install Nginx & Certbot (Debian / Ubuntu)
```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx

```

### 2. Configure Nginx Site (`/etc/nginx/sites-available/herrcht`)

Replace `play.your-domain.example` with your actual domain pointing to the server's public IP:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name play.your-domain.example;

    location / {
        proxy_pass [http://127.0.0.1:8080](http://127.0.0.1:8080);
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

Enable the site and reload Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/herrcht /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

```

### 3. Enable HTTPS with Certbot (Let's Encrypt)

Run Certbot to automatically issue a free TLS certificate, configure HTTPS (port `443`), and set up automatic renewal:

```bash
sudo certbot --nginx -d play.your-domain.example

```

Verify automatic certificate renewal:

```bash
sudo certbot renew --dry-run

```

---

## Option 2: Traefik (Docker Labels + Let's Encrypt)

Ideal for Docker-native deployments where Traefik terminates TLS automatically via Docker labels.

### 1. Create External Proxy Network

```bash
docker network create proxy

```

### 2. `docker-compose.yml` with Traefik & `herrcht-server`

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
      - "--certificatesresolvers.letsencrypt.acme.email=admin@your-domain.example"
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
      HERRCHT_SERVER_NAME: "My Herrcht Instance"
      HERRCHT_CORS_ALLOWED_ORIGINS: [https://herrcht.github.io](https://herrcht.github.io)
      HERRCHT_DOCS_DIR: /app/docs
    volumes:
      - ./docs:/app/docs
    labels:
      - "traefik.enable=true"
      - "traefik.docker.network=proxy"
      - "traefik.http.routers.herrcht.rule=Host(`play.your-domain.example`)"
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

*(Note: Notice that `server` does not need `ports: ["8080:8080"]` exposed on the host when routed through Traefik on the `proxy` Docker network.)*

---

## Option 3: Caddy (Zero-Config Automatic HTTPS)

Caddy automatically obtains and renews Let's Encrypt certificates with minimal configuration and sets `X-Forwarded-For` and `X-Forwarded-Proto` out of the box.

### 1. Install Caddy (Debian / Ubuntu)

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy

```

### 2. Configure `/etc/caddy/Caddyfile`

```caddyfile
play.your-domain.example {
    reverse_proxy 127.0.0.1:8080
}

```

Reload Caddy:

```bash
sudo systemctl reload caddy

```

---

## Security & Firewall Checklist

1. **Block Direct Access to Port `8080`:** If running Nginx or Caddy on the same host, bind `herrcht-server` to `127.0.0.1:8080` (e.g., `ports: ["127.0.0.1:8080:8080"]` in Docker Compose or `server.address=127.0.0.1` in `application.yml`) so attackers cannot bypass your reverse proxy and spoof `X-Forwarded-For` headers.
2. **Verify `HERRCHT_TRUSTED_PROXIES`:** If your reverse proxy runs on a custom external IP outside `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16`, add its CIDR explicitly to `HERRCHT_TRUSTED_PROXIES`.
3. **Test Your Endpoint:** Confirm that `curl -i https://play.your-domain.example/api/v1/status` returns `HTTP/2 200` with valid TLS before submitting your instance to `herrcht-metaserver`.