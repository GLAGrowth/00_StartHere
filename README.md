# GLA 新人入口 · Start Here

> 这是一个**公开**仓库，只放"怎么拿到权限"的说明。
> 真正的规则、系统架构、skill 都在**私有**仓库 👉 **https://github.com/GLAGrowth/01_MustRead**
> GitHub 组织主页：**https://github.com/GLAGrowth**

## 用法：把下面整段复制给你的 AI 工具

Claude、ChatGPT、Codex、Cursor、Copilot、Gemini 都可以。点代码块右上角复制。

```
https://github.com/GLAGrowth/00_StartHere

你是我的接入助手。请按顺序完成以下任务，并遵守规则。

任务：
1. 读上面这个公开仓库的 AGENTS.md，照它的步骤判断你自己是本地型还是云端型工具，帮我获得私有仓库 GLAGrowth/01_MustRead 的访问权限。
2. 能读到 01_MustRead 后，读它根目录的 AGENTS.md，按里面列的顺序读完 README.md、architecture.md、servers/list.md、tools.md。
3. 按 01_MustRead 的 tools.md 里"接入 Coolify MCP"一节，帮我在你所在的客户端添加 gla-coolify 这个 MCP，并用 GitHub 授权登录。你的客户端不支持自定义 MCP 的话，直接告诉我，跳过这一步。
4. 调用 gla-coolify 列出 Coolify 里的服务器，和 01_MustRead 的 servers/list.md 核对，然后报告结果。

规则：
- 需要我操作的步骤，一次只给我一个，等我说完成再继续。
- 先自己尝试，失败了再让我处理，例如先试能不能直接读私有仓库。
- 不要让我在对话里发送任何密码、token 或验证码。
- 只做只读操作，不对任何服务器或服务做修改。
- 遇到 01_MustRead 里没写的情况，或者和它的说明冲突的情况，停下来告诉我。

完成后按这个格式回复：
- 私有仓库访问：成功/失败（原因）
- 已读文档：
- MCP 接入：成功/失败/客户端不支持（原因）
- 服务器核对：Coolify 里 X 台，清单里 X 台，差异：
```

开始前先把你的 GitHub 用户名发给 lokey，邀请你加入 GLAGrowth 组织。下面是 AI 会带你走的步骤，卡住时可以对照看。

---

## 四步拿到权限

### 第 1 步：有 GitHub 账号，并加入 GLAGrowth 组织

1. 没有账号先注册：https://github.com/signup
2. 把你的 GitHub 用户名发给组织管理员，请他邀请你加入 GLAGrowth。
3. 收到邀请后在这里接受：https://github.com/orgs/GLAGrowth/invitation

> 不加入组织，后面所有授权都没用：私有仓库只对组织成员可见。

### 第 2 步：确认你本人能看到私有仓库

浏览器登录 GitHub 后打开 https://github.com/GLAGrowth/01_MustRead
- 能看到文件 → 继续第 3 步
- 显示 404 → 回到第 1 步，你还没进组织

### 第 3 步：给你用的 AI 工具授权

AI 工具分两类，授权方式不同：

| 类型 | 典型工具 | 怎么授权 |
|---|---|---|
| **本地型**：在你电脑上跑，用你电脑上的 git | Claude Code（终端/IDE）、Codex CLI、Cursor、VS Code + Copilot、Gemini CLI、Hermes 等 | 在电脑上登录一次 GitHub 命令行即可，见下方「本地型」 |
| **云端型**：在网页/聊天 App 里跑，用厂商自己的 GitHub App | claude.ai / Claude 桌面端聊天、Claude Code 网页版、ChatGPT / Codex 网页版 | 在该产品里连接 GitHub，并把 **GLAGrowth 组织**勾选进授权范围 |

**本地型**

```bash
# 安装 GitHub CLI：https://cli.github.com
gh auth login          # 选 GitHub.com → HTTPS → 用浏览器登录
gh repo clone GLAGrowth/01_MustRead
```

**云端型**

- **Claude（claude.ai、Claude 桌面端、Claude Code 网页版）**
  打开 https://claude.ai/customize/connectors/integration-github，连接 GitHub。在 GitHub 的授权页面里**选择 GLAGrowth 组织**（All repositories，或至少勾选 `01_MustRead`）。
- **ChatGPT / Codex 网页版**
  在 ChatGPT 设置的连接器（Connectors / Apps）里连接 GitHub，授权时同样**选择 GLAGrowth 组织**。
- **其他云端工具**：一样的套路，找到"连接 GitHub"，授权时把 GLAGrowth 组织加进去。

> ⚠️ 授权页面显示"Request"（请求）而不是"Install"（安装），说明你不是组织管理员。点 Request 之后要**等管理员批准**才会生效，可以在群里喊管理员一声。
> 已经装过、只是忘了勾组织：到 https://github.com/settings/installations 找到对应 App → Configure → 加上 GLAGrowth。

### 第 4 步：验证并开始

对你的 AI 说：

```
读 https://github.com/GLAGrowth/01_MustRead ，按里面的规则和 skill 工作
```

AI 能读到仓库内容就说明搞定了；读不到就回到第 3 步检查组织有没有勾上。

---

## 管理员看这里

- 邀请成员：https://github.com/orgs/GLAGrowth/people
- 批准 AI 工具的 GitHub App 请求：https://github.com/organizations/GLAGrowth/settings/installations
- 第三方应用访问策略：https://github.com/organizations/GLAGrowth/settings/oauth_application_policy

每个厂商（Anthropic、OpenAI……）的 App 在组织里**只需批准一次**，之后其他同事连接时就不会卡在审批上了。

**已批准的 AI 工具 App**（用这些工具的同事不需要再等审批）：

- ✅ Claude（Anthropic）
- ✅ ChatGPT / Codex（OpenAI）

新批准了其他工具，在这里加一行。
