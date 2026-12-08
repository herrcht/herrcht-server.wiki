# Standalone `.jar` Deployment & `application.yml`

Running the standalone `.jar` directly is ideal for local development or bare-metal/VPS deployments without Docker.

* **Official PostgreSQL Documentation:** [postgresql.org/docs](https://www.postgresql.org/docs/)
* **Official Redis Documentation:** [redis.io/docs](https://redis.io/docs/)

---

## 1. Prerequisites & Default Profile Behavior

1. Install **Java 25 (JRE or JDK)**.
2. Download `herrcht-server-<version>.jar` from the [Releases](https://github.com/herrcht/herrcht-server/releases) page.
3. **Default Profile (`dev`):** When started without setting `SPRING_PROFILES_ACTIVE`, the `.jar` defaults to the `dev` profile:
   - Uses an embedded file-based **H2** database at `./.data/herrcht_dev`.
   - Enables the H2 web console at `/h2-console`.
   - Allows CORS from `http://localhost:*` and `http://127.0.0.1:*`.

To run a quick local test with H2:
```bash
java -jar herrcht-server-0.2.0.jar

```

---

## 2. Production Configuration via `application.yml`

For production or public instances, place an `application.yml` file in the **exact same directory** as the `.jar` file (Spring Boot loads `./application.yml` automatically and overrides embedded defaults):

```yaml
spring:
  application:
    name: herrcht
  profiles:
    active: docker # Switches to PostgreSQL mode and disables the H2 console
  datasource:
    url: jdbc:postgresql://localhost:5432/herrcht
    username: herrcht
    password: change_me_in_prod
    driver-class-name: org.postgresql.Driver
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
  liquibase:
    change-log: classpath:db/changelog/db.changelog-master.yaml
  data:
    redis:
      host: localhost
      port: 6379
      password: ""
      repositories:
        enabled: false

server:
  port: 8080

herrcht:
  update-check:
    enabled: true
    manifest-url: https://herrcht.github.io/herrcht-server/version.json
  session:
    store: jdbc # Use "jdbc" (PostgreSQL/H2) or "redis"
  cors:
    allowed-origins:
      - "https://herrcht.github.io"
  server:
    name: "My Herrcht Realm"
    registration-enabled: true
    docs-dir: "./config/docs"
    links:
      homepage-url: ""
      terms-of-service-url: ""
      code-of-conduct-url: ""
    rate-limit:
      enabled: true
      store: memory # Use "memory" or "redis"
      requests-per-minute: 60
      trusted-proxies: "127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"
  game:
    acceleration: 1.0 # Supported pace multipliers: 0.5, 1.0, 2.0, or 3.0
    starter:
      credits: 500
      food: 300
      water: 300
      construction-materials: 400
      minerals: 250
      population: 100
      buildings:
        - ADMINISTRATIVE_CENTER
        - HOUSING
        - POWER_PLANT
        - WATER_TREATMENT_PLANT
        - HYDROPONIC_FARM
        - MINING_COMPLEX
        - MATERIAL_FACTORY

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus

```

Run the server:

```bash
java -jar herrcht-server-0.2.0.jar

```

> **Note:** On first boot, `welcome.md`, `motd.md`, and `rules.md` are automatically created inside `./config/docs` (or the directory configured in `herrcht.server.docs-dir`).

---

## 3. Gameplay & Actuator Properties Reference (`application.yml`)

In addition to all [environment variables listed in the Docker guide](Docker-Deployment#environment-variables-reference), `application.yml` lets administrators customize initial world balance:

| YAML Property | Default | Description |
| --- | --- | --- |
| `herrcht.game.acceleration` | `1.0` | Global simulation speed multiplier (`0.5`, `1.0`, `2.0`, or `3.0`). Affects resource production, consumption, population growth, and build times. |
| `herrcht.game.starter.credits` | `500` | Initial credits granted to newly registered civilizations. |
| `herrcht.game.starter.food` | `300` | Initial `FOOD` stock on a player's capital planet. |
| `herrcht.game.starter.water` | `300` | Initial `WATER` stock on a player's capital planet. |
| `herrcht.game.starter.construction-materials` | `400` | Initial `CONSTRUCTION_MATERIALS` stock on a player's capital planet. |
| `herrcht.game.starter.minerals` | `250` | Initial `MINERALS` stock on a player's capital planet. |
| `herrcht.game.starter.population` | `100` | Initial population on a player's capital planet. |
| `herrcht.game.starter.buildings` | *(7 core buildings)* | List of `BuildingType` structures initialized at Level 1 on new capital planets. |
| `management.endpoints.web.exposure.include` | `health,info,prometheus` | Exposed Spring Boot Actuator endpoints for health checks and Prometheus metrics scraping. |