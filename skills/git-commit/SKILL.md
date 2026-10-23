---
name: "git-commit"
description: "Git 提交与推送通用规程：先弄清改动归属，按任务隔离分批提交（每个任务一个 commit），推送前自动变基。当用户要求提交/推送 git、编写提交说明、处理涉及多文件/多任务的提交、或需要变基/解决变基冲突时调用。"
whenToUse: "适用于任意 Git 仓库的提交与推送场景：用户要求提交/推送 git、编写提交说明、对多文件/多任务改动分批提交、变基或解决变基冲突。"
user-invocable: true
disable-model-invocation: false
---

# Git 提交与推送（通用）

> 本技能适用于任意 Git 仓库。执行前先确定仓库根目录（`git rev-parse --show-toplevel`），后续命令均在该目录执行。

## 铁律（先于一切）

1. **不自动提交**：仅当用户明确要求「提交/推送到 git」时才执行；任务完成默认只汇报改动清单。
2. **禁止 force-push**：任何情况下不执行 `git push --force`；冲突无法解决时停下向用户报告。
3. **提交前必须弄清改动**：先 `git status` + `git diff --stat`，必要时 `git diff` 看内容，判断每个文件属于哪个任务，**禁止盲提交**。
4. **尊重仓库既有惯例**：提交信息风格、分支策略以当前仓库为准；不确定时先看 `git log --oneline -10` 归纳惯例，仍拿不准就询问用户。

## 第 0 步：弄清仓库上下文

```bash
git rev-parse --show-toplevel             # 仓库根目录
git remote -v                             # 远程地址（origin 为主）
git symbolic-ref --short HEAD             # 当前分支
git symbolic-ref refs/remotes/origin/HEAD --short   # 远程默认分支
git status -sb                            # 分支与远程的 ahead/behind 关系
git log --oneline -10                     # 近期提交信息风格
```

- 默认分支不写死：优先读 `refs/remotes/origin/HEAD`；不存在则用 `git ls-remote --symref origin HEAD` 判断 `master`/`main`，仍不确定时询问用户。
- 当前分支若不是默认分支，提交后是否推送、推送到哪，先与用户确认。

## 第 1 步：摸底

```bash
git status          # 改动文件清单（含 ?? 未跟踪文件，注意甄别）
git diff --stat     # 每个文件改动量
git diff            # 有疑问时看具体内容，判断文件归属
```

## 第 2 步：按任务切割

- 按**路径/业务域/改动内容**聚类：同一功能的文件属于同一任务（如「文案修复」= 多个页面文案文件；「工具链」= `package.json` + lock + 类型修复）。
- 摸不清某个文件属于哪个任务时，停下来向用户说明，不擅自归并。

## 第 3 步：逐个任务提交（一个任务一个 commit）

```bash
git add <任务A的文件…>       # 只 add 该任务的文件
git diff --cached --stat     # 核对暂存区只包含任务 A
git commit -m "type(scope): 任务A标题" -m "- 要点1" -m "- 要点2"
# …任务 B、C 重复以上三步（每个任务独立 commit，历史清晰）
```

- 标题风格优先遵循当前仓库惯例（从 `git log` 归纳）；无明确惯例时用 Conventional Commits：`type ∈ feat / fix / chore / docs / refactor / style / test / perf / build / ci`，`scope` 用模块或目录名（如 `site`、`admin`、`api`、`web`），要点用多个 `-m` 追加。

## 第 4 步：推送前自动变基

```bash
git fetch origin
git rebase origin/<默认分支>   # 远程有新提交时自动变基，保持线性历史
git push origin <当前分支>
```

## 第 5 步：收尾确认

```bash
git status -sb                # 分支应与远程默认分支同步（无 ahead/behind）
git log --oneline -5          # 确认本次提交已推送（远端最新 hash 一致）
```

## 变基冲突处理

```bash
git status                    # 查看冲突文件
# 手动解决冲突后：
git add <已解决的文件>
git rebase --continue         # 继续变基；再冲突则重复上述两步
git push origin <当前分支>
```

无法解决的问题（如语义冲突拿不准）立刻停下，向用户说明冲突内容与选项，**不要 force-push、不要乱改他人代码**。

## 注意事项

- **不要提交的内容**：临时/构建产物目录（如 `.temp/`、`dist/`、`stats.html` 等）、本地工具配置（`.dsh/`、`.agents/` 等技能目录，视仓库跟踪状态而定，一般不入仓）、被 .gitignore 忽略的规则文件（如 `AGENTS.md`）。拿不准时用 `git check-ignore <path>` 确认。
- 本机 shell 为 PowerShell：同一命令行内多个命令用 `;` 分隔，**不支持 `&&`**。
- 推送时 git 对未加密 HTTP 远程会输出 warning（`use of unencrypted HTTP remote URLs`），属正常提示，不影响推送成功；PowerShell 可能因此返回 exit 1，需以 `git push` 输出中的实际推送结果（如 `<branch> -> <branch>` 行）为准判断成功。
- 提交前如改动涉及代码/前端，建议先跑项目已有的静态检查（类型检查 / lint / 测试）再提交。
- 提交完成后检查是否有构建产物或临时文件被误 add：若出现，`git rm --cached` 后重新提交对应任务。

## 交付汇报模板

提交完成后向用户汇报：提交清单（每个 commit 的 hash + 标题 + 涉及文件数/路径归组）、是否推送成功、与远端默认分支的同步状态。未推送则明确告知「已提交未推送」。
