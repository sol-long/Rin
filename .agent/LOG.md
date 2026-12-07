# 工作日志（只追加，最新在上）

> 每次会话结束追加一条，格式见 AGENTS.md「Agent Handoff Protocol」。条目控制在 15 行左右。
> 编号递增 #001、#002 …；STATE.md 用编号引用这里的决策。

## #002 · 2026-12-07 · Hermes · 分支 main · 本次 docs 提交（仅文档）

**目标**：修掉 STATE / LOG 中过期与不一致的信息；确认本机不装 bun
**结果**：完成
**做了什么**：重写 STATE 快照——上游差距从"未核对"改为已核对结论（identical）、"bun 未安装"改为按决定的常态、补齐待办（推送未推送的 docs 提交）；LOG #001 的 commit 字段由 `e195024` 更正为 `e195024` + `55236f2`（#001 正文写的是首个提交，实际入库在第二个）
**决策**：
- 本机不装 bun（用户决定）：不做本地运行/测试验证，改动靠读代码 + 上游 CI。原因：用户不需要在本机跑这个项目，装 bun 只是为验证而验证。
- 核对上游差距用 `gh api repos/openRin/Rin/compare/main...sol-long:main`，不为此加 `upstream` remote。
- LOG 保持"只追加"：不改 #001 正文，更正只补 commit 字段并在本条说明。
**验证**：`git status --porcelain` 空；`gh api ...compare` = `identical / ahead 0 / behind 0`；上游最新提交 `a1b0c50`（2026-12-01），v0.3.1 后无新提交。
**遗留**：`.env` / `.dev.vars` / `.wrangler` 未建；bun 未装（按决定，非缺口）。改完已推送到 `origin/main`。

## #001 · 2026-12-07 · Hermes (glm-5.4) · 分支 main · commit e195024 + 55236f2（仅文档）

**目标**：建立跨 agent / 跨会话的交接机制
**结果**：完成
**做了什么**：新建 `.agent/STATE.md`（状态快照）和本文件；`AGENTS.md` 末尾追加 "Agent Handoff Protocol" 一节；未建 `CLAUDE.md`（见决策）
**决策**：
- 三层分离：规则 = `AGENTS.md`（上游已有，不重复写）/ 状态 = STATE（每次会话重写）/ 历史 = LOG（只追加）。原因：下一个 agent 每次必读状态，但不必读全部历史；合在一个文件里会随时间没人读完。
- 放在 `.agent/` 并提交进仓库：上游没有该目录，合并上游零冲突；随仓库到任何机器、任何 agent。
- 个人改动不写 `CHANGELOG.md`（上游面向用户的发版日志，写进去既冲突又受众错误）和 `docs/`（Rspress 发布站点）。
- 不建 `CLAUDE.md`：Claude Code ≥ v2.1.277 直接读 AGENTS.md；两者并存时它只读 CLAUDE.md，反而让 AGENTS.md 失效。只有旧版本 / 读不到 AGENTS.md 的会话才需要一行 `@AGENTS.md` 的导入式垫片（来源：code.claude.com/docs/en/memory）。
**验证**：AGENTS.md 11,880 → 13,391 字符，低于 Hermes 20,000 字符上限；新文件均为 UTF-8。验收通过：全新会话未被告知文档位置，按协议自行读 STATE + `git status/log`，正确复述状态与下一步，并指出了 STATE 中过期的 HEAD 哈希（已改为记录代码基线）。
**遗留**：bun 未安装、依赖未装、.env 未建、无 upstream remote → 见 STATE.md「阻塞」「待办」
