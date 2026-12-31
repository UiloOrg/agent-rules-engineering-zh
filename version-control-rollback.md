---
name: engineering-version-control-rollback
description: '初始化或整理 Git 仓库、提交/分支/回滚、版本 tag 与密钥产物入库判断时使用。'
---

# 版本控制与可回滚

- 进入项目先检查 Git 工作区状态；未初始化时先 `git init`（默认分支 `main`），补好 `.gitignore` 并建立首个基线提交（用户要求的仓库初始化除外）。
- 改动前先 `git status` 与 `git log --oneline -10`；陌生仓库存在大量未提交改动时，先与用户确认基线（提交或 stash），不得直接大改。
- 一个提交只做一件事，信息写清“为什么”而非“改了什么”；禁止把无关改动、格式化噪声与功能改动混入同一提交。
- 提交前核对 `git status`、`git diff`、`git log --oneline -10`；只暂存预期文件，禁止 `git add -A`。
- 未收到用户当次明确的 commit/push/建 PR 指令时一律不提交（用户要求的仓库初始化除外）；禁止自动提交；不重写已推送或共享历史。
- 可回滚优先：已推送历史使用 `git revert`，禁止 `reset --hard` + 强推；本地未推送才可用 `reset` / `stash` 整理；重要节点打 tag 或创建备份分支。
- 破坏性操作（`reset --hard`、`clean -fd`、`rebase`、批量 `cherry-pick`）前先建分支、tag 或 stash，确认可恢复；禁止对他人分支强推。
- 密钥、凭据、构建产物与临时产物默认不入库；误提交产物用 `git rm --cached` 移出版本控制并补 `.gitignore`，不删除工作区文件。
- tag 与发布版本一一对应；tag 格式按项目发布约定（单包或 monorepo 多包）执行，回滚以 tag/提交为锚点。
