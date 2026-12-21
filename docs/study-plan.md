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

- [ ] 注册 GitHub 账号并登录 VS Code
- [ ] 新建远端仓库并添加 `origin`
- [ ] 推送 `main` 分支并验证远端内容
- [ ] 了解 Fork、Issue、Pull Request 协作流程

## 学习原则

1. 小步提交，每次提交只做一件事，提交信息说明「为什么」。
2. 提交前先用 `git status` 和 `git diff` 检查将要提交的内容。
3. 密钥、密码、个人隐私数据不进入 Git 历史。
4. 公共分支上用 `revert` 撤销，不随意改写已推送的历史。

> 小结：把每一次本地提交、分支合并和远端推送都当作一次可回看的实验。
