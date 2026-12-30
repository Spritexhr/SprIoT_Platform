## 变更摘要

<!-- 简要说明本 PR 解决的问题、改动范围与关键设计决策 -->

## 涉及模块

- [ ] `iot_control_platform/`（后端 / MQTT / 数据库）
- [ ] `frontend/`（前端 / P&ID 画板）
- [ ] `mcp/`（MCP Server）
- [ ] `simulation/`（仿真平台）
- [ ] `hardware/`（嵌入式固件）
- [ ] `docs/` / `docker` / `ci`

## 验证结果

<!-- 贴出本地执行的命令与结果，例如 manage.py test、npm test、npm run build、unittest 等 -->

- [ ] 后端：`python manage.py check && python manage.py test`（如适用）
- [ ] 前端：`npm test && npm run build`（如适用）
- [ ] MCP / 仿真：`python -m unittest discover -s tests -v`（如适用）

## 自检清单

- [ ] 未包含任何密码、Token、WiFi 凭据、`.env`、个人路径或私有域名
- [ ] 未提交 `*.pyc`、`__pycache__/` 或本地 AI 配置文件（`AGENTS.md` / `CLAUDE.md` 等）
- [ ] 遵循主模型与插件解耦、单 `mqtt_runner` 等架构约束（见 `CONTRIBUTING.md`）
- [ ] 相关文档与链接已同步更新，无相对路径断链
