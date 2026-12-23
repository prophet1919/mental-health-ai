# 心理健康 AI 助手

本项目由原前端和后端 Git 仓库合并而成。两边历史均已迁移，源码分别位于：

- `frontend/`：Vue 前端
- `backend/`：Spring Boot + Spring AI 后端

## 本地启动

前端：进入 `frontend/`，执行 `npm ci` 与 `npm run dev`。

后端：进入 `backend/`，按照原数据库配置准备 MySQL，并在运行环境中设置以下环境变量：

| 变量 | 说明 |
| --- | --- |
| `DB_PASSWORD` | 本地数据库密码 |
| `AI_API_KEY` | AI 服务 API Key |
| `JWT_SECRET` | JWT 签名密钥 |

使用 IDE 的运行配置设置环境变量，或在当前 PowerShell 会话中设置后，再执行 `.\mvnw.cmd spring-boot:run`。

注意：不要提交真实密钥、密码或包含这些信息的本地配置文件。历史提交中的敏感配置已移除，改为环境变量。
