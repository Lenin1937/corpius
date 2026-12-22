# Architecture (public overview)

High-level CORPIUS public map. Credentials, private hosts, and deploy trees stay out of this repository.

```text
Customers / agents
   │
   ▼
HTTPS  https://corpius.net
   ├─ formation, pricing, about, contact
   ├─ knowledge base and blog articles
   └─ public catalogs (llms.txt, sitemap.xml)
   │
   ▼
CORPIUS web application
   ├─ entity filing workflow
   └─ policy pages (privacy, terms, refund, security)
```

## Design choices

1. **Public HTTPS first** — cite the live host, not private addresses.
2. **Official URLs only** — BACKLINKS.md is the directory.
3. **No secrets in git** — credentials stay out of this tree.

## Related public surface

| Resource | URL |
|----------|-----|
| Homepage | https://corpius.net/ |
| About | https://corpius.net/about |
| GitHub | https://github.com/Lenin1937/corpius |
| GitHub Pages | https://lenin1937.github.io/corpius/ |
| Publisher / network | https://airriseinc.com/ |

See also [ABOUT.md](../ABOUT.md) and [BACKLINKS.md](../BACKLINKS.md).
