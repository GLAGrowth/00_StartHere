# 给 AI 工具的指令

你的任务：帮当前用户配好 GLA 的工作环境。用中文交流，需要用户操作时一次只给一件事，做完再给下一步。

先根据你自己的运行环境判断，不要问用户：

- **你能在用户自己的电脑上执行命令**（Claude Code、Codex、反重力 Antigravity、WorkBuddy、Cursor 等）：读 [skills/gla-setup/SKILL.md](./skills/gla-setup/SKILL.md)，照它做完。下面的内容不用看。
- **你运行在网页、聊天应用或厂商的云端**（claude.ai、Claude Code 网页版、ChatGPT、Codex 网页版等）：装不了 skill，照下面做。

## 网页版和云端工具

`gla-setup` 里的规则同样适用，先读一遍。

### 1. 连接 GitHub

先用你的 GitHub 工具读 `GLAGrowth/01_MustRead`，读得到就到第 2 步。

读不到时，先照 `gla-setup` 第 1 步让用户用浏览器确认他本人有权限。浏览器看得到、你读不到，就是还没授权给你。把对应链接给用户，提醒他授权时**选中 GLAGrowth 组织**（All repositories，或至少勾选 `01_MustRead`）：

- **Claude**：https://claude.ai/customize/connectors/integration-github
- **ChatGPT / Codex 网页版**：ChatGPT 设置里的连接器（Connectors / Apps）→ GitHub
- **其他工具**：在该产品里找“连接 GitHub”

以前连过、只是没包含这个组织：打开 https://github.com/settings/installations → 找到你这个产品的 App → Configure → 加上 GLAGrowth。

页面显示 **Request** 而不是 Install：要等管理员批准，让用户告诉 lokey。

授权后重新读一次。有的产品要新开对话才能看到新权限，告诉用户。

### 2. 读规则，接 MCP

读 `01_MustRead` 的 `AGENTS.md`，照它做。再按它的 `tools.md` 里“接入 Coolify MCP”一节，告诉用户在哪里点、填什么。你的产品不支持自定义 MCP 就直接说明，跳过。

### 3. 报告

照 `gla-setup` 第 4 步的格式报告，skill 一项写“网页版装不了”。并告诉用户：网页版新开对话后不会记得这些，要重新发一次 README 里的那句话。
