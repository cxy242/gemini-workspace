# gemini-workspace

谷歌AI（Gemini CLI）专用工作仓库。在这里开 Issue/PR 就能指挥 Gemini 干活。

## 怎么用

在任意 Issue 或 PR 评论里 @gemini-cli：

- `@gemini-cli 帮我看看这个问题` —— 分析并回复
- `@gemini-cli /plan 写一个XX功能` —— 先出计划，你评论批准后它才动代码
- `@gemini-cli /review` —— 评审代码改动
- `@gemini-cli /triage` —— 整理 Issue

## 前置条件

仓库 Secrets 里需要配置 `GEMINI_API_KEY`（Google AI Studio 免费申请）。
Settings -> Secrets and variables -> Actions -> New repository secret

## 说明

- 工作流来自 Google 官方 google-github-actions/run-gemini-cli，SHA 钉死防篡改
- 不含定时任务，只有被 @ 时才消耗额度
- 可用 GEMINI.md 文件给 Gemini 提供项目专属说明
