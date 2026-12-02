---
title: "第 8 课 - 创建并合并功能拉取请求"
description: "一起审查筛选功能、说明、技能更新、QA 配置和测试，然后创建拉取请求并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能的实现、说明更新、技能更新、质量保障 (QA) 配置和测试都已保存在同一分支中。现在需要一起审查这些更改并创建拉取请求。你之前亲自合并了星级评分拉取请求 (PR)，这次将由 **Agent Merge** 管理合并流程。

> [!NOTE]
> 通常会将功能、说明更新、技能更新和 QA 代理拆分为几个独立的 PR。为了简化研习营流程，你将完整的筛选和质量工作流保留在同一个会话和分支中，并通过这个 PR 提交所有更改。

在本课中，你将：

- 了解 Agent Merge 的作用，以及它如何自动管理合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选功能 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，你使用 Copilot 规划、实现并验证了一项功能。Tailspin Toys 现在希望自动处理 PR 的剩余工作，同时仍由开发人员控制合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动完成合并拉取请求所需的后续工作。启用后，Copilot 会处理阻碍 PR 合并的问题，例如修复失败的持续集成 (CI) 检查、回应审查意见，以及在需要时执行变基；如果仓库允许，它还会启用 GitHub 自动合并。

到目前为止，你都是自行选择 **Merge pull request**。Agent Merge 可以代为处理这项工作。启用之前，请先审查更改并确认已准备就绪。

## 使用 Agent Merge 管理 PR

代码已全部完成。现在一起审查更改、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开代理对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create` 创建新的 PR。
5. 使用 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 会监控 PR 的持续集成过程。所有检查成功后，它会执行合并。
7. 确认 Copilot 显示类似“PR #14 was squash-merged successfully”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需的审批、分支保护、合并队列、仓库设置或缺失的权限。如果操作受阻，请查看报告的原因；在仓库允许的情况下，手动完成已审查的合并。

## 总结和后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证，以及拉取请求流程。你已经：

- 了解 Agent Merge 的作用，以及它如何自动管理合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选功能 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，用于管理上下文、模型、会话共享和可选的云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
