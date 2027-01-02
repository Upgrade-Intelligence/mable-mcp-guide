# Mable MCP

English | [简体中文](README.zh-CN.md)

Make game art, animation, sound, music, voices and 3D models from your AI tool, then playtest and publish your HTML game.

Mable runs this remote MCP server for you. This repository has the connection guide and configuration examples only. There is nothing to install or run locally.

| | |
| --- | --- |
| Server address | `https://mable.gg/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth in the browser with a Mable account. No API key. |
| MCP Registry name | `gg.mable/mable` |
| Official pages | [Mable MCP](https://mable.gg/mcp) · [Guide for AI agents](https://mable.gg/mcp.md) |

## Connect

Remote MCP access depends on your app version, plan and workspace permissions.

### Claude Code

```sh
claude mcp add --transport http --scope user mable https://mable.gg/mcp
```

In Claude Code, type `/mcp`, pick `mable` and choose Authenticate. Sign in to Mable and click Allow.

### Claude (web and desktop)

Go to Customize, Connectors, Add custom connector, and paste `https://mable.gg/mcp`. Sign in to Mable and click Allow. In a chat, click +, open Connectors and turn on Mable.

### ChatGPT (web)

Open the [Mable plugin page](https://chatgpt.com/plugins/plugin_asdk_app_6afd0391ad64819183f598466adb7834) and click Connect. Sign in to Mable and click Allow. In a new chat, type `@` and select Mable.

If you can't install the plugin, open Plugins, click +, choose Add custom MCP server, set authentication to OAuth and paste the server address.

### Codex

```sh
codex mcp add mable --url https://mable.gg/mcp
codex mcp login mable
```

### Cursor

Merge this into `~/.cursor/mcp.json` and keep your other servers:

```json
{
  "mcpServers": {
    "mable": {
      "url": "https://mable.gg/mcp"
    }
  }
}
```

If sign-in doesn't open, click Connect next to mable in Cursor's MCP settings.

On cursor.com, open Customize, MCPs, New MCP Server. Click Add, then Custom MCP, and paste the address. Go back to Customize, MCPs and click Sign In.

### Antigravity

```sh
agy mcp add mable https://mable.gg/mcp
```

In Antigravity, type `/mcp`, pick `mable` and choose Authenticate. Sign in to Mable, click Allow, then copy the code and paste it back into Antigravity.

In the Antigravity editor, open the agent panel, click …, MCP Servers, Manage MCP Servers, View raw config. Add `mable` with `serverUrl` set to the server address.

### Grok (web)

Open [grok.com/connectors](https://grok.com/connectors), pick Custom and click Add a custom connector. Name it Mable, paste the server address and click Add MCP. Click Connect if Grok shows it, then sign in to Mable and click Allow.

## What you can do

- **Game assets**: characters, props, backgrounds, sprite animation, transparent effects, sound effects, music, voice lines, and static or rigged 3D models. 3D animation clips are not included.
- **Playtest and publish**: check startup, rendering, controls and performance at phone or desktop size. Publish after you approve and get a link to share.
- **Manage games**: list games, download game files, change visibility, take a game offline and see how people played.
- **Remix**: start from a public game whose creator allows remixes.

The tool list on your connection is the source of truth. Saving files needs an app that can write to your project folder.

## Try asking

> Show me Mable's rules for phone games. Don't generate or publish anything yet.

> Make a wooden treasure chest icon with a transparent background. Check the price and my balance first, and wait for my OK.

> Make walk and jump sprite animations from my character image. Tell me the output format and price first.

> Check how this HTML game starts, responds to touch and loads files on a phone. List what to fix and don't publish it.

> Publish this game as link-only. Let me confirm the title and visibility first, then give me the link.

## Cost and limits

Connecting, playtesting and publishing cost no Mable credits. Generating assets can use credits. Ask your AI for the price and your balance first. Prices on Mable and in the tools are the current ones.

Each new connection has a total spending limit that doesn't reset each week, and high-cost video generation is off. You can change both in your [connection settings](https://studio.mable.gg/settings/connected-apps).

A playtest never publishes your game and may miss problems, so play it yourself too. Sign in only on Mable's own page. Never put passwords, access tokens or private assets in a public issue.

## Learn more

- [Make game assets with Claude Code](https://mable.gg/guides/make-game-assets-with-claude-code)
- [MCP servers for game development](https://mable.gg/guides/mcp-servers-for-game-development)
- [Publish an HTML game](https://mable.gg/publish-html-game.md)
- [Support](https://mable.gg/support)
- [Registry description](server.json)

`server.json` matches version 1.1.0 in the official MCP Registry and describes the public service only.

## License

Documentation is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Configuration examples are under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The license covers this repository only. The Mable service, trademarks and user-made assets follow their own terms.
