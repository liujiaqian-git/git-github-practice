# Git & GitHub 基础实操

这是跟随 B 站视频《Git+Github核心概念大串讲，从零到一全攻略，详细实战教程》完成的个人练习仓库。

## 学习目标

- 理解 Git 与 GitHub 的区别与联系
- 理解工作区、暂存区、本地仓库和远端仓库
- 掌握 `git init`、`git status`、`git add`、`git commit`、`git log`、`git diff`
- 掌握分支创建、切换、合并以及 `git worktree`
- 把本地仓库关联到 GitHub 远端并推送

## 视频章节

| 时间 | 主题 |
| --- | --- |
| 00:50 | Git 与 GitHub 是什么 |
| 03:57 | 实战准备 |
| 08:29 | Commit 提交 |
| 14:18 | Branch 分支 |
| 17:50 | WorkTree |
| 20:52 | Git 分区 |
| 23:26 | 远端仓库实战 |
| 27:33 | GitHub 入门 |
| 32:29 | GitHub 多人协作 |

## 项目结构

- `src/hello.py`：用来体验「修改 → 暂存 → 提交」的问候脚本
- `docs/git-notes.md`：Git 核心概念与常用命令笔记
- `docs/collaboration-guide.md`：GitHub 多人协作与 Pull Request 实操指南
- `.gitignore`：告诉 Git 哪些本地文件不需要跟踪

## 运行示例

```powershell
python src/hello.py
```

## 实操结果

- 本地仓库使用 `main` 分支，包含初始化、提交、功能分支合并和工作树修复的完整提交图
- 已登录 GitHub 账号 `liujiaqian-git`，认证由 VS Code 的 GitHub 身份验证与 Git Credential Manager 完成
- 远端仓库：[liujiaqian-git/git-github-practice](https://github.com/liujiaqian-git/git-github-practice)
- 本地 `main` 已跟踪 `origin/main`，可通过 `git push`、`git pull` 同步
- 提交作者为 `刘嘉倩`，邮箱使用 GitHub 提供的 `noreply` 地址
