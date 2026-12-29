# BrowseFun MCP

[BrowseFun](https://browsefun.com/) 的游戏发现 Skill 和远程 MCP 接入指南。支持用英语、日语和西班牙语查询游戏。

**当前状态**　GitHub 已提供 [browsefun-discover](SKILL.md) 的指令文件。远程 MCP 尚未开放，下载 Skill 后仍需等待服务启用和客户端授权。当前可直接浏览[游戏目录](https://browsefun.com/games)。

## 安装 Skill

下载本仓库的 ZIP 并解压。在支持本地 Skill 的客户端中创建名为 `browsefun-discover` 的目录，将根目录的 `SKILL.md` 放入该目录。文件只包含工具使用指令，服务运行在 BrowseFun。

## 连接远程服务

服务开放后，在支持 Streamable HTTP 和 OAuth 的已注册客户端中添加 `https://browsefun.com/mcp`。通过客户端的登录流程进入 BrowseFun，只授予 `games:read` 权限。请在浏览器授权页完成登录，勿在聊天中提供密码、验证码或令牌。

| 工具 | 示例请求 |
| --- | --- |
| `discover_games` | 推荐五款益智游戏，附上 BrowseFun 详情链接。 |
| `search_games` | 搜索标题中含有 drift 的游戏。 |
| `get_game` | 根据上一条结果的 slug 查询游戏详情。 |

本次仅支持授权后的只读查询。匿名调用和 MCP 投稿均关闭。

遇到 401 时通过客户端重新授权。遇到 429 时按 `Retry-After` 等待。遇到 503 时暂停调用，稍后再查看服务状态。
