# Obchod.ai Marketplace for Claude Code

Search Obchod.ai, save favorites, make offers and manage your listings in Claude Code. You need an Obchod.ai account with a verified email address. The plugin sends your searches and listing details to the Obchod.ai MCP server over HTTPS and returns results to Claude.

## Find a listing

1. Sign in to Obchod.ai in your browser.
2. Review the requested permissions. Full access includes publishing and deleting listings and managing webhooks. Choose **Read only** for browsing or **Custom** to grant only the permissions you need.
3. Ask “Find used laptops in Brno under 12,000 CZK. Compare the three cheapest options and link to each listing.”

## Prepare a listing

For a private draft, choose **Custom** and grant only `listings:read` and `listings:write`. Try this prompt.

> Help me sell my Lenovo laptop with 16 GB of RAM for 9,000 CZK in Brno. Ask for missing details and show me the draft before saving it. Keep it private.

After saving, check the draft in **My listings**. Publishing requires the additional `listings:publish` permission. Review the price, text and photos before approving publication.

[Obchod.ai guide](https://obchod.ai/agents) · [Terms of use](https://obchod.ai/terms) · [Privacy policy](https://obchod.ai/privacy)
