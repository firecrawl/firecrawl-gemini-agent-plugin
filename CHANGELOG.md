# Changelog

Versions of the Firecrawl plugin for Gemini, newest first. Versions follow [Semantic Versioning](https://semver.org).

## 3.3.0

- Group independent web requests with Batch tools when available. Keep individual calls as a fallback during rollout.

## 3.2.0

- Renamed the `firecrawl` skill to `firecrawl-guide` so it does not collide with the built-in Firecrawl connector skill in Gemini Enterprise.

## 3.1.0

- `firecrawl-property-listings`: the first step is complete again; it had been cut off mid-sentence.
- The `firecrawl` skill's document parsing reference no longer asks the agent to run an upload command returned by the server; the file is uploaded through the host's own file-transfer capability.

## 3.0.0

First release from this repository, which now holds Firecrawl's skills for Gemini and Gemini agent.

- 21 skills: `firecrawl`, `firecrawl-deep-research` and 19 workflow skills named `firecrawl-<workflow>`, for leads, contacts, brand and design assets, jobs, prices, coupons, shopping, local businesses, travel, property, markets and filings, news, documentation, research papers, SEO, fantasy sports and video transcripts.
- Skills call the hosted Firecrawl MCP server at `https://mcp.firecrawl.dev/v2/mcp-oauth`, including its crawl, map, page interaction, document parsing and monitoring tools.
- Every skill description states what the skill does, the requests that should trigger it and what it is not for.
- The version starts at 3.0.0 because the skill names changed from the 2.x packages that shipped the same workflows without the prefix.
