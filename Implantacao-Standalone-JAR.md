# Execução Standalone `.jar` & `application.yml`

A execução direta do `.jar` standalone é ideal para desenvolvimento local ou implantação em VPS/servidor dedicado sem Docker.

* **Documentação oficial do PostgreSQL:** [postgresql.org/docs](https://www.postgresql.org/docs/)
* **Documentação oficial do Redis:** [redis.io/docs](https://redis.io/docs/)

---

## 1. Pré-requisitos e Comportamento do Perfil Padrão

1. Instale o **Java 25 (JRE ou JDK)**.
2. Baixe o arquivo `herrcht-server-<versao>.jar` na página de [Releases](https://github.com/herrcht/herrcht-server/releases).
3. **Perfil Padrão (`dev`):** Quando executado sem definir `SPRING_PROFILES_ACTIVE`, o `.jar` inicia no perfil `dev`:
   - Utiliza um banco de dados **H2** embarcado em arquivo (`./.data/herrcht_dev`).
   - Habilita o console web do H2 em `/h2-console`.
   - Libera CORS para `http://localhost:*` e `http://127.0.0.1:*`.

Para iniciar um teste local rápido com H2:
```bash
java -jar herrcht-server-0.2.0.jar

```

---

## 2. Configuração de Produção via `application.yml`

Para instâncias de produção ou servidores públicos, crie um arquivo `application.yml` no **mesmo diretório** do `.jar` (o Spring Boot carrega `./application.yml` automaticamente e sobrescreve os valores padrão embutidos):

```yaml
spring:
  application:
    name: herrcht
  profiles:
    active: docker # Ativa o modo PostgreSQL e desabilita o console H2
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
    manifest-url: [https://herrcht.github.io/herrcht-server/version.json](https://herrcht.github.io/herrcht-server/version.json)
  session:
    store: jdbc # Use "jdbc" (PostgreSQL/H2) ou "redis"
  cors:
    allowed-origins:
      - "[https://herrcht.github.io](https://herrcht.github.io)"
  server:
    name: "Minha Instância Herrcht"
    registration-enabled: true
    docs-dir: "./config/docs"
    links:
      homepage-url: ""
      terms-of-service-url: ""
      code-of-conduct-url: ""
    rate-limit:
      enabled: true
      store: memory # Use "memory" ou "redis"
      requests-per-minute: 60
      trusted-proxies: "127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"
  game:
    acceleration: 1.0 # Multiplicadores suportados: 0.5, 1.0, 2.0 ou 3.0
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

Inicie o servidor:

```bash
java -jar herrcht-server-0.2.0.jar

```

> **Nota:** Na primeira inicialização, os modelos padrão `welcome.md`, `motd.md` e `rules.md` são criados automaticamente dentro de `./config/docs` (ou no diretório definido em `herrcht.server.docs-dir`).

---

## 3. Referência de Propriedades de Jogo e Monitoramento (`application.yml`)

Além de todas as [variáveis de ambiente listadas no guia Docker](Implantacao-com-Docker#3-referência-de-variáveis-de-ambiente), o `application.yml` permite ajustar o balanceamento inicial do mundo:

| Propriedade YAML | Padrão | Descrição |
| --- | --- | --- |
| `herrcht.game.acceleration` | `1.0` | Multiplicador global de velocidade da simulação (`0.5`, `1.0`, `2.0` ou `3.0`). Afeta produção, consumo, crescimento populacional e tempos de obra. |
| `herrcht.game.starter.credits` | `500` | Créditos iniciais concedidos a novas civilizações registradas. |
| `herrcht.game.starter.food` | `300` | Estoque inicial de `FOOD` no planeta capital. |
| `herrcht.game.starter.water` | `300` | Estoque inicial de `WATER` no planeta capital. |
| `herrcht.game.starter.construction-materials` | `400` | Estoque inicial de `CONSTRUCTION_MATERIALS` no planeta capital. |
| `herrcht.game.starter.minerals` | `250` | Estoque inicial de `MINERALS` no planeta capital. |
| `herrcht.game.starter.population` | `100` | População inicial no planeta capital. |
| `herrcht.game.starter.buildings` | *(7 estruturas base)* | Lista de construções (`BuildingType`) iniciadas no Nível 1 em novos planetas capitais. |
| `management.endpoints.web.exposure.include` | `health,info,prometheus` | Endpoints do Spring Boot Actuator expostos para *health check* e coleta de métricas Prometheus. |