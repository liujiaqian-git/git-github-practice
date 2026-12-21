# GitHub 多人协作与 Pull Request 实操指南

Pull Request（PR，合并请求）把一个功能分支上的改动集中展示出来，让维护者可以审阅代码、逐行评论，再决定是否合并。即使只有一个人维护仓库，也可以用它让自己的改动经过一次可回溯的检查。

## 1. 从最新 main 创建功能分支

```powershell
git switch main
git pull
git switch -c feature/collaboration-guide
```

不要直接在公共 `main` 上堆积未完成的实验。每个 PR 只解决一件事，分支名说明改动目的。

## 2. 修改、自检并提交

```powershell
git status --short
git diff
git add docs/collaboration-guide.md README.md
git diff --staged
git commit -m "docs: 添加 Pull Request 协作指南"
```

提交前自查：

- [ ] 改动范围与标题一致，没有无关文件
- [ ] 已查看 `git diff --staged`，没有密码、令牌、真实邮箱或调试残留
- [ ] 文档命令可执行，链接可访问，拼写正确
- [ ] 每个提交都能说明「改了什么、为什么改」

## 3. 推送分支

```powershell
git push -u origin feature/collaboration-guide
```

第一次推送新分支要使用 `-u` 设置上游跟踪，之后可直接 `git push`。

## 4. 在 GitHub 创建 Pull Request

1. 推送后打开仓库主页，GitHub 通常会显示绿色的 **Compare & pull request** 按钮。
2. 也可以打开 `https://github.com/<用户名>/<仓库名>/compare/main...<分支名>?expand=1`。
3. 确认左侧 **base** 是 `main`（合并目标），右侧 **compare** 是功能分支（改动来源）。
4. 写清标题和说明：**做了什么、为什么、如何验证、关联 Issue**。
5. 点击 **Create pull request**。之后推送到同一分支的新提交会自动出现在 PR 中。

一个清晰的 PR 正文示例：

```markdown
## 改动
- 新增 `docs/collaboration-guide.md`
- 在 README 增加指南入口

## 原因
把 Fork、分支、PR、评审和合并的流程整理成可复用指南。

## 验证
- `git diff main...feature/collaboration-guide --stat`
- GitHub 的 Files changed 只包含预期文档
```

## 5. 审阅与讨论

- **Commits**：看每个提交的边界与提交信息。
- **Files changed**：逐文件检查改动；可给某一行留下评论或提交 Review。
- **Review 结论**：Comment（仅评论）、Approve（认可）、Request changes（要求修改）。
- 需要修改时在功能分支继续提交并 `git push`，无需重新开 PR。
- 讨论要具体、对事不对人；审阅者说明风险的触发条件和建议改法。

## 6. 合并 PR 并同步本地

确认评审通过后，在 PR 页面点击 **Merge pull request** 并确认合并。GitHub 常用策略：

| 策略 | 结果 | 适用 |
| --- | --- | --- |
| Create a merge commit | 保留分支提交并生成合并提交 | 想保留完整分支过程 |
| Squash and merge | 把分支提交压成一个提交 | 小修小补，想要线性、干净的历史 |
| Rebase and merge | 把分支提交移到最新 main 之上 | 需要线性历史且每个提交都独立可构建 |

合并后删除已用完的远端分支，然后在本地同步：

```powershell
git switch main
git pull
git branch -d feature/collaboration-guide
git fetch --prune
git status
git log --oneline --graph --decorate -6
```

`git pull` 后应能在 `main` 的历史里看到 PR 的合并提交和指南文件；`git status` 应为干净状态。

## 7. Fork 协作流程

如果你没有上游仓库的写权限：

1. 在 GitHub 页面点 **Fork**，在自己的账号下得到一份副本。
2. `git clone https://github.com/<你的用户名>/<仓库>.git`。
3. 添加上游：`git remote add upstream https://github.com/<原维护者>/<仓库>.git`。
4. 从上游 `main` 新建分支并修改、提交、推送到自己的 fork。
5. 在 GitHub 用 **Contribute → Open pull request** 向原仓库发起 PR。
6. 上游有更新时：`git fetch upstream`，切回 `main`，`git merge upstream/main`（或 `git rebase upstream/main`），再推送自己的 fork。

Issue 适合报告缺陷或提出需求；PR 适合提交并审查具体改动。PR 描述里写 `Closes #12`，合并 PR 时可以自动关闭第 12 号 Issue。

## 8. 安全与协作底线

- 不在提交里放密码、访问令牌、真实 `.env` 或未经脱敏的个人信息。
- 不改写别人已经拉取的公共历史；要撤销公共提交用 `git revert`。
- 不强制推送 `main`，不在无关 PR 里夹带格式化整库的改动。
- 合并前确认 CI 检查、评审意见与必要的测试都通过。
