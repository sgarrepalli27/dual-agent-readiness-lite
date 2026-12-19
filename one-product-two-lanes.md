---
title: "One Product, Two Lanes: Designing for Humans and AI Agents"
author: "Suman Garrepalli"
date: "2026-12-18"
canonical_url: "[Substack URL once published]"
summary: "Why traditional human-first UIs and design-time APIs break down when autonomous AI agents arrive at runtime, how the stack is splitting into two lanes, and four practical design principles (DUAL)."
---

# One Product, Two Lanes: Designing for Humans and AI Agents

For more than two decades, I have designed and built software systems and the ecosystems around them with one goal: powering human interactions so people can make faster decisions. Now a new non-human actor has entered that world. AI agents can search, reason, rank, and take action.

Last year was mostly about bringing AI into existing applications through chat, smart search, and summaries. That work delivered practical value. Still, as models grew smarter, many generic platforms began to look obsolete, because building iconic experiences increasingly requires optimized compute and a custom harness. The more time I spent infusing AI into existing apps, the clearer it became that we were not using its full potential.

Today, an AI agent can arrive at your product at runtime with no pre-written glue code and try to use it on its own. When I asked my own agent to read a product I had built, it missed the rich information sitting right on the page for a human visitor. It made me rethink who we are actually designing software for.

## Why existing software breaks at runtime

Software has had machine-to-machine interfaces for decades. SOAP services, REST APIs, and gRPC endpoints work reliably because a human engineer sits in the loop at design time. Someone reads the documentation, maps the schemas, sets up authentication, and writes a fixed integration before production traffic ever arrives. When an autonomous agent shows up at runtime, there is no engineer writing that integration ahead of time. The agent has to figure out what the product does and how to use it on the spot.

When an agent falls back to the human interface instead, it pays a steep price in token cost and fragility. Most of a modern web page is layout and navigation noise wrapped around a small amount of useful content. When Cloudflare launched [Markdown for Agents](https://blog.cloudflare.com/markdown-for-agents/) in February 2026, serving clean markdown instead of HTML cut its own launch post from 16,180 tokens to 3,150, an 80% drop.

Simply wrapping every internal API into a large tool catalog does not solve the problem either. In November 2025, Anthropic's [Advanced Tool Use research](https://www.anthropic.com/research/advanced-tool-use) showed that loading 58 MCP tools across five servers consumes roughly 55,000 tokens before the agent even begins to reason. That leaves product teams facing a direct design tension. Human interfaces optimize for visual clarity and persuasion, while agent interfaces need compact structure, explicit state, and low token cost.

## The stack is already splitting into two lanes

You can already watch this split take shape across the ecosystem. Take web search. Traditional search engines returned ranked blue links because a person was going to click through and skim the page. Today, services like [Parallel's Search API](https://parallel.ai/blog/parallel-search-api-beta) and [Perplexity's Search API](https://docs.perplexity.ai/docs/search/overview) return compressed, token-capped excerpts built for an agent's context window rather than a human browser.

The newest agent platforms reveal the same hierarchy in how they execute work. [Claude Cowork](https://claude.com/resources/articles/cowork-is-now-claude) reaches for structured folders and direct connectors first, dropping down to browser control only when it has no other option. [Grok Bot](https://grok.com/news/grok-bot-1-0) runs always-on agent teammates across both connected tools and standard websites, switching gears depending on what the destination supports. OpenAI's [Skydive](https://openai.com/index/meet-skydive/), released in December 2026, shows how quickly pixel-watching hits a compute ceiling: spending a full weekly allowance buys 5 hours on Pro 100 or 2.7 hours on Pro 500's fastest mode. Driving a human screen over live video is a useful bridge, though it gets expensive quickly as a permanent path.

Even the browser itself is starting to bend toward structured access. Alongside Cloudflare's markdown layer, [Chrome's WebMCP origin trial](https://developer.chrome.com/blog/ai-webmcp-origin-trial), launched in June 2026 and still experimental, lets websites declare structured tools and explicit page state directly to browser agents. Every layer of the stack is sending the same signal: products that expose a clean agent lane will have a real advantage on speed, reliability, and cost.

## Designing both lanes

Teams do not need to rebuild every screen overnight. Start with the surfaces where automated traffic actually compounds: repeated workflows, reference documentation, and structured transactions. Four practical principles, which I think of as **DUAL**, help keep that work grounded:

- **D: Decouple presentation from content.** Serve people the visual experience they need, while keeping the underlying information clean and readable without layout and styling noise.
- **U: Use explicit state and rules.** Expose statuses, constraints, permissions, and validation rules directly in the contract instead of hiding them inside tooltips or multi-step click paths.
- **A: Advertise actions clearly.** Declare what an agent is allowed to do, along with clear inputs, expected outputs, and side effects, so it never has to guess.
- **L: Load capabilities on demand.** Keep the initial tool surface light and let agents pull deeper tools only when the task calls for them, avoiding upfront token bloat.

We have seen this kind of transition before. The dot-com era did not eliminate physical business. Cloud computing did not replace on-premises infrastructure, and hybrid environments remain normal across the industry today. AI agents will not eliminate human interfaces either.

What is changing is who uses our products. Before long, there may be more AI agents executing tasks than people on the planet, and both will arrive at the same software. People will still need thoughtful interfaces for judgment and trust, while agents will need clean, predictable paths to act. Designing both lanes intentionally from the same foundation is simply becoming the next baseline for good software.

## Referenced primary sources
- Cloudflare Markdown for Agents (Feb 2026): https://blog.cloudflare.com/markdown-for-agents/
- Anthropic Advanced Tool Use (Nov 2025): https://www.anthropic.com/research/advanced-tool-use
- Parallel Search API: https://parallel.ai/blog/parallel-search-api-beta
- Perplexity Search API: https://docs.perplexity.ai/docs/search/overview
- Claude Cowork: https://claude.com/resources/articles/cowork-is-now-claude
- Grok Bot 1.0: https://grok.com/news/grok-bot-1-0
- OpenAI Skydive (Dec 2026): https://openai.com/index/meet-skydive/
- Chrome WebMCP Origin Trial (June 2026): https://developer.chrome.com/blog/ai-webmcp-origin-trial
