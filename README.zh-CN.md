# Mable MCP

[English](README.md) | 简体中文

用 Claude、ChatGPT、Codex、Cursor 等 AI 工具制作游戏美术、动画、声音和 3D 模型，再试玩并发布 HTML 游戏。

这是 Mable 远程 MCP 服务的公开接入说明。服务由 Mable 托管；本仓库提供文档和配置示例，不包含服务端实现，也不需要本地启动服务。

| 项目 | 内容 |
| --- | --- |
| 服务地址 | `https://mable.gg/mcp` |
| 传输方式 | Streamable HTTP |
| 登录方式 | 浏览器 OAuth，使用 Mable 账号，无需 API Key |
| 官方 Registry 名称 | `gg.mable/mable` |
| 官方说明 | [Mable MCP](https://mable.gg/mcp) · [机器可读指南](https://mable.gg/mcp.md) |

## 快速接入

### Claude Code

```sh
claude mcp add --transport http --scope user mable https://mable.gg/mcp
```

打开 Claude Code，输入 `/mcp`，选择 `mable`，点击 Authenticate，在浏览器中登录 Mable 并核对授权内容。返回客户端后检查连接状态与工具列表。

### Codex

```sh
codex mcp add mable --url https://mable.gg/mcp
codex mcp login mable
```

在浏览器中完成 Mable 登录和授权，回到 Codex 检查 MCP 连接。可用 `codex mcp get mable` 核对配置；配置存在不等于已经授权成功，还需实际读取工具列表。

### Cursor

在 `~/.cursor/mcp.json` 中合并以下配置，保留其他已有服务器：

```json
{
  "mcpServers": {
    "mable": {
      "url": "https://mable.gg/mcp"
    }
  }
}
```

打开 Cursor 的 MCP 设置，找到 Mable，按提示在浏览器中登录和授权。确认连接成功且工具可用后再使用。客户端版本、套餐和组织策略可能影响远程 MCP 的可用性。

### Claude 网页版和桌面版

打开 Customize、Connectors、Add custom connector，粘贴 `https://mable.gg/mcp`。登录 Mable 并点击 Allow。在对话里点 +，打开 Connectors 并启用 Mable。

### ChatGPT 网页版

打开 [Mable 插件页](https://chatgpt.com/plugins/plugin_asdk_app_6afd0391ad64819183f598466adb7834)，点击 Connect，登录 Mable 并点击 Allow。在新对话里输入 `@` 并选择 Mable。

装不了插件时，打开 Plugins，点 +，选择 Add custom MCP server，认证方式选 OAuth，再粘贴服务地址。

### Antigravity

```sh
agy mcp add mable https://mable.gg/mcp
```

在 Antigravity 中输入 `/mcp`，选择 `mable`，点击 Authenticate。登录 Mable 并点击 Allow，再把页面上的授权码粘贴回 Antigravity。

### Grok 网页版

打开 [grok.com/connectors](https://grok.com/connectors)，选择 Custom，点击 Add a custom connector。名称填 Mable，粘贴服务地址，点击 Add MCP。看到 Connect 就点击，登录 Mable 并点击 Allow。

## 能做什么

- **游戏素材**：角色、道具、背景、精灵动画、透明特效、音效、背景音乐、配音、静态或带骨骼的 3D 模型。不提供 3D 动画片段。
- **试玩与发布**：检查手机或电脑上的启动、画面、控制和性能；经你确认后发布 HTML 游戏，取得分享链接。
- **作品管理**：查询作品、取回游戏文件、调整可见性、下架作品和查看游玩数据。
- **Remix**：从作者允许 Remix 的公开作品开始创作。

工具名称、参数及可用能力以连接后的工具列表和[官方指南](https://mable.gg/mcp.md)为准。将文件保存到项目，需要客户端具有该项目目录的写权限。

## 示例提示词

先从只读操作检查连接：

> 查看 Mable 的手机游戏平台要求。先不要生成素材或发布作品。

再按需要使用：

> 为我的游戏制作一个透明背景的木制宝箱图标，先查询价格和余额，等我确认后再生成。

> 用我提供的角色图片制作行走和跳跃精灵动画。先说明交付格式并查询价格。

> 检查当前 HTML 游戏在手机上的启动、触摸控制和素材加载，给出需要修复的问题，暂不发布。

> 把已通过检查的游戏发布为仅链接可见。发布前让我确认标题和可见性，完成后给我分享链接。

## 费用与使用边界

素材生成可能消耗 Mable 积分，应在生成前查询价格和余额。AI 服务存在实际成本；本指南不承诺固定免费额度。当前费用规则以 Mable 页面与工具报价为准。

每个新连接有累计花费上限，不会每周重置；高价视频生成默认关闭。两项都可在[连接设置](https://studio.mable.gg/settings/connected-apps)里修改。

试玩不会自动发布游戏。发布前应核对内容和可见性；仅链接可见适合先发给朋友体验。自动试玩可能漏掉问题，发布前也应亲自体验。

OAuth 授权应在 Mable 的登录页面完成，不要把密码、访问令牌或私有素材写进公开 Issue。遇到授权失败时，先核对服务地址和客户端连接状态，再按客户端提示重新登录。

## 进一步阅读

- [用 Claude Code 制作游戏素材](https://mable.gg/guides/make-game-assets-with-claude-code)
- [游戏开发 MCP 指南](https://mable.gg/guides/mcp-servers-for-game-development)
- [发布 HTML 游戏](https://mable.gg/publish-html-game.md)
- [支持入口](https://mable.gg/support)
- [Registry 描述文件](server.json)

`server.json` 对应官方 Registry 已发布的 1.1.0 描述，仅记录公开服务信息。文档仓库不是服务实现仓库，因此不将它填入声明服务源码的 `repository` 字段。

## 文档许可

本仓库的文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)，配置示例采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.zh-hans)。许可只涵盖本仓库内容；Mable 服务、商标及用户生成素材适用各自规则。
