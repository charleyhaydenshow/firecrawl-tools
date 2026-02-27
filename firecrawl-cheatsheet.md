# Firecrawl MCP Cheat Sheet

## Tool Overview

### 1. Scrape (`firecrawl_scrape`)
Get everything from a single page.

**Use when:** You need content, screenshots, or branding from one URL.

**Key parameters:**
- `url` — the page to scrape
- `formats` — array of output types: `markdown`, `html`, `links`, `screenshot`, `screenshot@fullPage`
- `onlyMainContent` — skip navbars/footers (default: true)
- `includeTags` / `excludeTags` — filter specific HTML elements
- `waitFor` — milliseconds to wait for JS to render

**Example scenarios:**
- "Get me a screenshot of this landing page"
- "Extract the main content from this article"
- "What branding does this company use?"

---

### 2. Map (`firecrawl_map`)
Discover all URLs on a website.

**Use when:** You want to understand site structure before crawling.

**Key parameters:**
- `url` — the starting URL
- `search` — filter URLs by keyword
- `ignoreSitemap` — skip sitemap.xml
- `limit` — max number of URLs to return

**Example scenarios:**
- "Show me all the pages on this website"
- "Find all blog post URLs on this site"
- "Map out the product categories"

---

### 3. Crawl (`firecrawl_crawl`)
Scrape multiple pages by following links.

**Use when:** You need content from many pages across a site.

**Key parameters:**
- `url` — starting URL
- `maxDepth` — how many link levels deep to go
- `limit` — max pages to crawl
- `includePaths` / `excludePaths` — filter which paths to follow
- `allowBackwardLinks` — follow links to parent pages
- `allowExternalLinks` — follow links to other domains

**Example scenarios:**
- "Crawl all product pages and extract prices"
- "Get content from every blog post"
- "Scrape the entire documentation site"

---

### 4. Search (`firecrawl_search`)
Web search first, then scrape the results.

**Use when:** You don't have a URL yet and need to find pages first.

**Key parameters:**
- `query` — search terms
- `limit` — number of results to return
- `lang` / `country` — localize results
- `scrapeOptions` — what to extract from each result

**Example scenarios:**
- "Find and scrape the top 5 articles about X"
- "Search for competitor pricing pages"

---

### 5. Extract (`firecrawl_extract`)
Pull specific structured data from pages.

**Use when:** You want clean, typed data (not raw markdown).

**Key parameters:**
- `urls` — pages to extract from (supports wildcards like `site.com/products/*`)
- `prompt` — describe what data you want
- `schema` — JSON schema defining the output structure
- `enableWebSearch` — supplement with web search

**Example scenarios:**
- "Extract all job listings with title, company, salary, and URL"
- "Get product names and prices from these pages"
- "Pull contact information from these company pages"

---

## Decision Guide

| I want to... | Use this tool |
|---|---|
| Get content from one page | **Scrape** |
| See what pages exist on a site | **Map** |
| Get content from many pages | **Crawl** |
| Find pages about a topic | **Search** |
| Get specific structured fields | **Extract** |
| Understand a site before scraping | **Map** first, then **Crawl** or **Extract** |
| Screenshot a page | **Scrape** with `screenshot@fullPage` format |
| Get branding/colors/logo | **Scrape** (branding is auto-included) |

## Tips
- Always **Map** before **Crawl** on unfamiliar sites
- Use **plan mode** for operations touching 50+ pages
- If **Extract** returns empty, try **Scrape** + manual parsing or the Firecrawl agent
- Check credit usage on firecrawl.dev dashboard after big operations
- Concurrent request limits depend on your plan (free = 2, hobby = 5)
