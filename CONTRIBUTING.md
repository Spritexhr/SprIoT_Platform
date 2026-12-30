# 贡献指南 (Contributing Guide)

感谢关注并参与 **SprIoT_Platform**！本文说明仓库结构、开发环境、核心架构约束以及提交流程，帮助所有贡献者保持代码库整洁一致。

## 1. 仓库结构

| 目录 | 职责 |
| :--- | :--- |
| `iot_control_platform/` | Django 6 + DRF + Channels ASGI 后端（设备、传感器、场景 `projects`、自动化、插件、平台配置与独立 `mqtt_runner`） |
| `frontend/` | Vue 3 + Vite + Pinia + Element Plus + Vue Flow + ECharts 前端 |
| `mcp/` | 标准 Model Context Protocol (MCP) 服务，通过 Django REST API 提供安全受控的 AI 操作入口 |
| `simulation/` | 独立虚拟传感器/设备仿真平台与 FastAPI WebUI（不依赖 Django 主库） |
| `hardware/` | ESP32 / ESP8266 (Wemos D1) 嵌入式固件与 MQTT 消息格式示例 |
| `tools/` | 辅助工具（如 P&ID SVG 图元编辑器 `tools/symbol-editor/index.html`） |
| `docs/` | 设计文档、使用指南、部署文档、工业案例参考与版本更新日志 |

## 2. 本地开发与测试

> **Docker 注意**：如果使用 Docker Compose 运行栈，查改线上数据时务必通过 `docker exec iot-backend python manage.py ...` 操作 MySQL，避免误查本地空的 `db.sqlite3`。修改前端源码后需重建前端镜像（nginx 服务的是构建产物，无 HMR）。

### 后端 (`iot_control_platform/`)

```bash
cd iot_control_platform
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py test --verbosity 1
```

### 前端 (`frontend/`)

```bash
cd frontend
npm ci
npm test        # Node 内置 test runner
npm run build   # 生产构建校验
npm run dev     # 本地开发（HMR）
```

### MCP (`mcp/`)

```bash
cd mcp
python -m venv .venv && source .venv/bin/activate
pip install -e .
python -m unittest discover -s tests -v
```

### 仿真平台 (`simulation/`)

```bash
cd simulation
pip install -r requirements.txt
python -m unittest discover -s tests -v
```

## 3. 核心架构红线

提交涉及核心链路或插件的改动时，请务必遵守以下约束：

### 3.1 主模型与插件彻底解耦

- 主模型 `sensors.Sensor` 与 `devices.Device` 必须保持插件清洁：任何插件**不得**向主模型添加业务字段，**不得**编写管理命令向主模型预置业务数据，**不得**在 `services/` 通用层硬编码具体插件名。
- 正确模式：插件在 `plugins/<name>/models.py` 定义自有表并通过外键引用主模型；通过 Django signals 订阅数据流；在 `plugin.json` 中声明 `enabled` 等元数据，由 `plugins/__init__.py` 自动发现并在 `config/urls.py` / `config/asgi.py` 按启用状态挂载 HTTP（`/api/plugins/<name>/`）与 WebSocket 路由。

### 3.2 单 `mqtt_runner` 与 Redis Streams 命令总线

- 只有独立进程 `python manage.py mqtt_runner` 持有 Paho MQTT 客户端（订阅、落库、租约心跳与命令下发）。
- ASGI Web worker **永不**创建 Paho client，所有控制命令通过 Redis Streams 命令总线交给 `mqtt_runner`；Redis 不可用时必须 **fail closed**，不得回退为进程内直连。
- 入站消息须受 `MQTT_INBOUND_MAX_PAYLOAD_BYTES` 限制并保留 `message_id` 幂等处理。

### 3.3 实时链路与 WebSocket 规范

- 数据流：`MQTT → mqtt_runner → DB post_save signal → transaction.on_commit → services/realtime/dispatch.py → Redis Channel Layer → ASGI consumer → 前端 useWebSocket`。
- Channel Group 按 **资源 × 资源 ID** 命名：`sensors.all` / `sensors.<id>`、`devices.all` / `devices.<id>`、`automation.rules`、`system.mqtt`、`projects.<id>`、`plugins.<name>`。
- WebSocket 握手通过 `?token=<jwt>` 鉴权，Nginx 对 `/ws/` 必须使用 `ws_no_query` 日志格式避免泄露 JWT。

### 3.4 三环境 Redis Namespace 隔离

- 运行环境通过 `IOT_RUNTIME_ENV`（`test` / `local` / `production`）区分，测试使用纯内存 Channel Layer 且不触碰生产 Redis；本地开发与生产部署必须使用独立前缀（`CHANNEL_LAYER_PREFIX`、`MQTT_BUS_PREFIX`、`AUTOMATION_SCRIPT_LOCK_PREFIX`）。

### 3.5 自动化脚本与演示数据边界

- 自定义 Python 自动化脚本默认关闭（`AUTOMATION_SCRIPT_EXECUTION_ENABLED=False`）；开启后必须在独立限时子进程（`forkserver` / `spawn`）及 Redis 单飞锁内执行。
- 演示/模拟节点与造数脚本统一放在 `simulation/` 中，**不要**将演示/模拟数据写入后端生产代码。

## 4. 代码风格、分支与提交规范

- 仓库根目录提供 `.editorconfig`（UTF-8、LF 行尾、Python 4 空格、JS/Vue/SCSS/JSON/YAML/HTML 2 空格）。
- 请在独立功能分支开发并向主开发分支发起 Pull Request。
- 推荐使用 [Conventional Commits](https://www.conventionalcommits.org/)：`feat:`、`fix:`、`docs:`、`refactor:`、`test:`、`chore:`、`security:`、`ci:`、`build:`。
- 保持中文代码注释与现有模块命名风格一致（前端 API 模块位于 `frontend/src/api/`，Store 遵循 `useXxxStore`，页面位于 `frontend/src/views/`）。

## 5. 本地 AI 工具配置说明

为了避免个人机器路径、临时提示词或工具专属偏好污染开源仓库，AI 协作规则文件（`AGENTS.md`、`AGENTS.local.md`、`CLAUDE.md`、`CLAUDE.local.md`、`.claude/`、`.codex/`）已全部加入 `.gitignore`。请勿强行提交这些文件；通用架构与开发规范统一维护在本文件及 `docs/` 中。

## 6. 提交前自检清单

- [ ] 未提交任何真实密码、WiFi 凭据、API Key、`.env` 或个人绝对路径
- [ ] 未提交 `__pycache__/`、`*.pyc`、`node_modules/` 或运行时数据库/日志
- [ ] 相关模块测试与构建通过（后端 / 前端 / MCP / 仿真）
- [ ] 如变更了接口、配置项或目录结构，已同步更新文档且无相对路径断链
