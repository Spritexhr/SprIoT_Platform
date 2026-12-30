# SprIoT_Platform

[简体中文](./README.md) | English

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/ci.yml)
[![Backend checks](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/backend.yml/badge.svg)](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/backend.yml)
[![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Vue 3](https://img.shields.io/badge/Vue-3.4-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org/)

**SprIoT_Platform** is a full-stack IoT control platform covering device ingestion, industrial/educational P&ID visualization, real-time monitoring, closed-loop automation, and AI agent integration. It connects **ESP32 / ESP8266 firmware → EMQX MQTT → dedicated `mqtt_runner` + Redis Streams command bus → Django 6 ASGI / WebSocket → Vue 3 + Vue Flow P&ID workspace → standalone simulation suite & MCP server**.

> Note: Detailed design documents under `docs/` are currently written primarily in Simplified Chinese.

---

## Key Features

- **Decoupled MQTT & Real-Time Pipeline**: A dedicated `mqtt_runner` process owns the Paho MQTT client. ASGI web workers dispatch control commands over Redis Streams (fail-closed) with lease heartbeats, `message_id` idempotency, and dead-letter caps. Live updates flow through Django Channels + Redis WebSockets, with Nginx `ws_no_query` log redaction for JWT query strings.
- **Project Workspace & P&ID Editor**: Organize assets cleanly into `projects` / `sections` and nested `resource_folders`, build and monitor P&ID diagrams with Vue Flow, and explore time-series history via ECharts.
- **Structured Control & Isolated Automation**: Native On/Off, PI, and PID `ControlScheme` definitions. Custom Python automation scripts are disabled by default and run in isolated, time-bounded subprocesses (`forkserver` / `spawn`) guarded by Redis single-flight locks when enabled.
- **Clean Plugin Architecture**: Core `Sensor` and `Device` models stay plugin-agnostic. Includes the built-in `data_viz` plugin with auto-discovery and database-gated HTTP / WebSocket route mounting.
- **Standalone Simulator & WebUI**: `simulation/` provides virtual sensors/actuators, waveform generators, a FastAPI WebUI, and an industrial teaching manifest inspired by the Luyben ethylbenzene process (38 sensors + 15 actuators).
- **Model Context Protocol (MCP) Server**: Exposes safe, REST-API-backed discovery, telemetry queries, and two-phase preview/confirm control & delete tools for AI agents without direct DB or MQTT access.

---

## Architecture Overview

```mermaid
flowchart LR
    HW["ESP32 / ESP8266<br/>or simulation/ nodes"] -- MQTT --> EMQX["EMQX Broker"]
    EMQX <--> RUNNER["iot-mqtt-runner<br/>(Dedicated Paho process)"]
    RUNNER <--> DB[("MySQL 8.0")]
    RUNNER <--> REDIS[("Redis 7<br/>Channels + Streams")]
    REDIS <--> API["iot-backend<br/>(Django 6 ASGI / DRF / WS)"]
    DB <--> API
    API <--> NGINX["iot-frontend<br/>(Nginx + Vue 3 SPA)"]
    API <--> MCP["iot-mcp<br/>(MCP Server)"]
    NGINX <--> USER["Browser UI"]
    MCP <--> AGENT["MCP Client / AI Agent"]
```

---

## Repository Structure

```text
SprIoT_Platform/
├── iot_control_platform/   # Django 6 + DRF + Channels backend, plugins & mqtt_runner
├── frontend/               # Vue 3 + Vite + Pinia + Element Plus + Vue Flow + ECharts
├── mcp/                    # Standard MCP server wrapping the Django REST API
├── simulation/             # Standalone virtual node simulator & FastAPI WebUI
├── hardware/               # ESP32 & Wemos D1 (ESP8266) firmware and MQTT payload examples
├── tools/                  # Helper utilities (e.g., P&ID SVG symbol editor)
├── docs/                   # Design docs, guides, deployment docs & release notes (zh-CN)
├── docker-compose.yml      # Container orchestration (MySQL/Redis/Backend/Runner/Frontend/MCP)
├── .env.example            # Secure environment template with optional mirror overrides
└── .github/workflows/      # CI checks for backend, frontend, MCP, simulation & repo hygiene
```

---

## Quick Start (Docker Compose)

1. Prepare an accessible MQTT broker (such as EMQX; see [docs/deployment/before_deploy.md](docs/deployment/before_deploy.md)).
2. Clone the repository and create `.env`:

```bash
git clone https://github.com/Spritexhr/SprIoT_Platform.git
cd SprIoT_Platform
cp .env.example .env

# Generate a strong SECRET_KEY and fill SECRET_KEY, DB_PASSWORD, and IOT_MCP_CONFIRMATION_SECRET in .env
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

# Build and start core services (optional mirror build args are documented in .env.example)
docker compose up -d --build

# Create an admin user and run the interactive platform configuration wizard (MQTT broker, etc.)
docker compose exec backend python manage.py createsuperuser
docker compose exec backend python manage.py configure
```

Default host bindings:

| Service | Default Address | Notes |
| :--- | :--- | :--- |
| Frontend UI | `http://localhost:48080` | Exposed via `FRONTEND_BIND_HOST=0.0.0.0` |
| Django Admin | `http://127.0.0.1:48081/admin/` | Loopback only by default |
| MCP HTTP | `http://127.0.0.1:48082` | Loopback only (no built-in OAuth yet) |
| MySQL / Redis | `127.0.0.1:3307` / `127.0.0.1:6379` | Loopback only by default |

> **Security Notice**: Never expose unauthenticated Redis/MySQL or the un-OAuth'd HTTP MCP endpoint directly to the public internet. Review [SECURITY.md](SECURITY.md) before deploying to production.

---

## Development & Subprojects

- [iot_control_platform/](iot_control_platform/README.md) — Django backend, API, WebSockets, plugins, `mqtt_runner`
- [frontend/](frontend/README.md) — Vue 3 dashboard, P&ID editor, time-series views
- [mcp/](mcp/README.md) — MCP server and two-phase confirmation workflow
- [simulation/](simulation/README.md) — Virtual sensor/device simulator and WebUI
- [hardware/](hardware/README.md) — ESP32 / Wemos D1 (ESP8266) firmware examples
- [docs/README.md](docs/README.md) — Full documentation index (Chinese)
- [docs/development_plans/Luyben乙苯全厂控制详细实施方案.md](docs/development_plans/Luyben乙苯全厂控制详细实施方案.md) — Luyben ethylbenzene industrial control reference case (paired with `simulation/manifests/luyben_eb.yaml`)

---

## Contributing & License

- See [CONTRIBUTING.md](CONTRIBUTING.md) for architecture rules, local test commands, and PR guidelines.
- Participation is governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Report security issues privately as described in [SECURITY.md](SECURITY.md).
- Licensed under the [MIT License](LICENSE).
