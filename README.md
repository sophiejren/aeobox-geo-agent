# aeobox-geo-agent

> **The first MCP-native GEO firm.**
> We open-source the standard. We don't open-source the production.

This repository is the **public hub** for [AEObox](https://aeobox.ai), the firm building the productized AI agent for Generative Engine Optimization (GEO).

Over the coming weeks it will contain three things:

| Asset | License | What it is |
|---|---|---|
| **[`MANIFESTO.html`](./MANIFESTO.html)** | CC BY-NC 4.0 | *Why we built the first MCP-native GEO agent* · founding thesis |
| `sdk/` *(landing in 2 weeks)* | MIT | **The GEO Agent SDK** · MCP server template, 4-engine query interface, schema validator pattern. Build your own GEO agent on top. |
| `audits/` *(landing in 2-3 weeks)* | CC BY-NC 4.0 | Public audits of Manus, Devin, Lindy, and other AI agents in the category |
| `methodology/` *(landing in 4 weeks)* | CC BY-NC 4.0 | The four-signal citation model · battle-map framework · validator design philosophy |

---

## The HashiCorp pattern

We are following the same shape as HashiCorp, Vercel, MongoDB, and other open-core companies:

- **Open**: the SDK (the protocol layer), the methodology (the framework), the audits (the proof)
- **Closed**: the production validator rules, the prompt library, the battle-map heuristics, the wedge-extraction logic, the enterprise features

The protocol becomes the standard. The production system becomes the moat. We write the rules of the game. We are also the best player.

---

## What AEObox does

For B2B SaaS companies in the AI search era:

1. **GEO Audit** — Multi-engine report (Perplexity + ChatGPT + Claude + Gemini) of your citation footprint, competitive matrix, and 90-day battle plan
2. **MCP Integration** — Our agent is callable from inside Claude.ai, Claude Code, Claude Desktop, Cowork, Cursor, and any MCP-aware client
3. **Independent Review** — Every report passes through a validator + LLM reviewer before delivery. We block our own hallucinations.

We are taking five Compounder-tier clients in Q3 2026. Email **sophie@aeobox.ai**.

---

## For builders

If you are building an AI agent in the GEO category, **the SDK is for you**. Star this repo to get notified when it lands (week of June 9, 2026).

What's in the SDK:
- MCP server template (Python + FastMCP) — instant Claude/Cursor/Cowork compatibility
- 4-engine query routing — Perplexity (direct), Claude (Anthropic web_search tool), ChatGPT (SerpAPI), Gemini (SerpAPI)
- Schema validation pattern — pydantic models for report outputs
- Rate-limit handlers, retry decorators, env management
- Example end-to-end runner

What's NOT in the SDK (and never will be):
- Our production validator rules (we keep these as our moat)
- Our system prompts for agent orchestration
- Our wedge-extraction heuristics
- Our battle-map difficulty model
- Our tier framework

If you build on the SDK and need help with the closed-source pieces, we are taking enterprise license discussions in Q4. **sophie@aeobox.ai**.

---

## Licensing summary

| Content type | License | What you can / can't do |
|---|---|---|
| Methodology, audits, manifesto | **CC BY-NC 4.0** | ✅ Read, share, translate, build on with attribution · ❌ Sell as your own |
| SDK code (when published) | **MIT** | ✅ Use for any purpose including commercial · Attribution appreciated, not required |
| Production agent code | **All rights reserved** | Not published. Private. |

---

## Contact

- **Sophie Ren** — Founder, AEObox / DRLAMBDA · sophie@aeobox.ai
- **Press / analyst inquiries** — sophie@aeobox.ai
- **First public audit (Manus AI)** — landing two weeks from this commit

---

*The protocol is open. The production is private. Both ship in their time.*
