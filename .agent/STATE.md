# 项目状态 — 更新于 2026-12-07 · by Hermes · 对应日志 #002

> 这是**快照**，每次会话结束时重写受影响的小节；不要往这里追加历史（历史写在 LOG.md）。
> 开工前先读本文件，再 `git status` + `git log --oneline -15` 核对是否过期。
> 写"代码基线"而不是最新提交哈希——文档提交会让哈希立刻过期；精确 HEAD 以 `git log` 为准。

## 快照

- 项目：Rin（openRin/Rin 的个人 fork，`origin` = https://github.com/sol-long/Rin）
- 代码基线 v0.3.1（`a1b0c50`，2026-12-01）；其上只有 `.agent/` 交接机制的 docs 提交，无代码改动。分支 `main`，工作区干净
- 与上游已核对（2026-12-07，`gh api repos/openRin/Rin/compare/main...sol-long:main`）：已推送的 fork `main` 与 openRin/Rin `main` **完全一致**（identical / ahead 0 / behind 0）；上游 HEAD 仍是 `a1b0c50`，v0.3.1 之后没有新提交
- 本地 `main` 已与 `origin/main` 同步（2026-12-07 推送了 `.agent/` 文档提交）；精确 HEAD 以 `git log` 为准
- git 身份已配置（仅本仓库）：sol-long <79252851+sol-long@users.noreply.github.com>，来自已登录的 gh 账号

## 进行中（先 git status 核对）

- 无

## 阻塞 / 环境坑

- **本机不装 bun**（用户 2026-12-07 决定，不是待修的缺口）：bun 不在 PATH 也不在 `~/.bun`，`node_modules` 不存在 → `bun install` / `bun dev` / `bun run check|test|build` 在本机一律不可用。要本机跑开发必须先推翻这个决定
- 本机有 node v26.5.1 / npm 11.17.0 / git 2.56.1；wrangler 未单独安装（上游脚本走 `bunx wrangler`）
- `.env` / `.dev.vars` 未创建（模板：`.env.example`）；无 `.wrangler/`，本地 D1 未初始化
- 无 `upstream` remote；核对上游差距用上面的 `gh api ...compare`（已验证可用），需要 git 层面同步时再 `git remote add upstream https://github.com/openRin/Rin.git`
- 主机是 Windows + Git Bash (MSYS)：AGENTS.md 里的 Linux 路径仅作参考；`ln -s` 在这里实际是复制
- commit-msg hook 未安装。安装时注意：模板 `cli/templates/git-commit-msg.sh` 是 CRLF 换行，先转 LF 再复制到 `.git/hooks/commit-msg`；hook 只放行 `feat|chore|fix|docs|ci|style|test|pref:` 前缀，且提交前会跑 `bun check`（本机无 bun 会失败）
- Hermes 只在 cwd = `Rin/` 时加载 AGENTS.md（不看子目录和上级；20K 字符上限，当前约 13.4K）

## 仍然有效的决策（详情见 LOG）

- 交接机制三层分离：规则 = `AGENTS.md`（上游已有，不重复）/ 状态 = 本文件 / 历史 = `LOG.md` → #001
- 个人改动不写 `CHANGELOG.md`（上游发版日志）和 `docs/`（发布站点）→ #001
- 不建 `CLAUDE.md`：Claude Code ≥ v2.1.277 直接读 AGENTS.md；两者并存时它只读 CLAUDE.md，反而让 AGENTS.md 失效 → #001
- 本机不装 bun、不做本地运行验证；改动靠读代码 + 上游 CI → #002
- 核对上游版本用 `gh api .../compare`，不为此加 `upstream` remote → #002

## 待办

1. 上游出新版时用 `gh api repos/openRin/Rin/compare/main...sol-long:main` 看差距，再决定 merge / rebase
2. 需要本机跑 `bun dev` 时再装 bun（当前明确不装）→ 见「阻塞」第 1 条

## 本机可用的验证命令

- `git status --short --branch`、`git log --oneline -15`、`gh api repos/openRin/Rin/compare/main...sol-long:main`
- 项目自身的 `bun run check|test|format:check` 不可用（无 bun）

