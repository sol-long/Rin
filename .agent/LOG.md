# 工作日志（只追加，最新在上）

> 每次会话结束追加一条，格式见 AGENTS.md「Agent Handoff Protocol」。条目控制在 15 行左右。
> 编号递增 #001、#002 …；STATE.md 用编号引用这里的决策。

## #001 · 2026-12-07 · Hermes (glm-5.4) · 分支 main · commit e195024（仅文档）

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
