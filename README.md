# BetaLog

> 多作者长文创作与阅读平台 · 个人全栈项目

BetaLog 是一个面向多作者的长文写作与阅读平台。作者在这里写、发、归档自己的文章，读者按板块和标签发现内容，站内 AI 助手「稻草人」可以直接检索文章、读取草稿，并在编辑器里动手改写。

**本仓库是展示仓**：架构、技术选型、关键决策与界面在这里；完整实现代码私有，面试时可现场演示或临时授权查看。

## 界面

![首页](screenshots/home.png)

![AI 助手「稻草人」全页对话：工具调用可展开](screenshots/agent-space.png)

![编辑器与稻草人侧栏：检索文章、读草稿、直接改写](screenshots/editor-ai-sidebar.png)

![经典版文章页](screenshots/article-classic.png)

![评论区与 AI 回复](screenshots/comments.png)

![纸质版文章页](screenshots/article.png)

## 功能

- **写作**：Markdown 编辑器、草稿箱、标签与板块、封面图、即时发布 / 归档
- **阅读**：首页推荐与最近更新、全文检索（MySQL ngram + LIKE 兜底）、标签筛选、作者主页
- **互动**：评论与楼中楼对话链、赞 / 踩、关注（读时聚合，无 fan-out）
- **个人主页 DIY**：组件化布局，支持拖拽、预览、图片上传与沙箱
- **AI 助手「稻草人」**：站内 RAG 检索、10 个只读工具、SSE 流式输出、草稿改写，工具调用过程对用户可见
- **后台**：内容治理、小组件审核与申诉、用户管理、站点设置

## 技术栈

| 层 | 技术 |
|---|---|
| 前端 | Vue 3.5 · Vite 8 · 组合式 API · 手写组件路由与状态 |
| 后端 | Spring Boot 3.5 · Java 21 · MyBatis · 三层架构（Controller / Service / Mapper） |
| 数据 | MySQL 8（ngram 全文索引）· Redis ×2 · MinIO 对象存储 |
| AI | Spring AI（OpenAI 兼容协议）· 自写 ReAct 循环 · RAG（嵌入存 MySQL，内存暴力余弦）· SSE |
| 安全 | JWT（access 30min + refresh 7d，Redis 存储）· BCrypt · 图形验证码 · 接口限流 · CORS 白名单 |
| 部署 | Docker Compose（MySQL / Redis ×2 / MinIO）· Nginx · systemd |

## 架构

```mermaid
flowchart LR
  B["浏览器 · Vue 3 SPA"] -->|"/api/v1"| A["Nginx / Vite 代理"]
  A --> S["Spring Boot 3.5<br/>Controller → Service → Mapper"]
  S --> M[("MySQL 8<br/>业务表 + ngram 全文索引 + 向量块")]
  S --> R1[("Redis · 6380<br/>token / 验证码 / 限流")]
  S --> R2[("Redis · 6379<br/>列表与计数缓存")]
  S --> O[("MinIO<br/>图片与文件")]
  S --> AI["Spring AI<br/>OpenAI 兼容协议"]
  AI --> E["Embedding 模型"]
  AI --> L["对话模型"]
```

## 关键决策

1. **RAG 不上向量库**：当前语料只有几十到几百个文本块，1024 维嵌入全量常驻内存，单次暴力余弦 1–2ms。为一个还没出现的规模引入外部向量库，要额外付密钥、网络、失效重试与数据一致性的成本，不划算。升级门槛写成可判定的数字（块数 > 2 万，或检索扫描 P99 > 50ms），届时 `KnowledgeService` 接口不变、只换实现。
2. **双 Redis 按淘汰策略分工**：6380 用 `noeviction` + AOF 存 token / 验证码 / 限流；6379 用 `volatile-lfu` 跑热点缓存。`maxmemory-policy` 是实例级的，混住会把 refresh token 卷进缓存淘汰池。
3. **服务层接口 / 实现分离**：`service/` 只放接口，`service/impl/` 放全部实现；调用方依赖接口，单测可以用 mock 替换邮件、限流、令牌等外部依赖。
4. **公开读、登录写**：游客可浏览与检索已发布内容，评论、发文、个性化与后台需要登录；文章三态 `DRAFT → PUBLISHED → ARCHIVED`，非 PUBLISHED 内容按「不存在」拒绝，不泄露存在性。
5. **AI 会话的越权与资源护栏**：会话摘要按 owner 隔离；SSE 断开后置取消标记，不再把用户没看见的回复写进对话历史、白跑模型调用。

## 开发方式：high-agent

本项目采用 **high-agent** 模式开发——AI 主 agent 带一个「没有代码上下文」的子 agent 团队：

- **主 agent（sola）**：持有完整代码上下文，负责设计、编码与文档，并按清单派发子任务
- **子 agent**：不预置实现上下文，只按具体检查清单做独立 review 与浏览器实测，回报文件位置、触发条件与最小修法
- **作者（alpha）**：定需求、划边界、拍板取舍，对每笔产出做最终验收

这样做是为了让 review 的人不共享实现者的假设：主 agent 看自己的代码有盲区，子 agent 从零读起，更容易发现「看着对、跑不通」的地方。项目规模不需要引入更重的跨会话 agent 编排，当前这套已经够用，也更容易调试。

本项目接受 AI 深度参与，但不接受「让 AI 生成整个项目」：边界、取舍与是否上线由作者决定，关键路径用单元测试与冒烟清单验证。

## 演示

> 完整实现代码私有，面试时可现场演示或临时授权查看。

- **在线演示**：待部署
- **架构与实现说明**：可现场演示（含后台、AI 对话、编辑器与数据层）

## 部署说明（脱敏）

- 依赖：JDK 21、Node 20+、Docker
- 中间件：Docker Compose 编排 MySQL / Redis ×2 / MinIO
- 后端：数据库、Redis、MinIO、JWT 密钥与模型 key 全部环境变量注入；`/api/v1` 前缀版本化
- 前端：`npm run build` 产物由 Nginx 托管；`/api` 反向代理到后端
- 真实部署运行在本地虚拟机内网，仓库不包含任何真实地址与凭据

## 仓库结构

```
betalog-showcase/
├── README.md
└── screenshots/      # 界面截图
```

## 说明

- 本仓库只放展示材料：架构说明、技术选型、关键决策、截图与部署说明
- 完整源码在私有仓维护；如面试需要，可现场演示或按约定临时授权查看
- 本项目同时是毕业设计，技术方案以真实可运行、可维护为目标，不做「企业级」演示包装

## 许可

本仓库的文档与截图采用 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)（署名-非商业-禁止演绎）；完整实现代码版权归作者所有。
