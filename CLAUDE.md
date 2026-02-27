# Firecrawl Scraper Project

## Purpose
This project is for scraping, crawling, mapping, and extracting structured data from websites using the Firecrawl MCP server.

## Tools Available
You have access to the Firecrawl MCP server with these capabilities:
- **Scrape** — Extract content, screenshots, and branding from a single page
- **Map** — Get all URLs and understand site architecture
- **Crawl** — Explore multiple pages across a site
- **Search** — Web search then scrape results
- **Extract** — Pull structured data with specific fields

## Reference
See `firecrawl-cheatsheet.md` for detailed tool usage, parameters, and decision guidance.

## Workflow
1. Use **plan mode** for complex or multi-page scraping tasks
2. Start with a scrape or map to understand the site before crawling
3. Output structured data to the `output/` directory
4. API key is stored in `.env` — never expose it in conversation or commits

## Output Formats
- CSV/XLSX for tabular data (job listings, products, etc.)
- Markdown for content extraction
- PNG for screenshots
- JSON for raw structured data
