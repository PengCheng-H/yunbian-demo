# 项目上下文快照 — 芸编示例项目

> 只写"现在是什么样"，不写流水账。每次 A/B 级改动后更新。

## 一、项目当前状态

**可分发状态**。当前版本 `repo-v1.1.31`，5 个 skill 全部可安装、可用：`eng-doc-system` 1.14.1、`release-ops` 1.0.0、`code-review` 1.0.0、`parallel-work` 1.0.0、`env-promotion` 1.0.0。

**无部署环境**——产物是 skill 包，不是服务；没有服务器、数据库、生产地址。分发方式是 `git clone` + `./scripts/install.sh`。

**近期重点**：把 `yunbian-demo` 从"空骨架"改成"填满的真实样例"。这一步已完成——
待填标记从 185 处降到 **0 处**，且不是靠删文件达成的（文件数 70 → 52 是裁掉了视觉产物，
因为芸编没有界面），每一处原 TODO 都换成了真实内容或"N/A + 原因"。

**同时修掉了两个真实缺陷**（`eng-doc-system 1.14.1` → 待发版）：
1. `--ui no` 重跑不清理上一次生成的视觉产物，台账 `ui` 也不更新——项目永远无法从
   "涉界面: 是"收敛到"否"。已加 `prune_stale_outputs()`，且**只删未改动的模板副本**，
   用户填过的文件一律保留。
2. 台账 `mode` / `ui` 只在 `--force` 时更新，导致 `--ui no` 重跑后 verify 仍按涉界面校验。
   已改为"调用方显式给了就更新"（`version` 仍只在 `--force` 时更新）。


## 二、已完成功能清单

| 模块 | 完成内容 | 落点 |
|---|---|---|
| 文档体系生成 | 70 个文件骨架、四种裁剪组合（full/lite × ui/no-ui）、`--force` 带备份 | `skills/eng-doc-system/scripts/init_doc_system.py` |
| 文档体系验收 | 16 项必备文件校验、占位符残留、断链、token 围栏、阶段技能注册表检查 | `skills/eng-doc-system/scripts/verify_doc_system.py` |
| 版本号抢占 | `claim`/`next`/`land`/`release`/`check`/`worktree` 六个动作，CAS 仲裁 | `assets/doc-kit/_root/scripts/version-claim.sh.tpl` |
| 跨宿主安装 | 9 个宿主落点、Trae 国内/国际版自动探测、`.install.json` 元数据 | `scripts/install.sh` |
| 单文件导出 | 给不支持目录结构的宿主导出（含 token 估算、Cursor `.mdc` 分片） | `scripts/portable.sh` |
| 发版 | 幂等 annotated tag、补推分支、Tag 与日期校验 | `scripts/release.sh` |
| 门禁 | 131 条断言，覆盖结构/语法/行为契约/端到端生成 | `scripts/verify.sh` |


## 三、待办与下一步

**P0**：示例仓库填满（进行中）｜核心模板 TODO 改成"合格判据 + 反例"
**P1**：Cursor `.mdc` 分片行数复测｜`portable.sh` 超大 skill 摊平实装验证

**明确不做**：Web UI（产物是给 AI 读的 Markdown）｜npm/pip 分发（目录结构即分发格式）｜第三方 Python 依赖（`git clone` 即用是硬要求）。

详见 [`note.md`](./note.md) 与 [`versions/planned/`](./versions/planned/)。


## 四、关键技术决策

| 决策 | 选择 | 原因（一句话） |
|---|---|---|
| 单文件还是多文件 | 多文件 + 条件块裁剪 | 一份文档塞两种形态必然两头不讨好；条件块让同一模板出四种产物 |
| 渲染方式 | 自研极简模板语法（双花括号变量 + 条件块） | 引入 Jinja2 就多一个依赖，而需求只有"替换 + 条件保留"两种 |
| 版本号仲裁 | git 远端的 non-fast-forward | 天然 CAS，不需要 Redis 或锁文件；且哈希即证明 |
| 校验器与生成器 | 分开两个脚本 | 生成器管"造"，校验器管"验"；合一会导致自己验自己 |
| 断言失败信息 | 必须能直接指路 | 写"出错了"等于让下一个人从零排查 |

详细的取舍过程见 [`architecture/adr/`](./architecture/adr/)。


## 五、Mock/未接入清单

| 项 | 现状 | 何时接 |
|---|---|---|
| Windows 宿主 | **未实测**，只有 macOS 与 Linux（CI ubuntu + macos） | 有 Windows 用户反馈时 |
| `trae` 国际版 | 仅做了路径探测逻辑，**未在真机验证** | 有国际版用户时 |
| `copilot` 单文件通道 | 已导出，未在真实 Copilot 环境验证生效 | 同上 |
| VitePress 站点 | 只生成配置骨架，未跑过真实构建 | 用户要在线看文档时 |


## 六、代码模块速查

> **不在这里重复目录树**——结构与职责见 `AGENTS.md` §2（单一真源）。本节只记"改哪里会连锁出事"，这是 §2 不承载的信息。

| 路径 | 改它的风险 |
|---|---|
| `init_doc_system.py` | **高**：改模板列表会连锁影响 README 的文件数断言与四种模式计数 |
| `verify_doc_system.py` | 中：加检查项可能让存量项目集体变红 |
| `scripts/verify.sh` | 中：`--strict` 用于 CI，任何新警告会让 CI 变红 |
| `scripts/install.sh` | **高**：路径写错会"rc=0 但装到 IDE 不看的位置"（静默失效） |
| `assets/doc-kit/**/*.tpl` | 高：改一个 `.tpl` 就可能让文件数断言红 |
| `version-claim.sh.tpl` | 中：CAS 逻辑出错会让两个会话抢到同一个号 |


## 七、验证命令

```bash
# 四道门禁（提交前必须全绿）
./scripts/verify.sh                    # 131 条断言，0 错 0 警
./scripts/test-install.sh              # 82 条，覆盖 9 个宿主落点
python3 scripts/verify-changelog.py    # CHANGELOG 结构
./scripts/test-version-claim.sh        # 占号行为契约（含并发）

# 严格模式（CI 用，警告即失败）
./scripts/verify.sh --strict

# 端到端：生成 → 验收（四种模式）
python3 skills/eng-doc-system/scripts/init_doc_system.py /tmp/demo --name 演示
python3 skills/eng-doc-system/scripts/verify_doc_system.py /tmp/demo
```

**没有** `npm test`、`make build`、`docker compose up`——本仓库无构建步骤、无服务。在找这些命令说明读错了项目类型。
