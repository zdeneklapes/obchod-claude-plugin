# Obchod.ai Marketplace for Claude Code

Search [Obchod.ai](https://obchod.ai/) from Claude Code, save favorites, make offers and manage your listings. The plugin connects to the Obchod.ai MCP server over HTTPS. You need an Obchod.ai account to sign in.

## Get started

Clone this repository and load the plugin for the current session.

```sh
git clone https://github.com/zdeneklapes/obchod-claude-plugin.git
cd obchod-claude-plugin
claude --plugin-dir .
```

1. In Claude Code, run `/mcp`, select the Obchod server and authenticate in your browser. The sign-in callback uses local port `8765`.
2. Review the requested permissions. The plugin requests access that includes publishing and deleting listings and managing webhooks. Choose **Read only** for browsing or **Custom** to grant only the actions you need.
3. Try asking “Find used laptops in Brno under 12,000 CZK. Compare the three cheapest options and link to each listing.”

## Prepare a listing

For a private draft, grant `listings:read` and `listings:write`. Try this prompt.

> Help me sell my Lenovo laptop with 16 GB of RAM for 9,000 CZK in Brno. Ask for missing details and show me the draft before saving it. Keep it private.

After saving, check the draft in **Moje inzeráty**. Publishing requires the additional `listings:publish` permission. Review the price, text and photos before approving publication.

[Obchod.ai agent guide](https://obchod.ai/agents/) · [Site policies](https://obchod.ai/pravidla/)
