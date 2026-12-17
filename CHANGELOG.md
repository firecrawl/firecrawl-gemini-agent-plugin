# Changelog

Versions of the Firecrawl plugin for Gemini, newest first. Versions follow [Semantic Versioning](https://semver.org).

## 3.0.0

First release from this repository, which now holds Firecrawl's skills for Gemini and Gemini agent.

- 21 skills: `firecrawl`, `firecrawl-deep-research` and 19 workflow skills named `firecrawl-<workflow>`, for leads, contacts, brand and design assets, jobs, prices, coupons, shopping, local businesses, travel, property, markets and filings, news, documentation, research papers, SEO, fantasy sports and video transcripts.
- Skills call the hosted Firecrawl MCP server at `https://mcp.firecrawl.dev/v2/mcp-oauth`, including its crawl, map, page interaction, document parsing and monitoring tools.
- Every skill description states what the skill does, the requests that should trigger it and what it is not for.
- The version starts at 3.0.0 because the skill names changed from the 2.x packages that shipped the same workflows without the prefix.
