---
name: ad-from-reference-ad
description: "Makes an image ad for the user's product in the style and layout of a reference ad they like, with QuickAds: the user uploads the reference ad, gives the product (URL, photo or none), picks logo, colours, model and funnel stage, sees the credit cost, then gets the ad. Use when the user says make an ad like this one, copy this ad's layout, recreate this ad for my brand, or shares an ad image as inspiration. Uses image credits, so it always quotes the cost and waits for a yes."
---

# Ad in the style of a reference ad

**Requires the QuickAds MCP server** (`quickads`, `https://api.brandbooster.ai/mcp-quickads`). The research-only `quickads-discover` server does not have the image ad tools. If `open_reference_ad_uploader` and `generate_ad_to_ad` are not among your tools, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp`, pick quickads, choose Authenticate.
- Codex: `codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads`, then `codex mcp login quickads`.
- Gemini CLI: `gemini mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp auth quickads`.

Sign-in is OAuth in the browser with a QuickAds account. Making image ads uses image credits and, over MCP, needs a paid plan (new users can start with a $1 trial; plans at https://www.quickads.ai/pricing).

Each tool's own description gives the exact order of questions. Follow it: ask one thing per turn, and when a tool shows a picker or uploader, make that the whole turn and wait for the user.

## Steps

1. `quickads_start` once, to confirm the account.
2. `open_reference_ad_uploader`, alone in its turn. The user drops the ad or pastes its image URL; use the hosted URL it reports. If that message does not arrive, take the newest `template` entry from `get_recent_uploads`.
3. Ask how the product comes in: a product page URL, a photo upload, or no product image.
   - URL: `get_product_details_from_url`, then `scrape_product_images_from_url` and wait for the pick. Keep `product_details` exactly as returned; its `brand` block carries the logo and colours.
   - Upload: the picker in `scrape_product_images_from_url` has an upload lane.
   - None: `has_product_image=False`.
4. Logo yes or no, then brand colours yes or no.
5. Model: Nano Banana (`model_1`), Nano Banana Pro (`model_2`), Nano Banana 2 (`model_3`), GPT Image 2.5 (`model_7`, no 4:5 or 5:4).
6. Funnel stage (or skip), then the copy: let the AI write it, or the user gives heading, subheading and CTA.
7. `check_image_credits` with `images=1`, the model and `tool="generate_ad_to_ad"`. Tell the user the cost and wait for a yes.
8. `generate_ad_to_ad` with `template_image_url`, the product inputs, the same URL as `web_url`, and the answers above.
9. Poll `get_task_status` about every 15 seconds until Completed (it can take up to 5 minutes), then `show_ad_result`. Coding agents: give the user the image link.

If a call returns `plan_required`, tell the user and link https://www.quickads.ai/pricing. Do not retry.

Result: one image ad with the reference ad's layout and style, the user's product, and their logo and colours if chosen.

## Rules

- Use a reference ad for its layout and style. Do not copy another brand's logo, product, people or words into the new ad.
- Never generate before the user has seen the cost and said yes. Collect every answer first, because each run is charged.
- Do not promise results from the ad.
- If a call fails twice, call `quickads_feedback`, then tell the user it was reported.
