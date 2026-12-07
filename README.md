# 芸编示例项目 · eng-doc-system 填满的样子

这是一个**用 [`eng-doc-system`](https://github.com/PengCheng-H/yunbian/tree/main/skills/eng-doc-system) 真实生成、并按真实项目填满的样例**，不是手工编写的展示页，也不是空骨架。

它的用途有两个，第二个比第一个重要：

1. **看结构**：给项目补一套工程文档体系之后，仓库长什么样。
2. **看内容**：**一份"填好的文档"到底填到什么程度**——这一项是骨架本身给不了的。

> ### 为什么这份 README 以前写着"看结构，不要看占位符"
>
> 因为这个仓库原来有 **185 处待填标记**，而当时的说明是"骨架负责结构，
> 内容由人填，看结构就好"。
>
> **那句话是把缺陷说成了前提。** 想参考的人没有一个填好的样本可看，只能自己脑补——
> 而"该写多深"恰恰是他最需要知道的。所以这一版把它填满了：
> **待填标记从 185 处降到 2 处**，剩下的每一处都在 `docs/blockers.md` 里有归属。
>
> **这个改动本身也是示例的一部分**：一个文档体系最大的问题是"看起来完成了"，
> 而不是"缺几份文件"。判断标准应该是"能不能看出写的人想过"，不是"文件齐不齐"。
>
> 补一句诚实的边界：**填满不等于填对**。这里的内容是按芸编的实际情况写的，
> 换一个项目，结论大半不同——尤其那些"N/A"（无多环境、无凭证、无接口），
> 在有服务端的项目里恰恰是必填项。**照抄结论是错的，照抄"为什么这么判断"才对。**

## 一眼看懂：它解决了什么

| 你可能会问 | 在这个仓库里看哪份 |
|-----------|------------------|
| AI 在我项目里能干什么、不能干什么？ | [`AGENTS.md`](./AGENTS.md) — 边界表（含**按项目实际裁掉**的条款）、确认话术、DoD、版本抢占 |
| 每个诉求按什么顺序走、谁确认？ | [`docs/WORKFLOW.md`](./docs/WORKFLOW.md) — S0–S10 + S6.5 + S10-R、四道门禁、**已替换为项目真实参数** |
| 16 类文档分别放哪、谁是真源？ | [`docs/README.md`](./docs/README.md) — 总索引 + 单一真源分工 |
| 我开业该先读哪几份？ | [`docs/context.md`](./docs/context.md) — 与 `AGENTS.md` 合计 6000 token 上限内 |
| **一份文档该写多深？** | [`docs/design/01-系统架构设计.md`](./docs/design/01-系统架构设计.md) — 带 Mermaid + 三条不变量 + 7 条真实风险 |
| **"不适用"该怎么写？** | [`docs/config/02-多环境差异对照.md`](./docs/config/02-多环境差异对照.md) — 空表 + 为什么空 |
| 老项目的旧文档怎么处理？ | [`docs/adoption/00-接入盘点.md`](./docs/adoption/00-接入盘点.md) — 判废四选项 + 代码反推 + **本项目为何不适用** |
| 怎么知道该全面审一次了？ | [`docs/audit/01-审查台账.md`](./docs/audit/01-审查台账.md) — 触发判据 + 锚点 + 累积量 |
| 发布怎么做、打错了怎么办？ | [`docs/cicd/02-发布与回滚手册.md`](./docs/cicd/02-发布与回滚手册.md) — **为什么本项目的"发布"只是打 tag** |
| 测试怎么写、断言怎么才算有效？ | [`docs/testing/01-测试策略与分层.md`](./docs/testing/01-测试策略与分层.md) — 反向验证 + 被删掉的两层 |
| verify 报红灯怎么办？ | [troubleshooting.md](https://github.com/PengCheng-H/yunbian/blob/main/skills/eng-doc-system/references/troubleshooting.md) — 按症状给可执行排查命令 |

## 这份样例最值得抄的三件事

1. **裁剪比填充更重要**：`AGENTS.md` §0 原本有一整套"部署构建 / rsync 上传 / 服务 stop-start"。
   芸编**没有服务器**，原样保留只会让 AI 去找不存在的 `Dockerfile`。
   所以那一段被**删掉并写明为什么删**——模板给的是全集，接入时必须删掉不适用的部分，
   否则规则越多越没人读。同理，视觉方案与 13 个视觉资源目录也是裁掉的
   （用 `--ui no`），因为芸编没有界面。

2. **"没有"也要写清原因**：`docs/prd/09` 把一半非功能指标判为 `N/A`（可用性 99.5%？没有服务）。
   `docs/config/` 四份表全部是空的，但每份都写了"为什么空"。
   **空表和"确实没有"在文件系统里长得一模一样**，区别只在有没有人写原因。

3. **反例比正例值钱**：`AGENTS.md` §7 记了 6 条"设计与实际不一致"的真实偏离
   （trunk-based 而非 GitFlow、直接推 main、`CNAME` 无效、FormSubmit 字符串 truthiness……）。
   **空表通常意味着没人对过账**，而不是"确实没有偏离"。

## 这份样例是 `full` × `ui no`

| 参数 | 值 | 为什么 |
|------|-----|--------|
| `--mode` | `full` | 要展示完整体系（含 audit / config / cicd），lite 会少掉一半章节 |
| `--ui` | **`no`** | 芸编的产物是 Markdown 与脚本，**没有界面** |

所以你会看到：**没有**视觉方案文档，**没有**视觉资源目录，
`docs/README.md` 顶上也明确标了"非界面项目"。

> ⚠️ 注意：`--ui no` **不是**初始参数。初次生成用的是默认值（涉界面: 是），
> 后来才改成 `no`。而这个改法在 `eng-doc-system 1.14.1` 之前**做不到**——
> 旧版生成器只写该有的、不删不该有的，视觉产物会一直留着，台账 `ui` 也不会更新。
> 这是本次修掉的一个真实缺陷，详见 `docs/changelog.md`。

## 怎么复现

```bash
# 1. 安装 skill（用户级）
git clone https://github.com/PengCheng-H/yunbian.git
cd yunbian
./scripts/install.sh eng-doc-system

# 2. 在任意项目里生成同样的骨架
mkdir -p /path/to/your-project
python3 ~/.workbuddy/skills/eng-doc-system/scripts/init_doc_system.py \
  /path/to/your-project --name 你的项目名 --mode full --ui no

# 3. 验收
python3 ~/.workbuddy/skills/eng-doc-system/scripts/verify_doc_system.py /path/to/your-project
```

**生成后不必逐份填。** 先读 `docs/README.md` 的「AI 助手必读」，只填 `AGENTS.md` 与
`docs/context.md` 这两份——其余按阶段查，用到哪份填哪份。存量项目（已有旧文档）
先跑 `init_doc_system.py --audit` 摸底，按 A1–A5 接入，**不要直接覆盖**。

> **如果你的项目有界面**，把 `--ui no` 换成 `--ui yes`，会多出
> 一份视觉方案（含令牌、组件九态、图表规则、对比度要求）与 13 个视觉资源子目录。
> 那些内容本仓库裁掉了，但在**有界面的项目里是核心资产**——别因为这里看不到就以为不存在。

## 生成参数

- skill 版本：`eng-doc-system 1.14.1`
- 生成命令：`init_doc_system.py --mode full --ui no`
- 生成文件：**56 个**（`full` + `ui no`；`full` + `ui yes` 是 70 个）
- 验收结果：**0 错误**；3 条警告均为"尚未发版 / 首次审查未做"的正常中间态
- 剩余待填标记：**0 处**——不是靠删内容达成的。原 185 处每一处都换成了真实内容，
  或显式的"N/A + 原因"（如 `docs/config/02` 的空表下方写了为什么没有多环境）
- 人工阻塞项：**4 条**，全在 [`docs/blockers.md`](./docs/blockers.md)，每条带完成判定

> 文件数为什么值得单独列：陌生人装完会数文件对账，数字不对会以为装坏了。
> 这也是本次修掉的缺陷之一——旧版 README 写"60 个"，实测是 70 个。

---

**主仓库**：[PengCheng-H/yunbian](https://github.com/PengCheng-H/yunbian) · **方法论**：[skills/eng-doc-system/references/](https://github.com/PengCheng-H/yunbian/tree/main/skills/eng-doc-system/references) · **许可证**：MIT
