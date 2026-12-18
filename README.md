# QuickAds Image Ads

Make image ads from Claude, ChatGPT, Claude Code, Codex, Cursor or Gemini CLI, with the QuickAds MCP server.

- **From a product page:** give a product URL; it reads the product, logo and colours, lets you pick a photo and ad templates, and makes the ads.
- **In the style of an ad you like:** upload a reference ad and get the same layout and style with your product and brand.
- **Variations:** more versions of an ad you already made, to test new layouts and copy.

This repository holds agent skills and client configuration. QuickAds is a hosted service; no source code is published here. For ad research (searching the ads other brands run), see [quickads-ai/quickads-mcp](https://github.com/quickads-ai/quickads-mcp). For video ads, see [quickads-ai/quickads-video-ads](https://github.com/quickads-ai/quickads-video-ads).

## Server

| Name in commands | URL | Auth |
|---|---|---|
| `quickads` | `https://api.brandbooster.ai/mcp-quickads` | OAuth 2.1 in the browser with your QuickAds account. No API key. |

Transport: Streamable HTTP. Official MCP Registry name: `ai.quickads/quickads`.

## Connect

**Claude Code**
```bash
claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads
```
Then run `/mcp`, pick quickads and choose Authenticate. Or install the plugin below, which also adds the skills.

**Codex**
```bash
codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads
codex mcp login quickads
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/quickads-ai/quickads-image-ads
```
Then run `/mcp auth quickads` and sign in.

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "quickads": { "url": "https://api.brandbooster.ai/mcp-quickads" } } }
```

**Claude or ChatGPT apps**
Add a custom connector named QuickAds with the URL `https://api.brandbooster.ai/mcp-quickads`, then connect and sign in. Full steps for every client: [quickads-ai/quickads-mcp](https://github.com/quickads-ai/quickads-mcp#connect).

## Plugin and skills

**Claude Code**
```
/plugin marketplace add quickads-ai/quickads-image-ads
/plugin install quickads-image-ads@quickads-image-ads
```

**Codex**
```bash
codex plugin marketplace add quickads-ai/quickads-image-ads
```
Then install `quickads-image-ads` from the plugin list.

Other agents: copy the folders under `plugins/quickads-image-ads/skills/` into the agent's skills folder and connect the server as above.

| Skill | What it does |
|---|---|
| `image-ads-from-product-url` | Product page URL in, image ads out: product details, logo and colours from the page, your pick of photo and templates |
| `ad-from-reference-ad` | Upload an ad you like; get its layout and style with your product and brand |
| `image-ad-variations` | More versions of an ad already in your QuickAds account |

Every skill quotes the image credit cost and waits for your yes before it generates.

## Example prompts

- "Make image ads for this product page: https://example.com/product"
- "Here's an ad I like. Make one like it for my product."
- "Make 4 variations of my last ad."

## Accounts and credits

You need a QuickAds account; you can create one during sign-in. Making image ads uses image credits, and image generation over MCP needs a paid plan. New users can start with a $1 trial. Plans and pricing: https://www.quickads.ai/pricing

If this is useful, a star helps other people find it.

## Links

- Website: https://www.quickads.ai/mcp
- Privacy policy: https://www.quickads.ai/privacy-policy
- Terms of use: https://www.quickads.ai/terms-of-use
- Support: support@quickads.ai

## License

Documentation, configuration and skills only. QuickAds is proprietary software operated as a hosted service. See [LICENSE](LICENSE).
