# 项目状态 — 更新于 2026-12-07 · by Hermes · 对应日志 #001

> 这是**快照**，每次会话结束时重写受影响的小节；不要往这里追加历史（历史写在 LOG.md）。
> 开工前先读本文件，再 `git status` + `git log --oneline -15` 核对是否过期。
> 写"代码基线"而不是最新提交哈希——文档提交会让哈希立刻过期；精确 HEAD 以 `git log` 为准。

## 快照

- 项目：Rin（openRin/Rin 的个人 fork，`origin` = https://github.com/sol-long/Rin）
- 代码基线 v0.3.1（`a1b0c50`，2026-12-01）；其上只有交接机制的 docs 提交，无代码改动。分支 `main`，工作区干净
- 2026-12-07 clone 并 pull 到 fork 最新；fork 与上游 openRin/Rin 的差距未核对
- git 身份已配置（仅本仓库）：sol-long <79252851+sol-long@users.noreply.github.com>，来自已登录的 gh 账号

## 进行中（先 git status 核对）

- 无

## 阻塞 / 环境坑

- **bun 未安装**（不在 PATH，也不在 `~/.bun`）→ `bun dev`、`bun run check`、`bun run test:*` 全部不可用；`node_modules` 不存在，依赖未安装
- `.env` / `.dev.vars` 未创建（模板：`.env.example`）；无 `.wrangler/`，本地 D1 未初始化
- 没有 `upstream` remote，无法同步上游；需要时 `git remote add upstream https://github.com/openRin/Rin.git`
- 主机是 Windows + Git Bash (MSYS)：AGENTS.md 里的 Linux 路径仅作参考；`ln -s` 在这里实际是复制
- commit-msg hook 未安装。安装时注意：模板 `cli/templates/git-commit-msg.sh` 是 CRLF 换行，先转 LF 再复制到 `.git/hooks/commit-msg`；hook 只放行 `feat|chore|fix|docs|ci|style|test|pref:` 前缀，且提交前会跑 `bun check`
- Hermes 只在 cwd = `Rin/` 时加载 AGENTS.md（不看子目录和上级；20K 字符上限，当前约 13.5K）

## 仍然有效的决策（详情见 LOG）

- 交接机制三层分离：规则 = `AGENTS.md`（上游已有，不重复）/ 状态 = 本文件 / 历史 = `LOG.md` → #001
- 个人改动不写 `CHANGELOG.md`（上游发版日志）和 `docs/`（发布站点）→ #001
- 不建 `CLAUDE.md`：Claude Code ≥ v2.1.277 直接读 AGENTS.md；两者并存时它只读 CLAUDE.md，反而让 AGENTS.md 失效 → #001

## 待办

1. 安装 bun → `bun install` → 复制 `.env.example` 为 `.env` 并填写 → `bun run db:migrate` → `bun dev` 跑通（第一个真正任务，建议记为 #002）
2. 按需添加 `upstream` remote，核对 fork 落后上游多少

## 本机可用的验证命令

- 暂无（bun 未安装）。安装后可用：`bun run check`、`bun run test:client`、`bun run test:server`、`bun run format:check`
