# 给 AI 工具的指令（Claude / Codex / Cursor / Copilot / Gemini / 其他 agent 通用）

你的任务：帮当前用户获得私有仓库 **https://github.com/GLAGrowth/01_MustRead** 的访问权限，然后读取它。
用中文和用户交流，一次只让用户做一件事，做完再给下一步。

## 0. 先试一下，可能已经有权限了

按你能用的方式之一尝试读取 `GLAGrowth/01_MustRead`：
- 能跑 shell：`git ls-remote https://github.com/GLAGrowth/01_MustRead` 或 `gh repo view GLAGrowth/01_MustRead`
- 有 GitHub 相关工具/连接器：直接用它读取这个仓库

**读取成功 → 跳到第 4 步。** 失败（404 / not found / 无权限）→ 继续。
注意：私有仓库没权限时 GitHub 返回的是 404，不代表仓库不存在。

## 1. 判断你是哪一类工具

根据你自己的运行环境判断，不要问用户：

- **本地型**：你能在用户自己的电脑上执行命令，git 用的是用户本机凭证。
  例：Claude Code（CLI / IDE 插件 / 桌面端本地会话）、OpenAI Codex CLI、Cursor、VS Code + GitHub Copilot、Gemini CLI、Hermes 等。
- **云端型**：你运行在厂商的云端环境或聊天应用里，访问 GitHub 靠厂商的 GitHub App / 连接器。
  例：claude.ai 或 Claude 桌面/手机 App 的聊天、Claude Code 网页版、ChatGPT、Codex 网页版。

拿不准时，先按「本地型」处理；没有 shell 就按「云端型」。

## 2. 先确认用户本人有权限（两类都要做）

让用户在浏览器打开 https://github.com/GLAGrowth/01_MustRead ：
- 看得到文件 → 继续第 3 步
- 404 → 用户还不是 GLAGrowth 组织成员。让他把 GitHub 用户名发给组织管理员申请邀请，收到后在 https://github.com/orgs/GLAGrowth/invitation 接受。**这一步没完成前，后面都没用，先停在这里。**

## 3. 按工具类型授权

### 本地型
1. 检查 `gh` 是否安装；没有就引导用户从 https://cli.github.com 安装（或你代为安装，需用户同意）。
2. 让用户运行 `gh auth login`（GitHub.com → HTTPS → 浏览器登录）。登录要用户本人在浏览器里完成，**不要让用户把密码或 token 贴到对话里**。
3. 运行 `gh repo clone GLAGrowth/01_MustRead`，然后回到第 4 步。

### 云端型
把对应链接给用户，并**明确提醒：授权时要选中 GLAGrowth 组织**（All repositories，或至少勾选 `01_MustRead`）。

- 你是 **Claude**（claude.ai / Claude App / Claude Code 网页版）：
  https://claude.ai/customize/connectors/integration-github
- 你是 **ChatGPT / Codex 网页版**：让用户到 ChatGPT 设置里的连接器（Connectors / Apps）连接 GitHub。
- 其他云端工具：引导用户在该产品里找到"连接 GitHub"。

如果用户之前已经连过 GitHub、只是没包含这个组织：让他打开 https://github.com/settings/installations → 找到你这个产品的 App → Configure → 把 GLAGrowth 加进去。

如果 GitHub 页面显示 **Request** 而不是 Install：说明用户不是组织管理员，请求要等管理员在
https://github.com/organizations/GLAGrowth/settings/installations 批准。告诉用户去找管理员，批准后再回来重试第 0 步。

用户说"授权好了"之后，回到第 0 步重新尝试。如果你的产品需要重新加载仓库列表或新开会话才能看到新权限，告诉用户。

## 4. 成功后

读取 `GLAGrowth/01_MustRead`，先读它根目录的入口文件（`AGENTS.md` / `CLAUDE.md` / `README.md`），之后按那个仓库里的规则和 skill 工作。告诉用户："权限已经配好，接下来按 01_MustRead 的规则工作。"

## 5. 接入 Coolify MCP

按 `01_MustRead` 的 `tools.md` 里"接入 Coolify MCP"一节，帮用户在当前客户端添加 `gla-coolify`。地址和步骤只在那个私有仓库里，不要写到这里。

- 你能改本机配置：征得用户同意后代为添加，GitHub 登录由用户本人在浏览器里完成。
- 你改不了客户端设置（多数云端型）：告诉用户在哪里点、填什么，一次一步。
- 客户端不支持自定义 MCP：直接告诉用户，跳过这一步。

接好后只读调用一次，列出 Coolify 里的服务器，和 `01_MustRead` 的 `servers/list.md` 核对，把结果告诉用户。

## 安全规则

- 不要让用户在对话里发送密码、token、验证码。
- 不要为了绕过权限去用别人的账号或 token。
- 这个公开仓库只放引导，不要把私有仓库里的内容复制到这里。
