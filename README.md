# Advibly MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-advibly-mcp-64dfec94/badge.svg)](https://www.tensorblock.co/mcp/servers/github-advibly-mcp-64dfec94)


[Advibly](https://advibly.com) is an AI ad-creative platform. This remote MCP server lets any MCP-capable agent generate branded advertising creative end to end: on-brand image ads, video ads, UGC-style talking-actor videos, multi-slide carousels, voiceovers, and music, built on reusable brand and product context, with asset upload and retrieval.

This repository is the public home of the server: what it exposes, how to connect, and where the docs live. The server itself is hosted by Advibly.

## Connection

| | |
|---|---|
| **Endpoint** | `https://advibly.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 with Dynamic Client Registration (PKCE) |
| **Account** | Create your Advibly account and connect it to your agent — the OAuth flow walks you through both |
| **Setup guide** | <https://advibly.com/mcp-setup> |

Tested clients: Claude (claude.ai custom connectors), Claude Code, ChatGPT (connectors / developer mode). Any MCP client that supports remote Streamable HTTP servers with OAuth should work.

### Claude Code

```bash
claude mcp add --transport http advibly https://advibly.com/mcp
```

### Claude / ChatGPT

Add a custom connector pointing at `https://advibly.com/mcp` and complete the OAuth sign-in. Step-by-step instructions per client: <https://advibly.com/mcp-setup>.

## What the tools cover

All tools act as your authenticated Advibly account. Generation tools spend the account's credits, and every generation is filed under a brand so you can find and manage it in the Advibly app.

- **Brands and context** — `advibly_list_brands`, `advibly_get_brand`, `advibly_get_brand_dossier`, `advibly_view_brandkit`, `advibly_update_brand`, `advibly_onboard_brand` (URL-only onboarding of a new brand), `advibly_quick_brand`
- **Image ads** — `advibly_generate_image` (on-brand static ads with brand kit and product references)
- **Video ads** — `advibly_generate_video`, `advibly_generate_talking_video` (UGC-style talking actors), `advibly_analyze_video`, `advibly_add_subtitles`, `advibly_stitch_videos`, `advibly_render_composition` (multi-layer ad assembly)
- **Carousels** — `advibly_generate_carousel`, `advibly_export_carousel_pdf`
- **Audio** — `advibly_generate_voiceover`, `advibly_generate_music`
- **Assets and products** — `advibly_get_assets`, `advibly_upload_asset`, `advibly_create_upload_url`, `advibly_get_products`
- **Projects and generations** — `advibly_create_project`, `advibly_list_projects`, `advibly_list_generations`, `advibly_get_generation`
- **Social publishing** — `advibly_social_list_accounts`, `advibly_social_create_post`, and related post management
- **Account** — `advibly_check_credits`, `advibly_buy_credits`

## Example

> Using Advibly, generate three on-brand static ad directions for my brand's best-selling product aimed at first-time buyers, then turn the strongest one into a 15-second vertical video ad.

The agent resolves the brand, generates the images, waits on the async generations, and returns preview links; results also appear in the Advibly app.

## Agent skills

Ready-made skills that drive this server through complete ad workflows (UGC ads, explainers, claymation, collage motion, and more): <https://github.com/advibly/skills>

```bash
npx skills add advibly/skills -s ugc-ads
```

## Pricing, support, and policies

- Product and account: <https://advibly.com>
- Pricing and credits: <https://advibly.com/pricing>
- Legal (privacy and terms): <https://advibly.com/legal>
- Maintainer: [Advibly](https://advibly.com) (Afterlume Labs)
- Support and questions: open an issue in this repository

## Status

The server is in production and actively maintained; tool listings above track the live `tools/list`.
