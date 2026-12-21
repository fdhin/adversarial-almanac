---
tool: "azmap"
upstream: "https://azmap.dev"
recipe: "upstream"
license: "free API, terms per site"
---

# Using azmap

> Free, unauthenticated API for Microsoft 365 tenant-to-domain discovery.

Source: [`azmap.dev`](https://azmap.dev), documented by [Sprocket Security](https://www.sprocketsecurity.com/blog/tenant-enumeration-is-back).

## No installation required

azmap is a hosted web API — no local installation needed. Query it with any HTTP client:

```bash
curl -s "https://azmap.dev/api/tenant?domain=example.com&extract=true"
```

## BBOT integration

BBOT's `azure_tenant` module queries azmap.dev automatically during scans. No additional configuration is required beyond enabling the module.

## Rate limiting

The API runs on Cloudflare Workers' free tier (100k requests/day). The author asks users to cache results and not loop queries against the same domains repeatedly.

Backlinks: [[recon]] · [[azmap]]
