---
name: image-ad-variations
description: "Makes more versions of an image ad that is already in the user's QuickAds account (new layouts, copy or angles to test), with QuickAds: picks the base ad from their recent ads, chooses Quick, Auto or Advance mode, quotes the credit cost, then generates the variations. Use when the user asks for variations, more versions, A/B test versions or new angles of an ad they made. Uses image credits, so it always quotes the cost and waits for a yes."
---

# Variations of an existing ad

**Requires the QuickAds MCP server** (`quickads`, `https://api.brandbooster.ai/mcp-quickads`). The research-only `quickads-discover` server does not have the image ad tools. If `list_my_recent_creatives` and `generate_ad_variations` are not among your tools, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp`, pick quickads, choose Authenticate.
- Codex: `codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads`, then `codex mcp login quickads`.
- Gemini CLI: `gemini mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp auth quickads`.

Sign-in is OAuth in the browser with a QuickAds account. Making image ads uses image credits and, over MCP, needs a paid plan (new users can start with a $1 trial; plans at https://www.quickads.ai/pricing).

Each tool's own description gives the exact order of questions. Follow it: ask one thing per turn, and when a tool shows a picker or uploader, make that the whole turn and wait for the user.

## Steps

1. `quickads_start` once, to confirm the account.
2. Follow `generate_ad_variations` for the order of questions. The mode comes first: Quick, Auto or Advance.
3. Then the base ad: `list_my_recent_creatives`, and the user picks the ad to vary. In Advance mode, `list_ad_templates` with `multi_select=True` lets the user pick several templates; the number picked is the number of variations. In Auto mode the tool makes 5 unless the user asks for another number.
4. `check_image_credits` with `images` = the number of variations, the model and `tool="generate_ad_variations"`. Tell the user the cost and wait for a yes.
5. `generate_ad_variations` with the base ad and the answers.
6. Poll `get_task_status` until Completed, then `show_ad_result`. Coding agents: give the user the image links.

If a call returns `plan_required`, tell the user and link https://www.quickads.ai/pricing. Do not retry.

Result: the number of variations the user asked for, each a finished image ad based on their ad.

## Rules

- Never generate before the user has seen the cost and said yes.
- Variations are things to test. Do not promise which one will win.
- To make the first ad from a product page, use the image-ads-from-product-url skill.
- If a call fails twice, call `quickads_feedback`, then tell the user it was reported.
