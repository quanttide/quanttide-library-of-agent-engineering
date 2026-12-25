# 量潮智能体工程配置库

QuantTide Library of Agent Engineering

各 AI 编程工具（Zed、OpenCode、Hermes）的配置参考文档。旨在为 `data/profile` 的维护提供官方文档依据。

## 目录

| 目录 | 工具 | 用途 |
|------|------|------|
| `zed/config.md` | Zed 编辑器 | settings.json 完整配置参考 |
| `opencode/config.md` | OpenCode | .opencode.json 配置结构 |
| `hermes/config.md` | Hermes | 终端 AI Agent 配置 |
| `hermes/session.md` | Hermes | Session 存储与上下文压缩机制（排查意图偏差用） |
| `deepseek-harness/index.md` | DeepSeek Harness (dsh) | DeepSeek 官方 agent harness 调研：架构、配置、工具目录 |
| `haystack/README.md` | Haystack | LLM 应用框架调研：RAG 流水线、组件与文档存储，Agent 记忆与检索增强参考 |
| `vicoa/index.md` | Vicoa | 开源 AI 编排器调研：多智能体并行编排（git worktree 隔离）、统一指挥台、多端协同与通知、BYO-key |
| `herdr/index.md` | Herdr | 终端智能体运行时调研：server/client 分离、PTY 持久化与跨机 attach、智能体状态识别与等待语义、socket API 与插件（qtcloud-agent 的主要参考框架） |
| `workbuddy/connector.md` | WorkBuddy 连接器 | 连接器资产包格式：mcp.json / cli.json / token-schema.json / SKILL.md 实测字段、认证三选一、本机落地与信任、OAuth 联调卡点、发布审核链路 |
| `clean-session-curate/index.md` | Clean Session Curate | 会话脱敏导出调研：目标目录归属可证判定、Capsule 匿名化七项、目标路径残留清扫与 ZIP 打包（session 脱敏，可考虑接入智能体云） |
| `hermes-mis/index.md` | Hermes MIS | Hermes 记忆插件调研：Memory-Index-Skill 四层记忆、Store 层写闸（唯一真正落在写路径上的拦截点）、索引行加 Skill 兜详情的违规解决、归档流水线与 chips-brain 耦合 |
