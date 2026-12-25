# Hermes MIS (Memory-Index-Skill)

> 把 Hermes 的扁平记忆升级成「记忆只做索引、正文进 Skill」的两层引擎，并用代码级写闸强制这条口径——超长、结构化、死引用、凭据类的写入在落盘前就被拒掉。
> 开源仓库：<https://github.com/FSWei/hermes-mis>（MIT，2 stars / 0 forks，2026-06-28 建立，最后推送 2026-11-29）
> 本文依据 master `25fd85a`；`plugin/plugin.yaml` 写 `version: 3.1.0`，README 自称 v4、正文又称 v2.1——版本口径三处不一致，引用时按提交号。
> 本机核对对象：Hermes Agent v0.22.5+1862.g11a7535.dirty（`~/.hermes/hermes-agent`）。

## 是什么

一个 MemoryProvider 插件：`memory.provider: mis` 之后接管 Hermes 的记忆存储，把原来一份扁平的 MEMORY.md／USER.md 换成四层。它的主张写在仓库描述里——Memory as index, Skill as storage, SOUL as rules：模型每轮读到的是短索引行 `§项目名：详见 skill xxx`，知识本体留在 Skill 文件里，且由代码而不是提示词来执行这条规则。

与「写个提示词劝模型少写点」的区别就在这里：它的拦截发生在 `MemoryStore.add` 上，拦下来的写入返回 `success: false` 加一组结构化 `suggestions`，模型拿到的是失败本身。

## 四层

- Layer 1 活跃层：MEMORY.md / USER.md，每轮注入系统 prompt，只该放短索引行。
- Layer 0 注册表：`<hermes_home>/registry.json`，存有生命周期的实体（项目、服务器、设备、账号，`type` 不限），每轮只注入 ≤8 行摘要，完整查询走 `mis` 工具。边界规则写在注释里：实体进注册表、知识进 Skill、偏好进 memory／contract。
- Layer 2 归档层：溢出条目自动归到 `skills/memory-archive/references/archived-entries.md`（用户侧是 `user-archive`），可跨四层关键词搜索。
- Layer 3 深归档：`skills/deep-archive`，只写不改，归档里 30 天没人认领的条目自动下沉。

限额默认 2200／1375 字，与 Hermes 自带默认值一致；归档文件超 500KB 触发压缩。

## 写闸装在哪一层

这是全仓最值得看的一段，因为它是一次失败的修法留下的结论。v3 的做法是挂 `pre_tool_call` 钩子，但插件代码注释与 README 都承认：在 Hermes 0.23 上那扇门根本没关——`memory` 是 agent-loop 的内联工具，不经过 `pre_tool_call`，provider 注册的同名 schema 会被核心工具名单过滤，`on_memory_write` 又只是写后回调。

现在的做法是在 Store 层套壳：`_install_store_gate()` 幂等地替换 `MemoryStore.add` 与 `apply_batch`，类上打 `_mis_brain_gate_installed` 标记，provider 的 `__init__` 里再兜一次底。放行后由原生 MemoryStore 落盘，成功后再补一条审计。

本机核对过这三条前提在 v0.22.5 上成立：

- `model_tools.py:600` 的 `_AGENT_LOOP_TOOLS = {"todo_list", "memory", "session_search", "delegate_task"}`，`memory` 确实在内联循环里；
- `toolsets.py` 的 `_HERMES_CORE_TOOLS` 列着 `memory`，所以 provider 不能接管这个名字，MIS 注册的工具叫 `mis`；
- `MemoryStore` 已搬进 `tools/memory_tool_store.py`（`:177`），`tools/memory_tool.py:43` 再导出，MIS 那句 `from tools.memory_tool import MemoryStore` 仍指向同一个类；`_mutate` 在 `memory_tool_store.py:350`，MIS 想在写盘口套跨宿主锁的继承点也在。

## 工具

注册的工具名是 `mis`（`SKILL.md` 里写的 `mis_check` 是旧名，与代码不符）。`action` 有七种：

- `check` 写前预检，`write` 直接追加一条（`target` 取 `memory` / `user` / `contract` / `scope`）；
- `status` 用量与归档统计，`search` 跨层关键词搜，`archive` 手动归档一条；
- `resolve` 处理被拦下的写入（`pending_id` + `choice`，四种决策：`match_skill` / `create_skill` / `shorten` / `force`），选前两种时详情落到 Skill 的 `references/memory-overflow.md`，活跃层只留一行索引；
- `registry` 管实体，`op` 取 `list` / `add` / `update` / `remove` / `dashboard`，`dashboard` 生成静态面板到 `<hermes_home>/registry.html`。

被拦的写入会进 system prompt 的提醒块，每条带上候选处理方式；写入策略不在提示词里，在判定里。

## 策略规则

| 内容 | 处置 |
|:--|:--|
| 索引行 `§name：详见 skill xxx`（且引用存在的 Skill） | 放行 |
| 50 字以内 | 放行（硬规则先判：凭据、IP、端口、死引用短也一样拦） |
| 50–200 字、无结构化内容 | 放行，150 字以上附建议 |
| 超过 200 字 | 拦 |
| 列表、步骤、表格这类结构化内容 | 拦 |
| 领域细节（IP、端口、密钥、schema） | 拦 |
| 指向不存在 Skill 的引用 | 拦 |
| 与已有条目字符二元组 Jaccard 相似度 > 0.6 | 拦，附合并提示 |

「死引用」的判定会按分类目录两层去核（分类下的 skill 不能因为不在扁平路径里就判成死引用），这条是 2026-09-24 修过的。

## 判定引擎与 chips-brain 的耦合

规则有两份实现：Python 内置一份，另一份是作者自研 chips-brain 的 `brain.js`（同 `policy.js` 还给 DeepSeek Harness 用）。`MIS_ENGINE` 三档：

- `auto`（默认）——装了 brain.js 就只认它，判不了就拒写，不回退；
- `external`——要求 brain.js，不可用时 fail-closed；
- `builtin`——只跑 Python 策略，不 shell out。

另有 `MIS_BRAIN_DISABLE=1` 强制内置路径（测试／离线）、`BRAIN_ROOT`／`BRAIN_BIN` 指脑目录、`NODE_BIN` 指 node。两份实现的一致性由 `tests/conformance_vs_brain.py` 拿 10 条共用向量对照。

部署上这是最重的一处耦合：`_infer_brain_root()` 默认找 `~/agent-brain`，代码里还留着 `D:\agent-brain\.brain\lock` 这把与 DSH 共用的写锁，以及 WSL 里退回 `/mnt/c/Program Files/nodejs/node.exe` 的分支——都是 Windows + WSL 环境长出来的。README 有一句自白：2026-11-24 在 WSL 上实测 node 不在 PATH，判定一直在抛异常并静默。

作者自己的部署口径也记在这里：检测到 chips-brain 就走「brain 判不了就拒」的瘦身路径，只有裸装 hermes-mis 的开源用户才吃内置策略。

## 归档流水线

`scripts/archive-classify.py` 只做收集不做判断：读两个归档文件、筛出超 30 天的条目、扫 Skill 索引，吐 JSON 给 agent 分类。分类逻辑是本地 cron job 里的提示词（`docs/cron-setup.md` 给全了），每周一 03:00 跑一次。脚本把 `profiles/chips` 写成兜底 profile 名，换 profile 要改。

## 安装

```bash
hermes plugins install FSWei/hermes-mis
hermes plugins enable mis
hermes memory provider mis
```

配置写在 `~/.hermes/config.yaml` 的 `memory.provider: mis`，`hermes memory status` 应显示 `Provider: mis ← active`。插件目录按 profile 隔离（`~/.hermes/profiles/<profile>/plugins/mis/`）。同一个时刻只能有一个 provider——`mis` 会整个替掉原生存储。

## 已知边界与坑

作者自报的：写入只过 `check`，审计在 DSH 与 CLI 路径才完整（现在补了写后 `_brain_audit`，但那是尽力而为）。`SKILL.md` 里「`append_entry()` 没有去重、重复迁移会重复」的说法与代码不符——代码已经有 `_archive_has_entry` 与去重跳过日志，那节文档是旧的。

我读下来的：三处版本口径互相矛盾；旧文档（v3 的 `mis_check`、`pre_tool_call` 拦截）与实现不同步，只能按代码和提交号引；跨宿主写锁与 brain.js 默认路径绑在 Windows／WSL；仓库体量小（单作者、2 stars、0 forks、无外部评审），策略一旦拦错只能靠 `MIS_ENGINE=builtin` 或卸载退回。

## 对量潮 Hermes 侧的可用性

口径上它把我们要的东西做成了代码：我们本来就有「记忆只留每会话必须成立的、正文进 profile 与 skill」这条约定，它让这条约定在写入那一刻生效，而不是靠自省。四层里的注册表那层也补上了我们缺的一块——有生命周期的实体（项目、服务器、账号）现在混在记忆与 skill 之间，没有归处。

不建议整包采用，三条理由：一是我们记忆常数贴着上限，200 字以上一律拦意味着现有条目得先改写成索引行，这是一件独立的事；二是写闸的真实判据在 `auto` 档交给了 chips-brain，我们的部署没有它，落到 `builtin` 就等于只吃一份未被他人在生产里跑过的 Python 策略；三是它自带每周分类 cron，而我们的治理顺序是先手工跑出定型判据再谈定时。

可以先抄的两处：Store 层套壳是唯一真正落在 Hermes 写路径上的拦截点（本机 `memory_tool_store.py` 已核实），要自己做写闸就照这个点挂，不要再试 `pre_tool_call`；`§索引行 + skill references 兜详情` 的解决动作（四种决策）可以直接当交互设计范本。

## 参考资料

- 仓库：<https://github.com/FSWei/hermes-mis>（`README.md` / `README.zh-CN.md` / `SKILL.md` / `plugin/__init__.py` / `scripts/archive-classify.py` / `docs/cron-setup.md`）
- 本机 Hermes 正本：`~/.hermes/hermes-agent/model_tools.py`、`toolsets.py`、`tools/memory_tool.py`、`tools/memory_tool_store.py`
