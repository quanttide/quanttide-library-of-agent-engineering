# WorkBuddy 连接器

> 连接器是把外部系统的能力接进 WorkBuddy Agent 的资产包：一个目录，里面写明 MCP 端点或命令行工具、凭证怎么收、以及教 Agent 怎么调用的 Skill。
> 本文的连接器资产格式来自本机 WorkBuddy 客户端缓存的市场目录（`~/.workbuddy/connectors-marketplace/`，632 个已上架连接器，2026-12-08 取）与已安装连接器的本地落地目录（`~/.workbuddy/connectors/`），逐条对照实际文件写成；开放平台后台入口、审核链路与提交动作属文档口径，本机无从验证，正文中标为「后台口径」。

## 四个入口，别走错

| 目标 | 入口 | 产物 |
|------|------|------|
| 上架 Connector 市场，供所有 WorkBuddy 用户授权后调用 | 发布管理 → 连接器 | 目录打包提交审核 → 上架 |
| 只给本企业用，不上架 | 企业控制台 → AI 资源管理 → 连接器管理 → 新建自定义连接器 | 组织内可用，成员不必各自配置 |
| 只在本机跑通 | 本机 `~/.workbuddy/` 配置 + 连接器管理页点信任 | 本地调试环境 |
| 反向：自己的应用去读 WorkBuddy 的账号、任务、积分 | 第三方接入 → Open API（OAuth 2.1） | `access_token` |

第四条与前面三条方向相反：它是你的应用拿用户授权去调 WorkBuddy，`client_secret` 只在创建时明文展示一次，不许放前端。两边都要调，属于开放平台里单独提合作意向的模式，不是同一个入口配两次。

## MCP 还是 CLI

一个连接器只能选一种，不能混。判断依据是已有能力形态：有 HTTP API 就写 MCP Server（市场里 543 个是 `mcp`，65 个是 `cli`）；只有跨平台命令行工具就包 CLI（Feishu 那类装好 CLI、声明 runtime、由 WorkBuddy 调 `init` / `auth`）；两样都没有，先别做连接器。

MCP 侧又分远程与本地：532 个 server 带 `url`（远程，`type` 实测有三种写法 `streamableHttp`、`streamable-http`、`sse`），35 个带 `command`（本地 `npx` / `node` 拉起，`type` 为 `stdio`）。

## 资产包结构

打包上报的目录（本机市场缓存里每个连接器一个目录，文件名与层级如下）：

```
my-connector/
├── connector-meta.json          # 目录元数据：名称、描述、示例、source、auth_mode
├── mcp.json 或 cli.json         # 二选一
├── token-schema.json            # 仅 auth_mode=token 时需要
├── icon.svg | icon.png          # 文件名固定 icon，扩展名不限
└── skills/{skill-name}/SKILL.md # 可多个子目录
```

打包后还会生成一份 `PACKAGING.json`（实际的 `binding_version`、`version`、每个文件的 `sha256` 与 `bytes`、`skill_sources` 里的上游仓库与 commit、CLI 版的 `runtime_channel` 安装源）。这份由工具生成，不手写。

### connector-meta.json

上架后编译进市场目录 `connectors.json`，实际出现过的字段：

| 字段 | 说明 |
|------|------|
| `id` | 连接器标识 |
| `name` / `name_zh` / `name_en` | 中英文名称 |
| `description` / `description_zh` / `description_en` | 中英文描述 |
| `source` | 全局唯一，kebab-case，建议与 MCP Server key 一致 |
| `type` | `mcp` 或 `cli` |
| `auth_mode` | `token`、`server-side`、`oauth`；无需认证则整个字段省略（632 个里 440 个省略） |
| `examples_zh` / `examples_en` | 给 Agent 与用户看的示例指令，2–5 条 |
| `visible_in` | 可见范围，实测值有 `internal`、`iOA`、`cloudhosted`、`selfhosted`、`plan:ultimate`、`plan:exclusive` |
| `version` / `minWorkbuddyVersion` | 版本与最低客户端版本 |

`server-side`（38 个）与 `oauth`（18 个）的认证细节不在 `mcp.json` 里，而在 connector-meta 的 `server_auth.auth_type`：动态注册填 `mcp_oauth`，预注册填 `oauth2_code`，`data.mcp_oauth.server_url` 一般与 MCP Server 对外地址相同。这一段本机包内没有留存，属后台口径。

### mcp.json

远程条目只要 `url` + `type` + `timeout`：

```json
{
  "mcpServers": {
    "my-server": {
      "type": "streamableHttp",
      "url": "https://<your-host>/mcp",
      "timeout": 30000
    }
  }
}
```

凭证走 `headers` 变量注入，值写 `${VAR}`，与 `token-schema.json` 的 `fields[].key` 对应（例如 `{"modao-token": "${MODAO_TOKEN}"}`）；env 型同样用 `${VAR}`。本地 stdio 条目多出 `command`、`args`、`runtime`（`{"type": "node", "version": ">=18"}`）、`env`、`disabledTools`。实测出现过的其他键：`preAuth`（取值 `cli`，先跑 CLI 授权再连）、`staticHeaders`、`staticEnv`、`npmRegistry`、`defer_loading`。

### token-schema.json

`auth_mode=token` 才有（134 个，数量与 `token-schema` 文件数一致），是用户填凭证的表单：

```json
{
  "title": "访问凭证",
  "title_en": "Access Token",
  "description": "填写 Bearer 令牌；凭证仅保存在本机 ~/.workbuddy 目录，不会上传云端。",
  "docUrl": "https://<how-to-get-token>",
  "docLabel": "如何获取令牌？",
  "fields": [
    {
      "key": "MY_TOKEN",
      "label": "访问令牌",
      "type": "password",
      "required": true,
      "placeholder": "在控制台生成后粘贴",
      "description": "用于 Authorization: Bearer 请求头"
    }
  ]
}
```

`type` 必须是 `password`，`docUrl` 给取凭证的文档地址，`required: false` 可做访客模式。

### cli.json

74 个 CLI 连接器共用一套动作声明，键按区段分：`runtime`（`{"type": "node", "version": ">=18"}`）、`init`（安装命令）、`versionCheck`（`command` + `minVersion`）、`auth`（按平台给命令，带 `authWaitForExit`、`authUrlDomain`、`authDeviceFlow`、`authQrModal`）、`status` / `statusMatch`（判定是否已登录）、`unAuth`（清理命令）、`authFailureCleanup`（`errorPattern` + `retry`）。每条命令都按 `darwin` / `linux` / `win32` 三平台分别写，Windows 侧常要多带 `.cmd` 与 exit code 判断。

### SKILL.md

`skills/{skill-name}/SKILL.md` 决定 Agent 能否正确调用。实测的言序连接器写法值得照抄：开头一段说明业务流程（查账号 → 建稿拿 `info_id` → 发布到草稿箱），一张工具总览表（工具名 / 用途 / 关键返回），再把「建稿后先停下复述、等用户确认再发布」写成硬规则并给例外条件。

## 本机落地与信任

装好或手配之后，本机目录长这样：

- `~/.workbuddy/connectors/default/mcp.json`：所有已安装连接器的 server 清单（key 形如 `connector:<source>`，带 `disabled` 开关）；
- `~/.workbuddy/connectors/skills/connector-<source>/SKILL.md`：随连接器下发的 Skill；
- `~/.workbuddy/connectors/<account-id>/connector-states.v3.json`：启用列表、`userDisabled`、加密的注入 token；
- `~/.workbuddy/mcp-approvals.json`：信任记录。当前为空对象，即一个都没信任。

凭据落在 `connector-states.v3.json` 与同目录 `.credentials.v3.json`，用 `.master.key` 做 AES-256-GCM 加密。这个目录不能单独删某个隐藏文件，重置只能走客户端的「解绑」，否则所有连接器都得重新授权。

新增条目后必须本人在连接器管理页点信任，再新建会话，浏览器 OAuth 才会被触发。不要在 `mcp-approvals.json` 里手写记录伪造信任。

## 联调卡点

远程连不上先分两层：本地起一个只监听 `127.0.0.1`、只有一个 `whoami` 只读工具、不连生产库的诊断 MCP，日志不记 token 与授权码。本地能连，问题就在 HTTPS、反代或业务登录接口；本地也失败，先查客户端对连接器的注册与回调兼容。

OAuth 后半段是主要卡点，按错误码分：

- `/token` 返回 400 `invalid_grant`：授权码被重复消费、PKCE verifier 不匹配、`redirect_uri` 与 `/authorize` 阶段不是字节级一致、`client_id` 或有效期不对；
- 带 token 请求 `/mcp` 返回 401：token 过期、scope 不足、`resource` / `audience` 与 discovery 元数据不一致、issuer 不匹配、Bearer Header 缺失；
- discovery 元数据里的 issuer、resource、端点地址三处必须一致。

上线前用两个权限不同的真实账号做交叉越权测试。

## 发布与审核（后台口径）

目录打包 → 提交 → 三道审核（安全扫描、AI 审核、人工抽检，官方口径约 7 个工作日）→ 通过后转「待发布」→ 点发布上架。上线后任何改动都要递增 `version` 重新提审。企业主体发布还要选服务类目（23 大类，选 1–5 个，部分类目需资质），发布范围可多选 WorkBuddy 市场或企业市场。

审核盯的安全红线：资产包里任何文件（含 Skill、示例）不得硬编码真实 token 或密钥；只申请业务所需最小权限；远程 MCP 必须 HTTPS；敏感字段用 `password` 类型；日志与错误信息不得输出完整凭证；授权失效要返回可识别的错误并引导用户重连。

「打包提交」这一步仍是人工动作，开放平台没有自动上传或自动提审接口。生成环节有官方 Connector Meta 工具（在线填表导出配置）可用。

## 与 Buddy 应用的关系

连接器是通道，Buddy 应用是把整条业务线做成工作台，两层。日后要升级成 Buddy 应用，内置连接器必须是支持 OAuth 认证的 MCP——用户首次进入应用、完成应用授权后会弹「绑定」，点了才跳 MCP OAuth 认证。从一开始就按 `server-side` 做，后面不用返工。
