# 芸编示例项目 · eng-doc-system 生成效果

这是一个**用 [`eng-doc-system`](https://github.com/PengCheng-H/yunbian/tree/main/skills/eng-doc-system) 真实生成的完整文档骨架**，不是手工编写的展示样例。它的用途只有一个：让你在 30 秒内看到"给项目补一套工程文档体系之后，仓库长什么样"。

> 本仓库里的文档大多带 `<!-- TODO -->`——这是刻意的。骨架负责"信息放哪、谁是真源、按什么工序走"，具体项目的内容由人按 TODO 填充。看结构，不要看占位符。

## 一眼看懂：它解决了什么

| 你可能会问 | 在这个仓库里看哪份 |
|-----------|------------------|
| AI 在我项目里能干什么、不能干什么？ | [`AGENTS.md`](./AGENTS.md) — 权限边界表、确认话术、DoD、版本抢占 |
| 每个诉求按什么顺序走、谁确认？ | [`docs/WORKFLOW.md`](./docs/WORKFLOW.md) — S0–S10 + S6.5 + S10-R、四道人门禁、热修旁路 |
| 16 类文档分别放哪、谁是真源？ | [`docs/README.md`](./docs/README.md) — 总索引 + 单一真源分工 |
| 我开业该先读哪几份？ | [`docs/README.md`](./docs/README.md) 里标了「必读两份」—— AGENTS.md + context.md |
| 老项目的旧文档怎么处理？ | [`docs/adoption/00-接入盘点.md`](./docs/adoption/00-接入盘点.md) — 判废四选项 + 代码反推 |
| 怎么知道该全面审一次了？ | [`docs/audit/01-审查台账.md`](./docs/audit/01-审查台账.md) — 触发判据 + 锚点 + 累积量 |
| 怎么在线看这些文档？ | [`docs/docsite/`](./docs/docsite/) — VitePress / MkDocs 配置骨架 |
| verify 报红灯怎么办？ | [troubleshooting.md](https://github.com/PengCheng-H/yunbian/blob/main/skills/eng-doc-system/references/troubleshooting.md) — 按症状给可执行排查命令 |

## 几个值得注意的设计

1. **`AGENTS.md` 是地图，不是手册**：它只放导航与硬规则，细节拆到 `docs/` 并指路；配合 `context.md` 合计控制在约 6000 token 内。行数挡不住 token 膨胀，所以 `verify_doc_system.py` 用两把尺子校验。

2. **版本信息分工**：`docs/versions/README.md` 有一张"信息 → 真源 → 读者"表，同一条信息只写一处。变更日志、版本归档、计划各有唯一落点。

3. **多 Agent 不抢号**：[`scripts/version-claim.sh`](./scripts/version-claim.sh) 用 git 远端的 non-fast-forward 当 CAS 锁——先占号再动工，不需要 Redis 或文件锁。`worktree` 共享 refs，不能替代占号，原因写在 `AGENTS.md` 里。

4. **周期审查（S10-R）**：每道门禁都是单版本视角，但腐化是累积的。S10 先判四类信号（版本数 / 提交量 / 代码增量 / 时间兜底）OR 任一命中，或强制信号命中，本次复盘即升级为周期审查。锚点只追加不篡改。

5. **视觉资源带硬约束**：`docs/assets/` 不只给目录名，还带微信小程序主包 ≤2MB 且不支持 SVG、前端 @1x/2x/3x、Android 密度桶等构建失败级的约束。

## 怎么复现

```bash
# 1. 安装 skill（用户级）
git clone https://github.com/PengCheng-H/yunbian.git
cd yunbian
./scripts/install.sh eng-doc-system

# 2. 在任意项目里生成同样的骨架
mkdir -p /path/to/your-project
python3 ~/.workbuddy/skills/eng-doc-system/scripts/init_doc_system.py \
  /path/to/your-project --name 你的项目名 --mode full --ui yes

# 3. 验收
python3 ~/.workbuddy/skills/eng-doc-system/scripts/verify_doc_system.py /path/to/your-project
```

生成后按 `docs/README.md` 的导航逐份填充 `<!-- TODO -->`。存量项目（已有旧文档）先跑 `init_doc_system.py --audit` 摸底，按 A1–A5 接入，不要直接覆盖。

## 生成参数

- skill 版本：`eng-doc-system 1.12.0`
- 生成命令：`init_doc_system.py --mode full --ui yes`
- 生成文件：70 个（含 `docsite/` 站点骨架与 `scripts/version-claim.sh`）
- 验收结果：0 错误（4 条 TODO 警告属正常，待项目方填）

---

**主仓库**：[PengCheng-H/yunbian](https://github.com/PengCheng-H/yunbian) · **方法论**：[skills/eng-doc-system/references/](https://github.com/PengCheng-H/yunbian/tree/main/skills/eng-doc-system/references) · **许可证**：MIT
