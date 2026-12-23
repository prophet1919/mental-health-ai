# 心理健康 AI 助手（Mental Health AI Assistant）

基于 **Spring Boot、Spring AI 与 Vue 3** 的前后端分离式心理健康辅助应用。

项目围绕 AI 心理疏导、用户与会话管理、心理健康知识管理等场景展开，尝试将大语言模型的对话能力与传统 Java Web 应用结合，实现从用户认证、会话创建到 AI 流式回复和消息持久化的完整后端开发链路，并逐步建设配套的前端管理界面。

> 当前处于开发阶段，主要用于学习、技术实践与项目展示；本项目不是医疗诊断或专业心理咨询工具，也不替代专业人员的帮助。

## 项目特点

- **Java + AI 应用开发**：使用 Spring AI 的 ChatClient 对接 OpenAI 兼容模型接口，支持系统提示词与对话记忆。
- **流式对话**：基于 SSE（Server-Sent Events）返回模型生成的文本片段，减少等待整段回复的时间。
- **会话与数据持久化**：将用户、心理疏导会话及双方消息存储在 MySQL 中。
- **前后端分离**：后端提供 REST API 和流式接口，前端采用 Vue 3 组件化开发。
- **统一接口设计**：通过 DTO、参数校验、统一响应对象、业务异常处理与三层职责划分组织后端代码。
- **敏感信息外置**：数据库密码、模型 API Key 和 JWT 签名密钥通过环境变量注入，不直接写入公共仓库。

## 功能模块与开发进度

以下状态根据当前仓库源码整理，表示代码实现程度，不代表已完成生产环境部署或全部端到端测试。

### 后端

| 模块 | 功能 | 当前状态 |
| --- | --- | --- |
| 用户管理 | 用户注册、用户名或邮箱登录、当前用户信息查询 | 已实现 |
| 认证机制 | BCrypt 密码哈希、JWT 签发与验证、Spring Security 认证过滤器 | 已实现基础功能 |
| 心理疏导会话 | 创建会话及保存初始用户消息 | 已实现 |
| AI 对话 | Spring AI 模型接入、系统提示词、SSE 增量输出 | 已实现 |
| 对话上下文 | 基于会话标识维护消息窗口，当前配置最多 30 条消息 | 已实现 |
| 消息管理 | 用户与 AI 回复持久化、消息计数和最近消息查询 | 已实现基础功能 |
| 异常与校验 | Jakarta Validation、统一响应及全局异常处理 | 已实现基础功能 |

### 前端

| 模块 | 功能 | 当前状态 |
| --- | --- | --- |
| 管理界面 | 侧边栏、顶部导航、页面布局、菜单折叠 | 已实现基础框架 |
| 知识文章 | 文章管理页面、标题与分类搜索表单 | 已实现界面与搜索交互 |
| 数据分析 | 控制台路由与页面占位 | 待完善 |
| 咨询记录 | 咨询记录路由与页面占位 | 待完善 |
| 情绪日志 | 情绪日志路由与页面占位 | 待完善 |
| 用户端及前后端联调 | 登录注册、AI 对话界面、数据接口接入 | 待完善 |

## 技术栈

| 分类 | 技术 | 用途 |
| --- | --- | --- |
| 后端语言 | Java 17 | 业务逻辑与应用开发 |
| 后端框架 | Spring Boot 4.1.2 / Spring MVC | Web 服务与 REST API |
| AI 框架 | Spring AI 2.0.2 | 模型调用、ChatClient、对话记忆 |
| 安全认证 | Spring Security / java-jwt / BCrypt | 用户认证与密码哈希 |
| 数据访问 | MyBatis-Plus 3.5.18 | ORM、数据库 CRUD |
| 数据库 | MySQL | 用户、会话和消息存储 |
| 流式响应 | SSE / Reactor Flux | 增量返回 AI 回复 |
| 前端框架 | Vue 3 / JavaScript | 组件化页面开发 |
| UI 组件库 | Element Plus | 管理界面与表单组件 |
| 前端状态管理 | Pinia | 界面状态管理 |
| 前端路由 | Vue Router | 页面与子路由管理 |
| 构建工具 | Maven Wrapper / Vite 8 | 依赖管理与项目构建 |
| 版本控制 | Git / GitHub | 单仓库管理前后端源码 |

> 版本以仓库中的 `backend/pom.xml`、`frontend/package.json` 与锁定文件为准。

## 系统架构

当前项目采用前后端分离的单体后端架构。管理端与后端接口的完整联调仍在开发中。

```mermaid
flowchart LR
    UI["Vue 3 前端"] -. 计划联调 .-> API["Spring MVC / REST + SSE"]
    CLIENT["接口测试客户端"] --> API
    API --> SEC["认证与参数校验"]
    SEC --> SERVICE["业务服务层"]
    SERVICE --> MAPPER["MyBatis-Plus Mapper"]
    MAPPER --> DB[("MySQL")]
    SERVICE --> AI["Spring AI ChatClient"]
    AI --> MODEL["OpenAI 兼容模型 API"]
```

### AI 流式对话流程

1. 客户端完成用户认证，获得 JWT。
2. 调用会话创建接口，保存会话及初始消息。
3. 使用返回的会话标识发起流式对话请求。
4. 服务层结合系统提示词和会话上下文调用模型。
5. 后端将生成的文本片段通过 SSE 发送给客户端。
6. 回复完成后保存 AI 消息，并更新对话记忆。

## 项目目录

```text
mental-health-ai/
├── README.md
├── .gitignore
├── frontend/                      # Vue 3 前端
│   ├── public/                    # 静态文件
│   ├── src/
│   │   ├── assets/                # 图片等静态资源
│   │   ├── components/            # 公共组件与后台布局
│   │   ├── router/                # 路由配置
│   │   ├── stores/                # Pinia 状态管理
│   │   ├── views/                 # 管理端页面
│   │   ├── App.vue
│   │   └── main.js
│   ├── package.json
│   └── vite.config.js
└── backend/                       # Spring Boot 后端
    ├── src/
    │   ├── main/
    │   │   ├── java/com/wzu/aispringboot/
    │   │   │   ├── AiService/      # AI 对话服务、提示词与输出模型
    │   │   │   ├── controller/     # HTTP 接口
    │   │   │   ├── service/        # 业务逻辑
    │   │   │   ├── mapper/         # 数据访问层
    │   │   │   ├── entity/         # 数据库实体
    │   │   │   ├── DTO/            # 请求与响应对象
    │   │   │   ├── config/         # Security、JWT、ChatClient 配置
    │   │   │   ├── common/         # 统一响应与异常处理
    │   │   │   └── util/           # JWT 等工具类
    │   │   └── resources/
    │   │       └── application.yml
    │   └── test/                   # 测试代码
    ├── pom.xml
    ├── mvnw
    └── mvnw.cmd
```

## 快速开始

### 1. 开发环境

建议准备以下环境：

- JDK 17 或与当前项目依赖兼容的更高版本。
- IntelliJ IDEA（后端开发）、VS Code（前端开发），也可使用自己熟悉的编辑器。
- Node.js 22.12+（当前 Vite 锁定版本的 Node.js 要求也支持 20.19+ 的 20.x 版本）及 npm。
- MySQL 数据库（建议 8.x）。
- 可用的 OpenAI 兼容模型服务及相应 API Key。

项目内置 Maven Wrapper，不要求必须全局安装 Maven。

### 2. 克隆项目

```bash
git clone https://github.com/prophet1919/mental-health-ai.git
cd mental-health-ai
```

### 3. 准备数据库

创建后端默认使用的数据库：

```sql
CREATE DATABASE IF NOT EXISTS mental_health_assistant
    DEFAULT CHARACTER SET utf8mb4;
```

后端实体映射涉及以下核心数据表：

| 数据表 | 用途 |
| --- | --- |
| `user` | 用户账号、资料、账户类型与状态 |
| `consultation_session` | 用户心理疏导会话 |
| `consultation_message` | 用户消息、AI 回复及相关元数据 |

**注意：** 当前仓库尚未提供完整的数据库初始化 SQL。仅创建空数据库不足以运行全部业务接口，需要根据已有项目数据库或实体映射准备对应表结构。默认数据库地址为 `localhost:3306/mental_health_assistant`，账号可以通过实际部署配置调整。

### 4. 配置环境变量

后端配置文件：`backend/src/main/resources/application.yml`。

| 环境变量 | 说明 |
| --- | --- |
| `DB_PASSWORD` | MySQL 数据库密码 |
| `AI_API_KEY` | 模型服务 API Key |
| `JWT_SECRET` | JWT 签名密钥，建议使用足够强的随机密钥 |

当前配置通过 Spring AI 的 OpenAI 兼容接口接入 DeepSeek。模型名称、API 地址等以 `application.yml` 中配置以及所使用的服务实际支持情况为准。

Windows PowerShell 示例（请替换占位内容，无需修改并提交真实密钥）：

```powershell
$env:DB_PASSWORD = "your-database-password"
$env:AI_API_KEY = "your-ai-api-key"
$env:JWT_SECRET = "your-random-jwt-secret"
```

也可以在 IntelliJ IDEA 的 Run/Debug Configuration 中设置以上环境变量。

### 5. 启动后端

在已配置环境变量的终端中执行：

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Linux / macOS：

```bash
cd backend
./mvnw spring-boot:run
```

后端默认端口：**1236**。

启动后可使用接口测试客户端访问：

```text
http://localhost:1236/api/test
```

### 6. 启动前端

打开另一个终端，从项目根目录执行：

```bash
cd frontend
npm ci
npm run dev
```

Vite 默认开发端口为 5173；若端口被占用，以终端显示的实际地址为准。

当前已配置的后台页面可直接尝试访问：

| 页面 | 路由 |
| --- | --- |
| 数据分析 | `/back/dashboard` |
| 知识文章 | `/back/knowledge` |
| 咨询记录 | `/back/consultation` |
| 情绪日志 | `/back/emotional` |

例如：`http://localhost:5173/back/knowledge`。

### 7. 构建项目

前端生产构建：

```bash
cd frontend
npm run build
```

后端 Maven 打包（Windows）：

```powershell
cd backend
.\mvnw.cmd clean package
```

执行完整测试或构建时，需要满足项目依赖、数据库和模型服务配置要求。

## 后端核心 API

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| GET | `/api/test` | 基础接口测试 |
| POST | `/api/user/add` | 用户注册 |
| POST | `/api/user/login` | 用户登录 |
| GET | `/api/user/current` | 获取当前用户信息 |
| POST | `/api/psychological-chat/session/start` | 创建心理疏导会话 |
| POST | `/api/psychological-chat/stream` | SSE 流式 AI 对话 |

普通 JSON 接口统一使用 `code`、`msg`、`data` 响应结构。流式对话使用服务器发送事件，正常响应片段以 `message` 事件传递，完成时返回 `done` 事件。

## 后续开发计划

- [ ] 补充数据库建表 SQL 与初始化说明。
- [ ] 完善前端登录、注册、用户端 AI 对话界面。
- [ ] 完成前后端 API 联调、权限处理与异常提示。
- [ ] 完善知识文章、咨询记录、情绪日志和数据分析模块。
- [ ] 强化认证授权、会话访问控制、隐私保护及日志脱敏。
- [ ] 增加接口测试、AI 流式对话测试及部署文档。

## 项目说明

本仓库合并管理了原 Vue 前端与 Spring Boot 后端的开发历史，以便统一维护、版本管理及后续联调。项目仍在持续开发中，欢迎通过 GitHub Issues 记录问题与改进建议。

对于真实心理健康场景，应遵循知情同意、最小化数据收集、隐私保护与专业服务边界原则；请勿在公开仓库、接口示例、日志中上传真实的心理咨询内容或账户凭据。