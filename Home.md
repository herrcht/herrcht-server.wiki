# Herrcht Server Wiki

[ 🇺🇸 English ](#-english) | [ 🇧🇷 Português ](#-português)

---

## 🇺🇸 English

### Overview
**Herrcht Server** is the authoritative Java 25 / Spring Boot backend for **Herrcht**. It handles account authentication, real-time colony economy materialization, scheduled events, rate limiting, and server status/documentation endpoints.

### Deployment Modes & Spring Profiles
The server includes two built-in Spring profiles (`application-dev.yml` and `application-docker.yml`):

| Mode | Active Profile | Database | Recommended Use |
| :--- | :--- | :--- | :--- |
| **Docker Image** (`ghcr.io/herrcht/herrcht-server`) | `docker` (enabled automatically) | **PostgreSQL** (with optional **Redis** for sessions & rate limiting) | Production & public multiplayer instances |
| **Standalone `.jar`** (`java -jar herrcht-server.jar`) | `dev` (default if unspecified) | Embedded file-based **H2** (`./.data/herrcht_dev`) or external **PostgreSQL** via `application.yml` | Local testing (`dev`) or bare-metal/VPS hosting (`docker` profile + `application.yml`) |

> **Note on H2 in Docker:** Because the official Docker image automatically activates the `docker` profile (which expects PostgreSQL and disables the H2 web console), running H2 inside Docker is only possible if you mount a custom `application.yml` overriding `spring.datasource.*` (see [Standalone `.jar` & `application.yml`](Standalone-JAR-Deployment)).

### Guides
* [**Docker Deployment (PostgreSQL + Redis & Environment Variables)**](Docker-Deployment)
* [**Standalone `.jar` Deployment & `application.yml` Reference**](Standalone-JAR-Deployment)

---

## 🇧🇷 Português

### Visão Geral
O **Herrcht Server** é o backend autoritativo em Java 25 / Spring Boot do **Herrcht**. Ele gerencia autenticação de contas, materialização contínua da economia das colônias, eventos agendados, controle de taxa (*rate limiting*) e entrega de status/documentação da instância.

### Modos de Implantação e Perfis Spring
O servidor possui dois perfis Spring embutidos (`application-dev.yml` e `application-docker.yml`):

| Modo | Perfil Ativo | Banco de Dados | Uso Recomendado |
| :--- | :--- | :--- | :--- |
| **Imagem Docker** (`ghcr.io/herrcht/herrcht-server`) | `docker` (ativado automaticamente) | **PostgreSQL** (com **Redis** opcional para sessões e *rate limit*) | Produção e instâncias públicas multiplayer |
| **`.jar` Standalone** (`java -jar herrcht-server.jar`) | `dev` (padrão quando não especificado) | **H2** embarcado em arquivo (`./.data/herrcht_dev`) ou **PostgreSQL** externo via `application.yml` | Testes locais (`dev`) ou hospedagem VPS/Bare Metal (perfil `docker` + `application.yml`) |

> **Nota sobre H2 no Docker:** Como a imagem Docker oficial ativa automaticamente o perfil `docker` (que exige PostgreSQL e desativa o console web do H2), rodar H2 dentro do Docker só é possível montando um `application.yml` customizado sobrescrevendo `spring.datasource.*` (veja [Execução Standalone `.jar` & `application.yml`](Implantacao-Standalone-JAR)).

### Guias
* [**Implantação com Docker (PostgreSQL + Redis & Variáveis de Ambiente)**](Implantacao-com-Docker)
* [**Implantação Standalone `.jar` & Referência do `application.yml`**](Implantacao-Standalone-JAR)