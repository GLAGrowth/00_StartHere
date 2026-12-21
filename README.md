# GLA 新人入口 · Start Here

> 这是一个**公开**仓库，只放"怎么拿到权限"的说明。
> 真正的规则、系统架构、skill 都在**私有**仓库 👉 **https://github.com/GLAGrowth/01_MustRead**
> GitHub 组织主页：**https://github.com/GLAGrowth**

最省事的用法：把本页链接直接发给你的 AI 工具（Claude / ChatGPT / Codex / Cursor / Copilot / Gemini…），说一句：

```
读这个仓库，按里面的步骤帮我把 GLAGrowth/01_MustRead 的访问权限配好
https://github.com/GLAGrowth/00_StartHere
```

AI 会按 [`AGENTS.md`](./AGENTS.md) 判断自己是什么工具，然后告诉你该点哪个授权链接。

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
