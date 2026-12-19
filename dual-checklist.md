# DUAL checklist

Use this checklist to audit how well a public web page serves AI agents, using the four DUAL principles from [the essay](./one-product-two-lanes.md).

- **D: Decouple presentation from content.** Can an agent get the page content without layout and script noise?
- **U: Use explicit state and rules.** Are statuses, constraints, and errors stated in a machine-readable way?
- **A: Advertise actions clearly.** Can an agent discover what it may do, with inputs, outputs, and side effects?
- **L: Load capabilities on demand.** Can an agent start small and pull deeper material only when needed?

Every finding must rest on a response you actually fetched. If you could not run a check, write "not tested" and say why. Never estimate a number you did not measure.

## Measurement rules

1. Send a plain browser-style `User-Agent`. Record the status code, the final URL after redirects, and every redirect hop.
2. Count **bytes** as the decoded response body size. Count **tokens** with one tokenizer for the whole audit and name it, for example `tiktoken` `o200k_base`. If no tokenizer is available, use characters divided by 4 and label every count as an estimate.
3. Judge content negotiation by the response `Content-Type`, never by the status code alone.
4. Fetch each URL twice when sizes matter. If the two sizes differ, report both and treat the page as dynamic.
5. Treat a discovery file as present only if it returns 200 with a non-HTML content type and a body that matches the format. A 200 HTML page, a soft 404, or a JSON error body means absent.
6. Use GET and HEAD only. Do not send POST, PUT, PATCH, or DELETE requests, do not submit forms, and do not create accounts or sign in. To confirm a documented error contract, send a plain GET without credentials to an endpoint the contract lists, and say so in the report.
7. When a size is measured in both bytes and tokens, report both. Minified scripts and inline data tokenize densely, so the token ratio can be much higher than the byte ratio.
8. Treat `llms.txt` as a site-level signal and markdown negotiation as a page-level signal. A site can publish a good `llms.txt` while one of its pages refuses markdown, and the reverse also happens. Report both, and if they disagree, check one documentation page on the same site to see which behavior is typical.

## Step 0: Classify the page

Record the page type, because it decides which checks apply.

| Page type | Examples | A and L checks |
| --- | --- | --- |
| Content | Blog post, article, reference page | Actions may be limited to search, navigation, and subscription. Score A on what the site advertises, not on what the page cannot offer. |
| Product or marketing | Home page, pricing page | Expect discovery files and links to docs, APIs, or signup. |
| Interactive app | Dashboard, editor, logged-in tool | If the page needs a login, audit the public entry page and note the limit. |
| Documentation or API | Docs home, API reference | Expect markdown, an index, and a schema. |

Also note whether the HTML is a JavaScript shell. If the visible text is under about 500 characters while the HTML is large, the content likely renders on the client, and a plain fetch understates what a browser agent would see. Say so.

## D: Decouple presentation from content

| ID | Check | How to run it | Record |
| --- | --- | --- | --- |
| D1 | Default response | `GET <url>` | Status, final URL, `Content-Type`, `Vary`, bytes, tokens |
| D2 | Markdown negotiation | `GET <url>` with `Accept: text/markdown` | Status, `Content-Type`, `Vary`, bytes, tokens, and any `x-markdown-tokens` or `Content-Signal` header |
| D3 | Negotiation outcome | Compare D2 with D1 | One of: **served** (markdown content type), **refused** (406 or another error, often with an empty body), **ignored** (200 with HTML), **blocked** (D1 itself returns 401, 403, 429, or a bot challenge page, so negotiation cannot be judged). Byte sizes can drift by a few bytes between requests on dynamic pages, so a size change alone does not mean markdown was served |
| D4 | Payload reduction | Only when D3 is served | Percent reduction in bytes and in tokens versus D1 |
| D5 | Markdown alternate | Look in the HTML for `<link rel="alternate" type="text/markdown">` and fetch the link | Present or absent, and whether it matches the negotiated markdown |
| D6 | HTML to text bloat | Extract visible text from D1, dropping `script`, `style`, `noscript`, `template`, `svg`, and `head` | Visible text bytes and tokens, and the HTML to text ratio for both |
| D7 | Markdown cleanliness | Read the served markdown and split it into main content and boilerplate, using the definitions below | Raw HTML tags left in the body, repeated navigation, duplicated front matter, main content tokens, boilerplate tokens, and the main content share |

Main content and boilerplate, for D6 and D7:

- **Main content** is the material the page exists to deliver: the title, headings, body text, lists, tables, code, and content links of the article, product, or reference page. In HTML, use the text inside the `<main>` element when one exists, otherwise the largest `<article>`, otherwise the visible text after removing the boilerplate elements below.
- **Boilerplate noise** is everything a reader skips: site headers, navigation menus, language switchers, cookie and consent banners, sidebars of related links, footers, legal lines, skip links, and in markdown, front matter blocks, raw HTML tags, and appended structured data such as a JSON-LD block.
- **Main content share** is main content tokens divided by total payload tokens, measured on the markdown when it is served and on the visible text otherwise. "Mostly main content" means a share of at least 0.70. Report the share with the token counts behind it.
- Apply the same split to every page in a comparison, and name the element or markers you used.

For D6, also report the main text tokens from the `<main>` element when present, next to the full visible text.
| D8 | Discovery files | `GET /llms.txt`, `/llms-full.txt`, and `/.well-known/llms.txt` on the page host. If the host is a subdomain, also check the apex domain and its `www` host | For each, status, final URL, content type, bytes, tokens, link count, and whether the body is real |

Scoring for D, at page level:

- **2**: Markdown is served by negotiation or a markdown alternate, with a clear reduction, and the markdown is mostly main content, meaning a main content share of at least 0.70.
- **1**: Either markdown is served but its main content share is below 0.70, or the page has no markdown while its HTML to visible text token ratio is 50 or lower, or the page links to a markdown version elsewhere.
- **0**: The page has no markdown and its HTML to visible text token ratio is above 50. A page that is blocked, or that returns a JavaScript shell with under about 500 characters of visible text, also scores 0, because a plain fetch gives the agent no readable content.

A site-level `llms.txt` does not raise the D score of a page that serves no markdown. Report it under D8 and L instead.

## U: Use explicit state and rules

| ID | Check | How to run it | Record |
| --- | --- | --- | --- |
| U1 | Missing route | `GET <origin>/dual-audit-missing-route-<random suffix>` with the default Accept, with `Accept: application/json`, and with `Accept: text/markdown` | Status, final URL and redirects, content type, bytes, and a short body excerpt for each |
| U2 | Error quality | Read the U1 responses | Is the status a real 404? Is the body small and structured, or a large HTML page? Does it point to an index or sitemap? |
| U3 | Cache correctness | Read `Vary` on D1 and D2 | If markdown is served and `Vary` does not list `Accept`, a cache may serve the wrong format to the next client |
| U4 | Declared rules | If an OpenAPI file or schema exists, read the responses for one operation | Documented status codes such as 401, 422, or 429, and the auth scheme |
| U5 | Live error contract | Optional. Send a GET without credentials to an endpoint that the contract lists as GET, see measurement rule 6 | Status, content type, and body of the unauthenticated error |
| U6 | State in markup | Count `aria-checked`, `aria-selected`, `aria-expanded`, `aria-invalid`, and `required` in the HTML | Counts, and whether they describe product state or only menu widgets |

Scoring for U uses two conditions:

- **Condition 1, honest status**: a missing route returns a real 404 in every request format tested.
- **Condition 2, readable contract**: at least one request format gets a small structured or markdown error body, meaning JSON, plain text, or markdown under 2,000 bytes, or rules such as authentication and validation are declared in a schema or agent index.

Scores:

- **2**: Both conditions hold.
- **1**: Exactly one condition holds. Either the status is an honest 404 but every error body is a large HTML page and no rules are declared, or the status is misleading, for example 200, 401, 403, or a redirect to a login page, while a schema or agent index still declares the rules.
- **0**: Neither condition holds. The status is misleading and nothing declares the rules. A missing route that is itself blocked by a bot check counts as a misleading status.

If the default error is a large HTML page but the markdown request gets a small markdown error, say so. That is a good agent lane with a weak human lane fallback.

## A: Advertise actions clearly

| ID | Check | How to run it | Record |
| --- | --- | --- | --- |
| A1 | Structured data | Parse `application/ld+json` blocks | The `@type` values found |
| A2 | API catalog and descriptions | `GET /.well-known/api-catalog`, `/.well-known/agents.json`, `/.well-known/webmcp.json`, and `/openapi.json` on the page host and apex | Status, content type, bytes, and what each file points to |
| A3 | Link headers | Read the `Link` response header on D1 | Relations such as `api-catalog`, `service-desc`, `service-doc`, and `sitemap` |
| A4 | Action index | Read `llms.txt` and any linked agent setup pages, such as `agents.md` or `mcp.md` | Which actions are named, with endpoints, inputs, auth, and links to schemas |
| A5 | WebMCP | Search the HTML for `navigator.modelContext` or `registerTool` | Present or absent. A bundled component name alone is weak evidence. |
| A6 | Forms | List `<form>` elements with their action, method, and fields | Count and purpose |

Scoring for A:

- **2**: At least one machine-readable action surface names operations with endpoints or inputs, such as an OpenAPI file, an API catalog, an MCP server card, or an agent index that links to them.
- **1**: Actions are described only in prose, in structured data about the organization or page, or in HTML forms.
- **0**: No discoverable description of what an agent can do.

## L: Load capabilities on demand

| ID | Check | How to run it | Record |
| --- | --- | --- | --- |
| L1 | Small entry point | Compare `llms.txt` tokens with the D1 HTML tokens | Both counts and the ratio |
| L2 | Layered depth | Follow links from `llms.txt` to docs indexes, `llms-full.txt`, and schemas | Tokens of each deeper file |
| L3 | Upfront cost warning | Read the top of `llms-full.txt` and large schemas | Whether the file warns about size or points back to an index |
| L4 | Page weight | Count `<script>` tags and script bytes in D1 | Counts and bytes |
| L5 | Index or full copy | If both `llms.txt` and `llms-full.txt` exist, compare them | Whether they differ |

Scoring for L:

- **2**: A small index exists and links to deeper docs or schemas that an agent loads only when needed. Small means `/llms.txt`, or the equivalent index, is at most 8,000 `o200k_base` tokens, or at most 32,000 bytes when no tokenizer is available, and no larger than the page HTML. Links that point straight to markdown versions of pages count in favor.
- **1**: An index exists but is large, meaning over 8,000 tokens or over 32,000 bytes, or it is a bloated upfront catalog that inlines full content instead of linking to it. Also score 1 when `llms-full.txt` is the same file as `llms.txt`, or when deeper material is only reachable through HTML, for example a docs site or sitemap with no agent index.
- **0**: No index. The agent must load full pages to find capabilities.

## Evidence rules

- Quote the exact URL, status, and content type behind every finding.
- Keep page-level and site-level findings apart. A site can publish `llms.txt` while one of its pages refuses markdown.
- A discovery file can redirect to another host, for example from the main site to a docs subdomain. Follow the redirect and report the final URL.
- Report a missing signal as missing only after checking the host, the apex domain, and the `www` host.
- Separate measured facts from judgment. Put scores after the evidence.

## Report template

```markdown
# DUAL audit: <url>

Fetched: <date and time with time zone>
Token method: <tokenizer name, or characters divided by 4>
Page type: <content, product or marketing, interactive app, documentation or API>

## Summary
| Principle | Score (0 to 2) | One-line reason |
| --- | --- | --- |
| D | | |
| U | | |
| A | | |
| L | | |

## Measurements
| Check | Result |
| --- | --- |
| D1 default | <status, content type, bytes, tokens, Vary> |
| D2 Accept: text/markdown | <status, content type, bytes, tokens, Vary> |
| D3 outcome | <served, refused, or ignored> |
| D4 reduction | <percent bytes, percent tokens> |
| D6 visible text | <bytes, tokens, HTML to text ratio> |
| D8 llms.txt | <hosts checked, final URL, status, bytes, tokens, links> |
| D8 llms-full.txt | <final URL, status, bytes, tokens, same as llms.txt or not> |
| U1 missing route | <status, content type, bytes for each Accept> |
| A2 catalogs and schemas | <files found with bytes and tokens> |

## Findings
### D
### U
### A
### L

## Gaps and fixes
1. <gap, with evidence>
2. <gap, with evidence>

## Not tested
- <check and reason>
```
