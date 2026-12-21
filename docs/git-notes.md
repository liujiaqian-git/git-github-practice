# Git 核心概念学习笔记

## 1. Git 与 GitHub

- **Git** 是分布式版本控制系统，在本地记录文件的每一次变化，可以离线提交、查看历史、切换分支。
- **GitHub** 是托管 Git 仓库的网站，在 Git 之上提供远端仓库、Issue、Pull Request、Actions 等协作功能。
- Git 提交保存在本机 `.git` 目录；只有 `git push` 之后，提交才会出现在 GitHub 远端仓库。

## 2. 四个区域

```text
工作区(Working Directory) --git add--> 暂存区(Index/Staging) --git commit--> 本地仓库(.git) --git push--> GitHub 远端仓库
```

- **工作区**：正在编辑的文件。
- **暂存区**：用 `git add` 挑选出来、准备放进下一次提交的改动。
- **本地仓库**：每次 `git commit` 生成的永久快照，每个提交都有唯一的哈希值。
- **远端仓库**：GitHub 上的仓库副本，通过 `origin` 等远端名称访问。

`HEAD` 指向当前所在的分支，分支名指向该分支最后的提交。切换分支时 HEAD 随之移动。

## 3. 常用命令速查

| 目的 | 命令 |
| --- | --- |
| 初始化仓库 | `git init` |
| 查看状态 | `git status -s` |
| 查看工作区改动 | `git diff` |
| 查看已暂存改动 | `git diff --staged` |
| 暂存全部改动 | `git add .` |
| 提交 | `git commit -m "说明"` |
| 查看历史 | `git log --oneline --graph --decorate --all` |
| 查看某次提交 | `git show <提交哈希>` |
| 查看配置 | `git config --list --show-origin` |

### 提交身份

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的 GitHub 邮箱"
```

提交记录会公开显示作者名和作者邮箱。在 GitHub 开启邮箱隐私保护后，可以把 `user.email` 改成 GitHub 提供的 `noreply` 地址。

### 撤销与回退要分清

- `git restore <file>`：丢弃工作区中尚未暂存的修改。
- `git restore --staged <file>`：把文件移出暂存区，保留文件内容。
- `git revert <提交>`：新建一次反向提交来撤销指定提交，适合已经共享的历史。
- `git reset --soft HEAD~1`：把最近一次提交退回暂存区，只适合尚未推送的本地历史。
- 已经推送到公共分支的历史不要随意 `reset --hard` 或强推。

## 4. 分支与合并

```powershell
git switch -c feature/study-plan   # 新建并切换到功能分支
git switch main                    # 回到 main
git merge --no-ff feature/study-plan -m "merge: 合入学习计划"
git branch -d feature/study-plan   # 合并后删除已无用的分支名
```

分支只是指向提交的可移动指针，创建分支的代价很小。`--no-ff` 会保留一次显式的合并提交，历史中能清楚看到分支曾经存在。

## 5. Git Worktree

工作树让同一个本地仓库同时检出多个分支，每个目录都有自己的工作区，却共享提交历史。

```powershell
git worktree add ../git-github-practice-wt -b hotfix/readme
git -C ../git-github-practice-wt status
git worktree list
git worktree remove ../git-github-practice-wt
```

适合一边保留当前分支的未完成工作，一边在另一个目录修复紧急问题。

## 6. 忽略规则

`.gitignore` 用通配符列出不应提交的文件，例如日志、虚拟环境和依赖目录。被忽略的文件不会出现在 `git status` 的未跟踪列表中，也不会被 `git add .` 加入暂存区。

```text
*.log
*.tmp
.env
node_modules/
```

`git check-ignore -v <文件>` 可以查看是哪一条规则在起作用。已经提交过的文件不会因为后来加入 `.gitignore` 就自动停止跟踪。

## 7. 关联 GitHub 远端

```powershell
git remote add origin https://github.com/<用户名>/<仓库名>.git
git remote -v
git push -u origin main
git fetch origin
git pull
```

`-u` 把本地 `main` 与远程 `origin/main` 关联，之后直接执行 `git push`、`git pull` 即可。

## 8. GitHub 入门与多人协作

1. 在 GitHub 新建仓库；想用 README、许可证或 `.gitignore` 初始化时，要避免与本地已有历史产生无关的初始提交。
2. **Fork**：把别人的仓库复制到自己的账号下。
3. **Branch + Commit**：在自己的分支上修改并提交，写清改动目的。
4. **Push + Pull Request**：把分支推到远端，向上游发起 PR，说明改动并与维护者讨论。
5. **Review + Merge**：维护者审查后合并，贡献者同步上游的新提交。
6. **Issue** 用来报告问题或讨论需求；PR 把代码改动和讨论集中在一起。
