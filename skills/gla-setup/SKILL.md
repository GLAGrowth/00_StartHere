---
name: gla-setup
description: 初始化或修复 GLA 工作环境。用户说“配置 GLA”“初始化 GLA 环境”“运行 gla-setup”，或者读不到私有仓库 GLAGrowth/01_MustRead、gla-coolify 这个 MCP 连不上时使用。逐项检查，只补缺的，可以重复运行。
---

# GLA 初始化

按顺序做下面 4 步。每步先检查，已经配好就跳过。用中文交流，需要用户操作时一次只给一件事，等他做完再继续。

规则：

- 不让用户在对话里发密码、token、验证码。登录和授权由用户本人点。
- 不用别人的账号或 token 绕过权限。
- 只配置用户电脑上的 AI 工具，不改服务器，不改 `01_MustRead`。
- 不把私有仓库的内容写进公开的地方。

`~` 指用户目录，Windows 上是 `%USERPROFILE%`。

## 1. 能读 01_MustRead

检查：`git ls-remote https://github.com/GLAGrowth/01_MustRead`。成功就到第 2 步。

失败时先分清卡在哪。没权限时 GitHub 返回的也是 404，不代表仓库不存在。让用户用浏览器登录 GitHub，打开 https://github.com/GLAGrowth/01_MustRead ：

- **浏览器也是 404**：他还没加入 GLAGrowth 组织，或登录了别的账号。确认账号没错后，让他把 GitHub 用户名发给 **lokey** 申请邀请，再到 https://github.com/orgs/GLAGrowth/invitation 接受。后面几步都依赖这个权限，所以**停在这里**，照第 4 步报告，接受邀请后再运行一次。
- **浏览器看得到**：是这台电脑没登录 GitHub。
  1. 没有 `gh` 就从 https://cli.github.com 安装，先征得用户同意。
  2. 让用户在自己的终端运行 `gh auth login`，选 GitHub.com → HTTPS → 用 GitHub 凭证登录 Git 选 Yes → 浏览器登录。
  3. 重新检查。

## 2. 装好 skill

按你自己是哪个工具，只装到对应的一个目录：

| 你是 | skill 目录 |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| 反重力 Antigravity | `~/.gemini/config/skills/` |
| WorkBuddy | `~/.workbuddy/skills/` |

检查目录里有没有 `gla-entry/SKILL.md` 和 `gla-setup/SKILL.md`（`gla-entry` 读不到仓库时要用到 `gla-setup`）。缺哪个，就把 https://github.com/GLAGrowth/00_StartHere 克隆到临时目录，从 `skills/` 里复制哪个文件夹过去。不动目录里其他 skill。

你不在表里：跳过这一步，报告“这个工具还没有核实过 skill 目录”。

## 3. 连上 Coolify MCP（只读）

读 `01_MustRead` 的 `tools.md` 里“接入 Coolify MCP”一节，名称、类型、地址都以它为准。

检查：配置里已经有同名的 MCP，就不要再加，直接看能不能用；没登录就只补登录。

没有才加。优先用工具自带的命令，它只加这一项：

| 你是 | 怎么加 | 用户怎么登录 |
|---|---|---|
| Claude Code | `tools.md` 里的命令。没有 `claude` 命令（只装了桌面端）就照 `tools.md` 里桌面端的方式 | 输入 `/mcp`，选这个 MCP 登录 |
| Codex | `codex mcp add <名称> --url <地址>`。没有 `codex` 命令就照 `tools.md` 在界面里加 | 添加时会打开浏览器；没打开就运行 `codex mcp login <名称>` |
| 反重力 Antigravity | 改 `~/.gemini/config/mcp_config.json`，加 `"<名称>": { "serverUrl": "<地址>" }` | App：Plugins → Installed → MCP Servers → Authenticate；命令行版：`/mcp` 里选 Authenticate。授权码由用户自己填进反重力，不发到对话里 |
| WorkBuddy | 改 `~/.workbuddy/mcp.json`，加 `"<名称>": { "type": "streamableHttp", "url": "<地址>" }` | 在连接器页面点信任或连接 |

你不在表里：照 `tools.md` 做，那里也没有就跳过并说明。

改 JSON 文件时，只在 `mcpServers` 里加这一项：

1. 先在旁边复制一份备份。文件不存在就新建 `{ "mcpServers": {} }`。
2. 解析原文件，加上这一项，其他内容原样写回（UTF-8，不带 BOM）。解析失败就停下来告诉用户，不要重写整个文件。
3. 重新解析一次，确认原有的每一项都还在。少了就用备份恢复。

登录报错时查 `tools.md` 的出错表，把报错原文告诉用户，让他发给 lokey，不要想办法绕过。**这一步没成，不影响前两步算配好。**

## 4. 自检并报告

重新检查一遍，不要凭前面的印象写：

- 实际读一次 `01_MustRead` 的 `AGENTS.md`。
- 确认 skill 文件在目录里。
- 能调用这个 MCP 就只读列出一次服务器。刚加的 MCP 可能要新开对话才能用，这时写“待新对话确认”，不要写成功。

按这个格式报告：

```
- 读 01_MustRead：成功 / 失败（卡在哪，找谁）
- skill：已装好 / 本来就有 / 没装（原因）
- Coolify MCP：成功 / 待新对话确认 / 失败（报错原文，找谁）
- 还需要你做的：没有 / 一件事
```

都好了就告诉用户：关掉这个对话，新开一个，以后直接问公司的事就行。
