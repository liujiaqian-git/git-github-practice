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
- `.gitignore`：告诉 Git 哪些本地文件不需要跟踪

## 运行示例

```powershell
python src/hello.py
```
