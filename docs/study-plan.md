# Git & GitHub 学习计划

## 阶段一：本地 Git

- [x] 安装 Git 与 VS Code
- [x] 配置 `user.name` 和 `user.email`
- [x] 使用 `git init` 创建仓库
- [x] 用 `.gitignore` 忽略日志、环境文件与依赖目录
- [x] 用 `git add` 暂存、用 `git commit` 提交
- [x] 用 `git log` 查看提交历史

## 阶段二：分支与工作树

- [x] 创建功能分支 `feature/study-plan`
- [x] 在主分支与功能分支上分别提交
- [x] 合并功能分支并删除已合并的分支
- [x] 使用 `git worktree` 在另一个目录修复问题

## 阶段三：GitHub

- [x] 注册 GitHub 账号并登录 VS Code
- [x] 新建远端仓库并添加 `origin`
- [x] 推送 `main` 分支并验证远端内容
- [x] 了解 Fork、Issue、Pull Request 协作流程

## 学习原则

1. 小步提交，每次提交只做一件事，提交信息说明「为什么」。
2. 提交前先用 `git status` 和 `git diff` 检查将要提交的内容。
3. 密钥、密码、个人隐私数据不进入 Git 历史。
4. 公共分支上用 `revert` 撤销，不随意改写已推送的历史。

> 小结：把每一次本地提交、分支合并和远端推送都当作一次可回看的实验。

## 实操完成情况

- GitHub 账号：`liujiaqian-git`
- 远端仓库：<https://github.com/liujiaqian-git/git-github-practice>
- 远端名称：`origin`
- 跟踪关系：本地 `main` → `origin/main`
- 公开提交使用 GitHub 提供的 `noreply` 邮箱，不暴露真实邮箱
- Fork、Issue、Pull Request 的流程已整理在 `docs/git-notes.md`，未向他人的仓库发起贡献
