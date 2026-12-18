# Zumpo

**One Unified API & Hosted MCP Server for Social Publishing, Paid Ads, Conversions API (CAPI), Unified Inbox, and CRM Sync.**

[Website](https://zumpo.io) · [Documentation](https://docs.zumpo.io) · [Live API Reference](https://docs.zumpo.io/reference/createPost) · [MCP Config Generator](https://zumpo.io/tools/mcp-config-generator) · [API Sunset Tracker](https://zumpo.io/tools/api-sunset-tracker)

---

### Connect Your AI Agent in One Command (Hosted OAuth 2.1 MCP)

```bash
claude mcp add --transport http zumpo https://api.zumpo.io/mcp
```

- **Zero static secrets in IDE configs:** OAuth 2.1 + PKCE (`S256`) + Dynamic Client Registration (RFC 7591).
- **Built-in Draft-and-Confirm safety:** Every write tool returns a preview + single-use `confirmation_id` and `review_url` before executing.
- **Official MCP Registry:** Listed as `io.zumpo/zumpo`.

---

### Open-Source Starters & Tools (MIT)

| Repository | Description |
| --- | --- |
| [`Zumpo/manychat-alternative-nextjs`](https://github.com/Zumpo/manychat-alternative-nextjs) | Open-source ManyChat alternative in Next.js — Instagram Comment-to-DM, Click-to-WhatsApp (`ctwa_clid`) attribution & CRM sync |
| [`Zumpo/nextjs-capi-starter`](https://github.com/Zumpo/nextjs-capi-starter) | First-party `/zt` CAPI proxy + deterministic `event_id` deduplication for Meta CAPI, Google Ads & TikTok Events API |
| [`Zumpo/ai-growth-agent`](https://github.com/Zumpo/ai-growth-agent) | Autonomous marketing & growth agent (Vercel AI SDK + Claude/GPT + Hosted MCP) with human-in-the-loop approvals |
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
