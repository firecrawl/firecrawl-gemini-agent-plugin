# Firecrawl plugin for Gemini

> Generated from Firecrawl's plugin source. Do not edit this repository by hand; changes made here are overwritten by the next sync.

Firecrawl is knowledge infrastructure to make your agents smarter. This plugin gives Gemini and Gemini agent a set of skills for the hosted [Firecrawl MCP server](https://docs.firecrawl.dev/mcp-server/oauth): search the web, read pages, query Firecrawl Alexandria's data providers, collect structured data, interact with live pages and track changes, with a source for every answer.

## What's included

- `.gemini-plugin/plugin.json`: the plugin manifest
- `.mcp.json`: the hosted Firecrawl MCP server at `https://mcp.firecrawl.dev/v2/mcp-oauth`
- `skills/firecrawl-guide`: routes each request to the right Firecrawl tool (search, scrape, Alexandria data providers, people and company search and enrichment, agent, map and crawl, interact, parse, monitors, developer, paper and US government search), with a reference per operation
- `skills/firecrawl-deep-research`: cited, multi-source investigations and comparisons
- Workflow skills, one folder each under `skills/`:

| Skill | What it does |
| --- | --- |
| `firecrawl-brand-identity` | Logo, colors, fonts and messaging from a company's website, for a document |
| `firecrawl-business-contact-research` | Published business emails and contact pages |
| `firecrawl-coupon-codes` | Coupons and promo codes for a store, with conditions and expiry |
| `firecrawl-design` | A website's design system as `DESIGN.md` |
| `firecrawl-enrich-lead` | Enrich supplied people or a lead list |
| `firecrawl-fantasy-sports` | Start/sit, waiver, trade and draft research |
| `firecrawl-find-leads` | Ranked prospect lists |
| `firecrawl-flights-and-hotels` | Flight fares and hotel prices for given dates |
| `firecrawl-job-postings` | Current, verified job openings |
| `firecrawl-local-businesses` | Local businesses with hours, reviews and directions |
| `firecrawl-markets-and-filings` | Stock quotes, earnings and SEC filings |
| `firecrawl-news-coverage` | Dated, cited news coverage |
| `firecrawl-prices-and-plans` | Current prices, plans and fees, compared |
| `firecrawl-property-listings` | Rentals, homes for sale and sold prices |
| `firecrawl-read-docs` | Answers from current official documentation |
| `firecrawl-read-literature` | Published research papers, findings and citations |
| `firecrawl-seo-audit` | Evidence-backed on-page and technical SEO audit |
| `firecrawl-shopping` | Products across stores, and the stores that sell one |
| `firecrawl-video-transcripts` | Video and podcast transcripts, summarized or quoted |

## Setup

1. You need a Firecrawl account. Create one at [firecrawl.dev](https://www.firecrawl.dev) if you do not have one.
2. Connect Firecrawl in Gemini and sign in when Gemini asks. Sign-in uses OAuth with PKCE in your browser. There is no API key to paste and nothing to install locally.
3. Ask for what you need in plain language. The skills choose the Firecrawl tools.

In an organization, an administrator may need to enable the Firecrawl connector before users can sign in. Each user signs in with their own Firecrawl account, and tool calls use that account's credits.

## Permissions

- The plugin runs no local code, shell commands or installers. Every operation is a tool call to `https://mcp.firecrawl.dev` over HTTPS.
- Signing in grants Gemini access to the Firecrawl tools for your account. It does not grant access to other systems.
- Search, scrape, map, parse, research with `firecrawl_agent`, people and company lookups, Alexandria discovery and reads, monitor and crawl status reads, and the developer, paper and US government searches are read-only and are annotated `readOnlyHint: true`.
- These tools are not read-only, so Gemini can ask for confirmation before it runs them: `firecrawl_crawl`, `firecrawl_interact` and `firecrawl_interact_stop` (live browser actions, including form submissions), creating, updating, running or deleting monitors (recurring jobs that spend credits), and `firecrawl_feedback` (a quality rating for a finished search or job).
- The package contains no credentials. `.mcp.json` sends `X-Firecrawl-Origin: firecrawl-gemini-agent-plugin` so Firecrawl can attribute requests to this plugin. There is no other telemetry.

Which tools appear depends on your account; the live tool list is the authority.

## Capabilities

- **Search**: web, news and image search with query-relevant excerpts, plus matching Alexandria data providers
- **Scrape**: any URL to clean Markdown, a grounded answer or verbatim highlights
- **Alexandria**: discover catalogued data providers and execute them for structured records
- **People and companies**: search by title, employer, location or industry, and enrich known people or companies
- **Agent**: autonomous multi-source collection into structured data
- **Map and crawl**: list a site's URLs or collect a bounded section
- **Interact**: clicks, forms and navigation in a live browser session
- **Parse**: PDFs and documents
- **Monitor**: scheduled change detection for pages and web searches
- **Developer, paper and US government search**: repositories and docs, research papers with full text, and US law and regulation

## Example requests

- "Find this week's news on the EU AI Act and summarize it with links."
- "Read https://docs.firecrawl.dev and list the SDKs it documents."
- "Find 20 Series A fintech companies in London with their websites."
- "What do recent studies show about GLP-1 drugs and cardiovascular risk?"
- "Compare the three largest vector databases on pricing and limits."

## Support and legal

- Documentation: https://docs.firecrawl.dev
- Support: help@firecrawl.dev
- Terms of Service: https://www.firecrawl.dev/terms-of-service
- Privacy Policy: https://www.firecrawl.dev/privacy-policy

## License

MIT. See [LICENSE](LICENSE).
