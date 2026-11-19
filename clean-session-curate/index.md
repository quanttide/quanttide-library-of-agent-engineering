# Clean Session Curate

> Clean Session Curate 是一个 agent skill：在本机按「目标目录」找出属于它的编程智能体会话，匿名化后打成一个可上传的 ZIP，原始会话文件全程不动。
> 开源仓库：<https://github.com/linmou/clean-session-curate>（JavaScript，**仓库没有 LICENSE 文件**，0 stars / 0 forks，2026-08-08 建仓、2026-08-10 最后推送，共 24 次提交）
> 脱敏引擎：[Capsule](https://github.com/endorhq/capsule) 1.0.0（Apache-2.0，npm `@endorhq/capsule@1.0.0`，2026-02-11 发布，11 stars，仓库最后推送 2026-03-13）
> 本文依据其 main 分支 `e0edc8f`（2026-08-10）；Capsule 匿名化选项依据其源码 `packages/cli/src/anonymize.ts`。

## 是什么

它不是一个常驻服务，而是一个按 skill 规范组织的仓库：一份 `SKILL.md` 写工作流，四个 Node 脚本各做一件事（合计 475 行），四个 `node --test` 测试文件覆盖它们（798 行），外加给 Codex 用的 `agents/openai.yaml`。装法是把仓库克隆到用户级技能目录（Claude Code 的 `~/.claude/skills`、Codex 的 `$CODEX_HOME/skills`、OpenCode 的 `~/.config/opencode/skills`），没有安装器、没有二进制文件。

它回答的问题是：**要把某个目录下的会话发给别人看，怎么保证发出去的那份里既没有别人的会话，也没有自己的路径与身份。**

## 流程

五步，全部在本机完成：

| 步 | 动作 | 执行者 |
| :-- | :-- | :-- |
| 1 | 定目标目录：显式指定即确认；未指定且 Git 可用时问一句「用当前仓库 `<path>` 吗」。选定前不开始发现 | skill |
| 2 | 环境准备 `npm run build`：查 Node 20+、npm、`zip`/`unzip`（Windows 查 PowerShell `Compress-Archive`），缺 Capsule 就 `npm ci --ignore-scripts` 装锁定的 1.0.0，然后跑全部测试 | `scripts/prepare_environment.mjs` |
| 3 | 只读发现会话，输出 `target`、`sessions`、`skipped` | `scripts/find_repo_sessions.mjs` |
| 4 | 人确认一次：`Found N target-folder sessions. Create cleaned upload copies?`——之后才允许读源文件 | skill |
| 5 | Capsule 导出 → 清扫路径残留 → 写 `manifest.json` → 打包 ZIP | `scrub_export_paths.mjs`、`package_export.mjs` |

发现的会话根目录是硬编码的四个：`~/.claude/projects`、`~/.codex/sessions`、`~/.copilot/session-state`、`~/.gemini/tmp`。装了 OpenCode 时再走它的只读命令 `opencode db path` 与 `SELECT id, directory FROM session` 拿 `sessionId`，不读也不复制数据库与 WAL 文件；查询超过 64 MiB 就跳过 OpenCode，不阻塞原生发现。

## 归属要「可证」

只导出能证明属于目标目录的会话，判据按 harness 分：

| 会话 | 归属判据 |
| :-- | :-- |
| Claude Code | 前 10 条内存在 `sessionId` 且类型为 `user` / `assistant` / `file-history-snapshot` 的记录里的 `cwd` |
| Codex | `session_meta` 且 `originator` 含 codex 的 `payload.cwd` |
| Copilot | `session.start` 的 `data.context.cwd` |
| Gemini | 文件里 `projectHash` 精确等于目标目录（或其 `realpath` 规范路径）的 SHA-256 |
| OpenCode | `session.directory` 落在目标目录内 |

`cwd` 的判定是词法路径与规范路径两份都查、按路径段比对，符号链接跳不出去；`cwd` 缺失或目录不存在时退回词法包含。Gemini 的格式里没有可还原的 `cwd`、只有哈希，所以只认精确匹配，并排除子目录里启动的 Gemini 会话。证不出归属的进 `skipped`，不导出。

发现阶段只读，不写任何源文件。

## 两道清洗

**第一道是 Capsule 的匿名化菜单**，`Select all` 等于七个开关全开（源码 `ANONYMIZE_OPTION_LABELS`）：

| 开关 | 效果 |
| :-- | :-- |
| `removeToolOutputs` | 移除工具调用输出 |
| `maskFilePaths` | 遮蔽文件路径 |
| `removeFileContents` | 移除文件内容 |
| `removeThinking` | 移除思考块 |
| `removeSystemMessages` | 移除系统消息 |
| `removeTokenUsage` | 移除 token 用量 |
| `maskGitInfo` | 遮蔽 git 信息 |

路径遮蔽的结果形如 `/Users/alice/project/src/app.ts` → `/project/src/file1.ts`，私有分支 → `branch-1`，仓库 URL → `https://github.com/user/repo-1.git`。

**第二道是自己的 `scrub_export_paths.mjs`**：Capsule 管通用隐私，不管「我们这个目标目录」的残留。它把导出的 JSON/JSONL 解开，对解码后的字符串值与对象键替换目标目录的词法路径与规范路径，连同正反斜杠变体、Windows 大小写变体一起；只要有一份导出格式坏了或还留着路径变体，就什么都不写盘。

作者自己划的边界（README「注意事项」）：不保证所有隐私信息都被完全脱敏，Capsule 也识别不了直接写进普通对话文本的任意密钥或个人信息；导出内容敏感时，建议再让 Agent 独自查一遍。

## 输出

```text
session-export/
  <harness>_001.jsonl
  ...
  manifest.json
session-export.zip
```

编号是匿名连续号，转换来的会话保留**源** harness 的名字，而不是内部目标格式。`manifest.json` 只有六项：`format_version`、`session_count`、各 harness 计数、`ux_language`、`cleaning`（`capsule-select-all`）、`capsule_version`。`ux_language` 取清洗后会话的主导自然语言（BCP-47，判不出用 `und`）——Capsule 本身没有界面语言设置，这个标签是留给上传端或查看器的。清单里不含路径、ID、用户、仓库信息、转换路径、URL。

原始文件的保证：源文件绝不修改、不进导出目录、不进 ZIP；导出前后各核对一次源文件哈希；`.gitignore` 把 `node_modules/`、`audits/`、`session-export/`、`session-export.zip` 全挡在仓外。

## 边界与限制

- **没有许可证**：仓库无 LICENSE 文件，GitHub 也识别不到许可证，默认版权保留，**代码不能直接搬进我们的仓库**；能借鉴的是流程设计与 SKILL 写法。Capsule 是 Apache-2.0，可正常使用。
- **未经社区验证**：0 stars / 0 forks / 0 issues，24 次提交集中在 2026-08-08 至 08-10 三天，此后无更新（截至 2026-11-19）。CI 在 ubuntu/windows/macos 三平台跑 `npm run build`。
- **上游 Capsule 也停在 1.0.0**：2026-02-11 之后无新版本，仓库最后推送 2026-03-13；本技能锁死 `1.0.0`，Capsule 改格式即不兼容。
- **只按目录收**：别的目录、别的用户、别的机器上的会话一律不收，Gemini 还收不了子目录启动的会话。
- **三处要人点头**：目标目录（未显式指定时）、导出确认（固定问一次）、匿名化菜单里的 `Select all`。
- **不负责上传**：产出就是一个本地 ZIP。

## 与 qtcloud-agent 的关联

智能体云若要收集会话做偏离分析，可考虑把它接进来。可迁移的部分：

| 场景 | 说明 |
| :-- | :-- |
| 上传前的清洗出口 | 「本地清洗 → 打包 → 上传」的形态正好让原始会话不出本机，云端只收已清洗的归档 |
| 归属可证 | 证不出属于哪个目录就不收——这条与我们「判定只看证据」一致，比「默认全收再事后筛」安全 |
| 分层清洗 | 通用工具管通用隐私（路径、身份、工具输出），自家脚本管自家路径痕迹；两道各司其职，第二道有残留就整体不写盘 |
| 元数据最小化 | manifest 只留计数与语言标签，导出物的元数据本身不带信息 |
| 会话发现的根目录清单 | 四个硬编码根目录 + OpenCode 只读查询，是各家 harness 会话存储位置的现成参考 |

适用范围要认清：它发现的是**本机用户级**会话根目录，云端拿不到用户机器上的文件，所以它适合当客户端侧的步骤分发给用户/开发者，不适合云端直接抓取。接入前有两道门槛：许可证（无 → 只能借鉴流程，代码需自研或先取得授权）与稳定性（无社区验证、锁死上游版本）。

## 参考资料

- 仓库 README（中文）：<https://github.com/linmou/clean-session-curate/blob/main/README.md>、英文版 `README.en.md`
- 工作流定义：仓库内 `SKILL.md`（Discover → Unsupported Formats → Export 三节）
- Capsule：<https://github.com/endorhq/capsule>、npm `@endorhq/capsule`、在线查看器 <https://capsule.endor.dev>
