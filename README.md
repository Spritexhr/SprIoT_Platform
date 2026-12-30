# SprIoT_Platform

简体中文 | [English](./README.en.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/ci.yml)
[![Backend checks](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/backend.yml/badge.svg)](https://github.com/Spritexhr/SprIoT_Platform/actions/workflows/backend.yml)
[![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Vue 3](https://img.shields.io/badge/Vue-3.4-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org/)

**SprIoT_Platform** 是一个面向设备接入、工业/教学场景组态、实时监控与 AI Agent 协同的全栈物联网控制平台。它涵盖 **ESP32 / ESP8266 嵌入式固件 → EMQX MQTT → 独立 `mqtt_runner` + Redis Streams 命令总线 → Django 6 ASGI / WebSocket → Vue 3 + P&ID 组态画板 → 独立仿真平台与 MCP 服务** 的完整闭环。

---

## 核心特性

- **解耦的 MQTT 与实时数据链路**：独立 `mqtt_runner` 进程独占 Paho MQTT 客户端，Web worker 通过 Redis Streams 下发控制命令（`fail closed`），配合租约心跳、`message_id` 幂等与 dead-letter 限长防护；全链路通过 Django Channels + Redis WebSocket 实时推送，Nginx `/ws/` 默认脱敏 JWT 查询参数。
- **Project 场景工作台与 P&ID 组态**：内置通用 `projects` / `sections` 场景隔离、资源文件夹分层管理（`resource_folders`）、基于 Vue Flow 的可视化 P&ID 流程图编辑器与运行态视图、ECharts 历史时序曲线。
- **结构化控制与隔离式自动化**：支持 On/Off、PI、PID 结构化控制方案（`ControlScheme`）；自定义 Python 自动化脚本默认关闭，开启后在独立限时子进程（`forkserver` / `spawn`）与 Redis 单飞锁内执行。
- **可扩展插件架构**：主模型 `Sensor` / `Device` 与业务插件彻底解耦；内置 `data_viz` 插件示例，支持动态发现与按启用状态挂载 HTTP / WebSocket 路由。
- **内置仿真平台与 WebUI**：独立的 `simulation/` 模块提供多种虚拟传感器/执行器与波形配置（附带 FastAPI WebUI），并含基于 Luyben 乙苯流程（38 路传感器 + 15 个执行器）的工业教学参考清单。
- **AI Agent MCP 入口**：内置标准 Model Context Protocol（MCP）服务，统一经 Django REST API 执行资源检索、只读遥测与两阶段确认控制/删除，不直连数据库或 MQTT。

---

## 系统架构

```mermaid
flowchart LR
    HW["ESP32 / ESP8266<br/>或 simulation/ 仿真节点"] -- MQTT --> EMQX["EMQX Broker"]
    EMQX <--> RUNNER["iot-mqtt-runner<br/>(独立 Paho 进程)"]
    RUNNER <--> DB[("MySQL 8.0")]
    RUNNER <--> REDIS[("Redis 7<br/>Channels + Streams")]
    REDIS <--> API["iot-backend<br/>(Django 6 ASGI / DRF / WS)"]
    DB <--> API
    API <--> NGINX["iot-frontend<br/>(Nginx + Vue 3 SPA)"]
    API <--> MCP["iot-mcp<br/>(MCP Server)"]
    NGINX <--> USER["浏览器用户"]
    MCP <--> AGENT["MCP Client / AI Agent"]
```

---

## 项目结构

```text
SprIoT_Platform/
├── iot_control_platform/   # Django 6 + DRF + Channels 后端、插件与独立 mqtt_runner
├── frontend/               # Vue 3 + Vite + Pinia + Element Plus + Vue Flow + ECharts
├── mcp/                    # 标准 MCP 服务（通过 REST API 安全读写平台）
├── simulation/             # 独立虚拟传感器/设备仿真平台与 FastAPI WebUI
├── hardware/               # ESP32 与 Wemos D1 (ESP8266) 固件及 MQTT 消息示例
├── tools/                  # 辅助工具（如 P&ID SVG 图元编辑器）
├── docs/                   # 架构设计、使用指南、部署文档、工业案例与更新日志
├── docker-compose.yml      # 容器化编排（MySQL / Redis / Backend / Runner / Frontend / MCP）
├── .env.example            # 环境变量模板（默认安全基线 + 可选国内镜像源）
└── .github/workflows/      # 后端、前端、MCP、仿真与仓库卫生 CI
```

---

## 快速开始

### 1. 部署前准备

- 安装 Docker 与 Docker Compose（或参考 [非 Docker 部署](docs/deployment/not_docker.md)）
- 准备一个可访问的 MQTT Broker（如 EMQX，详见 [部署前准备](docs/deployment/before_deploy.md)）

### 2. Docker Compose 一键启动（推荐）

```bash
git clone https://github.com/Spritexhr/SprIoT_Platform.git
cd SprIoT_Platform
cp .env.example .env

# 生成强随机 SECRET_KEY 并填入 .env；同时设置 DB_PASSWORD 与 IOT_MCP_CONFIRMATION_SECRET
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

# 启动核心服务（如需加速国内镜像构建，先在 .env 中取消注释 DOCKER_REGISTRY_PREFIX / PIP_INDEX_URL / NPM_REGISTRY）
docker compose up -d --build

# 创建管理员账号，并交互式配置 MQTT Broker 等业务参数
docker compose exec backend python manage.py createsuperuser
docker compose exec backend python manage.py configure
```

默认端口与绑定地址：

| 服务 | 默认地址 | 说明 |
| :--- | :--- | :--- |
| 前端界面 | `http://localhost:48080` | 对外监听（`FRONTEND_BIND_HOST=0.0.0.0`） |
| Django Admin | `http://127.0.0.1:48081/admin/` | 仅本机回环（排错/管理） |
| MCP HTTP | `http://127.0.0.1:48082` | 仅本机回环（未接入 OAuth） |
| MySQL / Redis | `127.0.0.1:3307` / `127.0.0.1:6379` | 仅本机回环 |

> **安全提示**：切勿将无密码的 Redis、MySQL 或未接入 OAuth 的 HTTP MCP 端点直接暴露到公网。生产环境请阅读 [SECURITY.md](SECURITY.md)。

### 3. 本地开发与非 Docker 部署

- 完整步骤见 [docs/deployment/not_docker.md](docs/deployment/not_docker.md) 与 [CONTRIBUTING.md](CONTRIBUTING.md)。
- 仿真节点快速校验：`python simulation/run.py --check -m luyben_eb`（见 [simulation/README.md](simulation/README.md)）。

---

## 技术栈

| 层级 | 技术 |
| :--- | :--- |
| 后端 | Python 3.12、Django 6、DRF、SimpleJWT、Channels、Gunicorn/Uvicorn、paho-mqtt |
| 数据与总线 | MySQL 8.0（本地开发默认 SQLite）、Redis 7（Channels + Streams） |
| 前端 | Vue 3、Vite、Pinia、Vue Router、Element Plus、Vue Flow、ECharts、CodeMirror |
| 仿真与工具 | Python、FastAPI、PyYAML、原生 SVG 图元编辑器 |
| AI 接入 | Model Context Protocol (MCP Python SDK)、httpx |
| 硬件 | ESP32、Wemos D1（ESP8266）、Arduino / PlatformIO |

---

## 文档索引

| 类别 | 文档 |
| :--- | :--- |
| 项目概述与文档中心 | [PROJECT_DOCUMENTATION](docs/PROJECT_DOCUMENTATION.md) · [文档中心](docs/README.md) |
| 最新更新日志 | [0.11 更新日志](docs/update_notes/0.11_update_notes.md) · [0.10 更新日志](docs/update_notes/0.10_update_notes.md) |
| 部署运维 | [部署前准备](docs/deployment/before_deploy.md) · [Docker 部署](docs/deployment/docker.md) · [非 Docker 部署](docs/deployment/not_docker.md) |
| 后端设计 | [Django 模型](docs/backend/backend_design/django_models_design.md) · [MQTT 服务](docs/backend/backend_design/mqtt_service_design.md) · [自动化规则](docs/backend/backend_design/AutomationRules_design.md) · [Project 场景](docs/backend/backend_design/project_design.md) · [插件系统](docs/backend/backend_design/plugins_design.md) |
| 使用指南 | [Project 场景](docs/backend/backend_user_guide/project_guide.md) · [平台配置](docs/backend/backend_user_guide/platform_settings_guide.md) · [插件开发](docs/backend/backend_user_guide/plugins_guide.md) |
| 前端与仿真 | [前端设计说明](docs/frontend/frontend_design.md) · [仿真指南](docs/simulation/simulation_guide.md) · [端到端验证](docs/simulation/testing_guide.md) |
| 工业控制参考案例 | [Luyben 乙苯全厂控制参考方案](docs/development_plans/Luyben乙苯全厂控制详细实施方案.md) |
| MCP 与 AI Agent | [MCP 架构、安全与扩展指南](docs/mcp/mcp_agent_guide.md) |
| 硬件与嵌入式 | [硬件程序设计](docs/hardware/hardware_code_design.md) · [嵌入式编写指南](docs/hardware/hardware_guide.md) |

---

## 子项目导航

| 目录 | 说明 |
| :--- | :--- |
| [iot_control_platform/](iot_control_platform/README.md) | Django 6 后端、API、WebSocket、插件与 `mqtt_runner` |
| [frontend/](frontend/README.md) | Vue 3 前端控制台、P&ID 画板与时序视图 |
| [mcp/](mcp/README.md) | 标准 MCP 服务与安全确认机制 |
| [simulation/](simulation/README.md) | 虚拟传感器/执行器仿真与 WebUI |
| [hardware/](hardware/README.md) | ESP32 / Wemos D1 (ESP8266) 固件与协议示例 |

---

## 参与贡献与开源协议

- 欢迎阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解架构约定、测试命令与 PR 流程。
- 社区交流请遵循 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
- 安全漏洞请参照 [SECURITY.md](SECURITY.md) 私密上报。
- 本项目基于 [MIT License](LICENSE) 开源。
