# One Product, Two Lanes: DUAL companion files

This repository holds the companion files for the essay **One Product, Two Lanes: Designing for Humans and AI Agents** by Suman Garrepalli. The essay introduces four principles, called **DUAL**, for products that serve both people and AI agents:

- **D: Decouple presentation from content.**
- **U: Use explicit state and rules.**
- **A: Advertise actions clearly.**
- **L: Load capabilities on demand.**

The files let you hand the essay and a practical checklist to your own AI agent, then ask it to audit any public URL with real measurements.

## What is in this repository

| File | Purpose |
| --- | --- |
| [one-product-two-lanes.md](./one-product-two-lanes.md) | The essay, in clean markdown. |
| [dual-checklist.md](./dual-checklist.md) | Observable checks for D, U, A, and L, with measurement rules, scoring, and a report template. |
| [llms.txt](./llms.txt) | A short index that points an agent to the essay and the checklist. |
| [LICENSE](./LICENSE) | Apache License 2.0. |

The essay explains why the principles matter. The checklist turns them into checks an agent can run and measure. Without the checklist, an agent tends to give general advice. With it, the agent reports status codes, content types, byte and token counts, and the exact URLs behind each finding.

## How to use it with your AI agent

Give your agent the three markdown files and the URL you want audited. You can attach the files, paste them, or point the agent at the raw URLs below once the repository is public.

```text
https://raw.githubusercontent.com/sgarrepalli27/dual-agent-readiness-lite/main/llms.txt
https://raw.githubusercontent.com/sgarrepalli27/dual-agent-readiness-lite/main/one-product-two-lanes.md
https://raw.githubusercontent.com/sgarrepalli27/dual-agent-readiness-lite/main/dual-checklist.md
```

### Copy-paste prompt

```text
Read these three files:
- llms.txt
- one-product-two-lanes.md
- dual-checklist.md

Then audit this URL using only the checks in dual-checklist.md:
<URL TO AUDIT>

Rules:
1. Fetch every URL yourself. Report only what you measured.
2. Judge markdown support by the response Content-Type, not the status code.
3. Check /llms.txt on the page host, and on the apex domain if the host is a subdomain. Report site-level files separately from page-level markdown support.
4. Use one tokenizer for all token counts and name it. If you have none, use characters divided by 4 and label the counts as estimates.
5. Use GET and HEAD only. Do not submit forms or sign in.
6. Return the report in the template at the end of dual-checklist.md, with a score from 0 to 2 for each principle and the evidence behind it.
```

To compare two sites, run the prompt once for each URL and ask the agent to place the two measurement tables side by side.

## What good output looks like

A good audit is specific and repeatable. It should include:

- The page type, the fetch time, and the token method.
- A measurement table with status codes, content types, `Vary` headers, bytes, and tokens for the default response and the `Accept: text/markdown` response.
- A clear negotiation outcome: served, refused, or ignored.
- The HTML to visible text ratio, and the percent reduction when markdown is served.
- Which discovery files exist, where they were found, and their sizes, kept apart from what the page itself serves.
- How a missing route responds, including status, content type, and body size.
- A score from 0 to 2 for D, U, A, and L, each tied to evidence.
- A short list of gaps and fixes, and a list of checks that were not tested.

Signs of weak output are general statements without numbers, claims that a site supports markdown based only on a 200 status, or scores with no evidence.

## Benchmark Snapshot (Assessed December 19, 2026)

The checklist was applied to 16 public pages across 8 domains, using GET requests only and the `tiktoken` `o200k_base` tokenizer. Each principle scores 0 to 2, so the total is out of 8.

| Domain | URL | D | U | A | L | Total (/8) | Markdown outcome | Measured evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AI and Agent Infrastructure | https://parallel.ai/ | 2 | 2 | 2 | 2 | 8 | served | HTML 190,731 tokens, markdown 4,780, 97.5% fewer. `llms.txt` 1,145 tokens. Markdown 404 is 114 bytes |
| AI and Agent Infrastructure | https://www.anthropic.com/ | 0 | 1 | 1 | 1 | 3 | ignored | HTML 65,639 tokens, visible text 389, a ratio of 168.7. No `llms.txt` on the site or apex |
| Developer Platforms | https://github.com/pricing | 0 | 2 | 2 | 1 | 5 | refused (406) | Markdown request gets 406 with an empty body. HTML to text ratio 95.0. `llms.txt` 6,220 tokens, and `llms-full.txt` is the same file |
| Developer Platforms | https://docs.stripe.com/ | 2 | 1 | 2 | 1 | 6 | served | HTML 437,253 tokens, markdown 666, 99.8% fewer. `llms.txt` 21,207 tokens, above the 8,000 token limit for L=2 |
| Retail and E-Commerce | https://www.amazon.com/ | 0 | 1 | 0 | 0 | 1 | blocked (202) | Home page returns 202 with an empty body. Missing route returns a 404 HTML page of 2,296 bytes |
| Retail and E-Commerce | https://www.walmart.com/ | 0 | 1 | 1 | 0 | 2 | ignored | HTML 134,495 tokens, visible text 737, a ratio of 182.5. No `llms.txt` |
| Banking and Finance | https://www.bankofamerica.com/ | 0 | 1 | 1 | 0 | 2 | ignored | HTML 107,614 tokens, visible text 796, a ratio of 135.2. No `llms.txt` |
| Banking and Finance | https://www.chase.com/ | 0 | 1 | 1 | 1 | 3 | ignored | HTML 115,355 tokens, visible text 1,139, a ratio of 101.3. No `llms.txt`, sitemap only |
| Travel and Hospitality | https://www.airbnb.com/ | 0 | 1 | 1 | 0 | 2 | ignored | JavaScript shell with 397 characters of visible text in 216,764 tokens of HTML. No `llms.txt` |
| Travel and Hospitality | https://www.expedia.com/ | 0 | 0 | 1 | 1 | 2 | blocked (429) | Home page returns a 429 bot challenge. `llms.txt` is still served, 1,437 tokens |
| SaaS and Productivity | https://www.notion.so/ | 0 | 0 | 1 | 2 | 3 | ignored | Redirects to www.notion.com. HTML to text ratio 179.1. `llms.txt` 1,563 tokens. Missing route returns 401 |
| SaaS and Productivity | https://linear.app/ | 2 | 0 | 2 | 2 | 6 | served | HTML 369,330 tokens, markdown 688, 99.8% fewer. Markdown names the MCP server. Missing route returns 200 |
| News and Knowledge | https://en.wikipedia.org/wiki/Software_agent | 1 | 0 | 1 | 1 | 3 | ignored | HTML 60,044 tokens, visible text 4,809, a ratio of 12.5. No `llms.txt`. Missing route returned 429 during the run |
| News and Knowledge | https://www.nytimes.com/ | 0 | 1 | 0 | 0 | 1 | blocked (403) | Home page returns 403 with 771 bytes. Missing route returns a 404 HTML page. No `llms.txt` |
| Healthcare | https://www.mayoclinic.org/ | 0 | 0 | 0 | 0 | 0 | blocked (403) | Home page and every discovery path return 403 Access Denied |
| Healthcare | https://www.cvs.com/ | 0 | 0 | 1 | 2 | 3 | blocked (403) | Home page returns 403 Access Denied. `llms.txt` is still served, 1,363 tokens, listing 60 URLs |

The spread is wide. Parallel scored 8 of 8, and the developer docs at Stripe and the Linear home page scored 6, because all three serve markdown that cuts tokens by 97% or more. Consumer retail, banking, travel, and healthcare pages scored 0 to 3. They ignore markdown requests, and their HTML carries 100 to 180 times the tokens of their visible text. Bot protection matters as much as design. Five of the 16 home pages returned no content to a plain GET, with Amazon sending 202 and an empty body, Expedia 429, and The New York Times, Mayo Clinic, and CVS 403. Expedia and CVS still serve `llms.txt`, so a site can publish an agent index while blocking agents from its pages. Results describe one plain HTTP client on one day, and a browser-based agent may see different responses.

## Limits

- Results describe public, unauthenticated responses at the time of the fetch. Sites change, and caches can serve older copies.
- Token counts depend on the tokenizer. Compare counts only within one audit.
- A plain fetch does not run JavaScript. The checklist asks the agent to flag pages that render on the client.
- Scores are a guide for discussion, not a certification.

## License

Apache License 2.0. See [LICENSE](./LICENSE).
