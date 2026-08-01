# Example Reel Brief: “The Scraper Is Not the Knowledge Base”

**Audience:** developers building a research assistant  
**Decision:** when to use a web-ingestion API and what controls it still needs  
**Source:** [Firecrawl review](../REVIEWS/firecrawl.md)

## Hook

“This API can turn a web page into clean markdown in seconds—but that is not the part that makes a research pipeline trustworthy.”

## Why this tool matters

A team can move from scattered URLs to a usable extraction prototype without maintaining every renderer and parser. That shortens the time to test a retrieval idea.

## Demo idea

1. Show a documentation URL going into the extraction call.
2. Show the returned headings, links, and main content.
3. Add a second page with navigation noise or dynamic content.
4. Show the source URL, crawl date, and content hash beside the result.
5. Show a reviewer flagging an incomplete extraction before it reaches the assistant.

## Best feature

The speed from URL to a structured starting document.

## Surprising angle

Clean output can still be incomplete, stale, duplicated, or outside the allowed source scope. The API reduces ingestion work; it does not create authority.

## Closing line

“Use it to accelerate collection—but keep provenance, freshness, and human review in the loop.”
