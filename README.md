# ShipStatic for OpenCode

Upload your HTML from [OpenCode](https://opencode.ai) and get a link to share. Free, no account needed.

It's like artifacts in Claude, for OpenCode: ask for a page or a report, and the link comes back in the same chat. Send it to your team, with a password if you want one.

## Try it in seconds, no account needed

```bash
opencode plugin add opencode-shipstatic
```

Then just ask, in your own words:

- "Make a one-page report from sales.csv for our team, with a chart. Put it online with ShipStatic, with a password."
- "Make a one-page site for my bakery and give me a link I can share."
- "Publish the dist folder with ShipStatic's built-in password protection."

You get back a link you can share right away, and a claim link. The link works for 3 days, and opening the claim link keeps it for good.

Want it private? Ask for ShipStatic's built-in password protection. Visitors have to type the password before they see anything.

## Keep your sites with a free account

Everything above works with no account. A free account keeps your sites for good, gives you a ShipStatic domain like `yourname.shipstatic.com`, and shows you everything you've published in one place. A custom domain like `www.example.com` needs a paid plan.

OpenCode connects with no account, so publishing works straight away. To publish into your account and manage your sites and domains, sign in once:

```bash
opencode mcp auth ship
```

## What this plugin runs and sends

- **It connects OpenCode to the hosted ShipStatic MCP server** at `https://mcp.shipstatic.com`, under the name `ship`. Its tools show up as `ship_deployments_upload` and so on. If you already added that server yourself, under any name, the plugin leaves your entry as it is.
- **It adds one skill, `publish-online`,** which tells OpenCode how to publish: a folder with the [ShipStatic CLI](https://github.com/shipstatic/ship), anything else through the server. If you already have that skill in a skills folder, yours is the one OpenCode uses.
- **It sends the files you publish to ShipStatic,** and to nobody else. When OpenCode uses the server, it also sends the ID of your session, as it does with every MCP server.
- **It holds no key, token or sign-in.** Signing in is OpenCode's own, with `opencode mcp auth ship`.
- **The claim link is yours alone.** Whoever opens it and signs in owns the site, so don't share it.

This plugin is for OpenCode 2, and it's made by ShipStatic, not by the OpenCode team. It is configuration only: one server and one skill, no tools of its own. The same fifteen tools are at `https://mcp.shipstatic.com` for any MCP client.

## Also available

| Surface | Reach it |
|---------|----------|
| **[MCP](https://mcp.shipstatic.com)** | Drop `https://mcp.shipstatic.com` into any MCP client |
| **[ChatGPT](https://chatgpt.com/plugins/shipstatic)** | Add it from its page in ChatGPT |
| **[Claude](https://claude.ai/directory/connectors/shipstatic)** | Add it from its page in Claude |
| **[CLI and SDK](https://github.com/shipstatic/ship)** | `npx @shipstatic/ship ./dist` |
| **[VS Code](https://marketplace.visualstudio.com/items?itemName=shipstatic.ship-vscode)** | Search "ShipStatic" in the Extensions view; also on [Open VSX](https://open-vsx.org/extension/shipstatic/ship-vscode) |
| **[Plugin](https://github.com/shipstatic/plugin)** | Install it in Cursor, Claude Code, Codex or Gemini CLI |
| **[Antigravity](https://github.com/shipstatic/antigravity)** | `agy plugin install https://github.com/shipstatic/antigravity` |
| **[n8n](https://www.npmjs.com/package/n8n-nodes-shipstatic)** | Search "ShipStatic" in n8n's node panel |
| **[GitHub Action](https://github.com/shipstatic/action)** | `shipstatic/action@v3` |
| **[Agent Skill](https://www.shipstatic.com/SKILL.md)** | `npx skills add shipstatic/plugin` |

[Support](https://www.shipstatic.com/support) • [Privacy](https://www.shipstatic.com/privacy) • [Terms](https://www.shipstatic.com/terms)

## License

MIT
