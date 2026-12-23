---
name: gla-entry
description: GLA 公司工作入口。只要问题涉及 GLA（GLAGrowth）的代码、仓库、服务器、域名或部署，回答或动手之前必须先用本 skill，用户没提 GLA、只说“公司的”“我们的”也算。例如问服务该放哪台服务器、域名怎么加、项目怎么部署上线、公司有哪些服务器或仓库。规则以私有仓库 01_MustRead 为准，不要凭常识回答。与公司无关的个人项目不用。
---

# GLA 工作入口

1. 读私有仓库 `GLAGrowth/01_MustRead` 默认分支**最新**的 `AGENTS.md`。每次都重新取，不用以前读过的内容。
   - 能跑命令：本地有克隆就先 `git pull`，没有就 `gh repo clone GLAGrowth/01_MustRead` 到临时目录。
   - 不能跑命令：用你的 GitHub 工具读。
2. 照它做，包括它要求接着读的文件。
3. 读不到，或拉不到最新版，就运行 `gla-setup`。不要猜，也不要用记忆里的规则代替。
