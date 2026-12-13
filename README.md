# Astro notes

Personal notes while building static sites with Astro.

## What I use

- Astro for content sites: zero JS by default, islands when needed
- Markdown/MDX for articles, content collections for structure
- `public/` for static files that need exact paths (robots.txt, verification files)

## Pitfalls I've hit

1. **Trailing slashes**: pick one convention (`/page/` vs `/page`) and stay consistent in internal links, sitemap and canonical tags, otherwise search engines see duplicate URLs.
2. **Sitemap lastmod**: `@astrojs/sitemap` uses build time by default. If you rebuild without content changes, lastmod jumps for every page, which makes it useless as a freshness signal.
3. **OG images**: generate them at build time or use one static image per section. Per-page dynamic OG is nice but adds build complexity.

## Build checklist

- [ ] `astro check` passes
- [ ] Internal links use trailing slash consistently
- [ ] robots.txt points to sitemap-index.xml
- [ ] 404 page exists and returns a real 404
