# Zumpo

**One Unified API & Hosted MCP Server for Social Publishing, Paid Ads, Conversions API (CAPI), Unified Inbox, and CRM Sync.**

[Website](https://zumpo.io) · [Documentation](https://docs.zumpo.io) · [Live API Reference](https://docs.zumpo.io/reference/createPost) · [Developer Tools](https://zumpo.io/tools) · [n8n Templates](https://zumpo.io/templates)

---

### Connect Your AI Agent in One Command (Hosted OAuth 2.1 MCP)

```bash
claude mcp add --transport http zumpo https://api.zumpo.io/mcp
```

- **Zero static secrets in IDE configs:** OAuth 2.1 + PKCE (`S256`) + Dynamic Client Registration (RFC 7591).
- **Built-in Draft-and-Confirm safety:** Every write tool returns a preview + single-use `confirmation_id` and `review_url` before executing.
- **Official MCP Registry:** Listed as `io.zumpo/zumpo`.

---

### Open-Source Starters & SaaS Alternatives (MIT)

| Repository | What It Replaces / Solves |
| --- | --- |
| [`Zumpo/open-buffer`](https://github.com/Zumpo/open-buffer) | Lightweight self-hosted **Buffer / Typefully** alternative in Next.js App Router — 1-click Vercel deploy, queues & X 13.3x link-tax guard |
| [`Zumpo/manychat-alternative-nextjs`](https://github.com/Zumpo/manychat-alternative-nextjs) | Open-source **ManyChat** alternative — Instagram Comment-to-DM, Click-to-WhatsApp (`ctwa_clid`) attribution & CRM sync |
| [`Zumpo/ads-to-postgres`](https://github.com/Zumpo/ads-to-postgres) | Open-source **Supermetrics / Fivetran** alternative — daily Meta, Google, TikTok, LinkedIn, Pinterest & Reddit Ads ETL to PostgreSQL/Supabase |
| [`Zumpo/nextjs-capi-starter`](https://github.com/Zumpo/nextjs-capi-starter) | Open-source **Stape / Elevar** starter — first-party `/zt` CAPI proxy + deterministic `event_id` deduplication for Meta, Google & TikTok |
| [`Zumpo/ai-growth-agent`](https://github.com/Zumpo/ai-growth-agent) | Autonomous growth agent (Vercel AI SDK + Claude/GPT + Hosted MCP) with human-in-the-loop approvals for publishing, ROAS & inbox |

---

### Developer Utilities, Datasets & Automation (MIT)

| Repository | Description |
| --- | --- |
| [`Zumpo/n8n-workflows`](https://github.com/Zumpo/n8n-workflows) | 30 ready-to-import n8n workflow `.json` templates for publishing, Comment-to-DM, ROAS alerts, CAPI & CRM sync |
| [`Zumpo/social-media-specs`](https://github.com/Zumpo/social-media-specs) | Zero-dependency 2026 social media character, media & X link-tax specs (`JSON` + TypeScript validator across 17 platforms) |
| [`Zumpo/capi-audit-cli`](https://github.com/Zumpo/capi-audit-cli) | Zero-dependency CLI & GitHub Action auditing Meta/GA4/TikTok pixels, `/zt` proxies, Consent Mode v2 & ad-blocker signal loss |
| [`Zumpo/webhook-samples`](https://github.com/Zumpo/webhook-samples) | Production HMAC-SHA256 webhook signature & replay verification in Next.js, Express, Cloudflare Workers, Python FastAPI & Go (19 golden vectors) |
| [`Zumpo/agent-skills`](https://github.com/Zumpo/agent-skills) | Official Agent Skills (`SKILL.md`) for Claude Code, Cursor, Codex & Copilot (`npx skills add Zumpo/agent-skills`) |
| [`Zumpo/platform-api-sunsets`](https://github.com/Zumpo/platform-api-sunsets) | Machine-readable JSON & subscribable `.ics` calendar tracking 2026-2028 Social, Ads, Messaging & Commerce API sunsets |

---

### Published npm Packages

- [`@zumpo/sdk`](https://www.npmjs.com/package/@zumpo/sdk) — Typed TypeScript / Node.js SDK covering 1,661+ OpenAPI operations
- [`@zumpo/cli`](https://www.npmjs.com/package/@zumpo/cli) — Developer CLI for publishing, media uploads, analytics & webhooks
- [`@zumpo/tracking`](https://www.npmjs.com/package/@zumpo/tracking) — First-party Next.js `/zt` proxy & browser/server CAPI deduplication
- [`@zumpo/chat-sdk-adapter`](https://www.npmjs.com/package/@zumpo/chat-sdk-adapter) — Official Zumpo adapter for Vercel Chat SDK (`chat-sdk.dev`)
- [`n8n-nodes-zumpo`](https://www.npmjs.com/package/n8n-nodes-zumpo) — Community node for n8n workflows

> **Free tier:** Your first 2 connected accounts are free permanently (no credit card required). Live X (Twitter) publishing is billed separately at pass-through rates.
