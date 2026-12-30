# 安全政策 (Security Policy)

感谢你帮助提升 **SprIoT_Platform** 的安全性。

## 漏洞报告方式

如果你发现了安全漏洞（例如认证绕过、注入、命令执行、敏感信息泄露等），**请勿**在公开 Issue 中披露细节。

请优先使用 GitHub 仓库的 **Security Advisories（私密漏洞报告）** 提交报告，并尽量附带：

- 受影响的模块、版本或提交 SHA
- 漏洞复现步骤或最小 PoC
- 潜在影响评估与修复建议（如有）

我们会在收到报告后尽快确认并协调修复与披露节奏。

## 生产部署安全基线

在将本平台部署至生产或公网环境前，请务必核对以下配置：

1. **环境变量与密钥**
   - 保持 `DEBUG=False`；
   - 设置高熵随机 `SECRET_KEY`（未设置时生产模式会拒绝启动）；
   - 将 `ALLOWED_HOSTS` 精确限定为实际域名或 IP，**不要**使用 `*`；
   - 经 HTTPS 反向代理访问 Django Admin 时，通过 `EXTRA_CSRF_TRUSTED_ORIGINS` 添加完整 Origin（含协议）。
2. **网络暴露面收紧**
   - 默认 `docker-compose.yml` 仅将 `mysql`（3307）、`redis`（6379）、`backend` Admin（48081）和 `mcp`（48082）绑定到 `127.0.0.1`；**切勿**将无密码的 Redis 或 MySQL 直接暴露到公网。
   - HTTP MCP 端点当前**尚未接入 OAuth 2.1**，禁止直接暴露至公网；公网使用前应置于独立认证的反向代理后或使用本机 `stdio` 模式。
   - 生产环境建议为 MCP 创建**独立的非超级管理员 `is_staff` 账号**，不要复用个人管理员账号。
3. **高风险功能默认关闭**
   - `AUTOMATION_SCRIPT_EXECUTION_ENABLED` 默认保持 `False`。即使开启并在独立限时子进程（`forkserver` / `spawn`）中运行，它依然**不是 OS 级安全沙箱**，脚本拥有容器权限。仅在完全信任规则编写者的前提下开启。
4. **HTTPS 与日志脱敏**
   - 生产环境请在 Nginx 前或 Nginx 内启用 TLS/HTTPS，并按需开启 `SESSION_COOKIE_SECURE=True`、`CSRF_COOKIE_SECURE=True`。
   - 保留 `frontend/nginx.conf` 中 `/ws/` 的 `ws_no_query` 日志格式，防止查询参数里的 JWT 写入访问日志。
5. **嵌入式固件凭据管理**
   - 烧录前在本地填写 `WIFI_SSID`、`WIFI_PASSWORD`、`MQTT_SERVER` 等参数；提交代码前务必恢复占位符或拆分未跟踪的私有头文件。
6. **数据清理与维护**
   - `data_cleanup` 服务位于 `maintenance` profile 且默认不随 `docker compose up` 启动；启停前请先做好数据库备份并核对保留策略。
