---
name: "azmap"
categories:
  - recon
homepage: "https://azmap.dev"
origin: "owner-report"
recipe: "upstream"
packaged-by: []
meta-checked: "2026-12-21"
worth-basis: "adoption-only (no upstream data)"
license: "free API, terms per site"
---

# azmap

> Free, unauthenticated API for Microsoft 365 tenant-to-domain discovery.

## What it's for

A web API at azmap.dev that maps a domain to its Microsoft 365 tenant and related domains — the working replacement for the Autodiscover `Get-FederationInformation` technique Microsoft patched under MC1081538 (rollout announced May 2025). The service runs on Cloudflare Workers' free tier (100k requests/day at zero cost to the author); the author asks users not to loop queries against the same domains — cache results locally. Sprocket Security describes it as a stopgap; expect Microsoft to patch it. BBOT's `azure_tenant` module queries azmap.dev directly (`base_url = "https://azmap.dev/api/tenant"`). The API requires no authentication and touches no target infrastructure — it queries Microsoft's public tenant metadata.

## Typical use cases

### Look up a tenant for a single domain

Resolve a domain to its M365 tenant ID, tenant name, and related domains.

```
curl -s "https://azmap.dev/api/tenant?domain=target.example.com&extract=true"
```

Outcome: returns JSON with `tenant_id`, `tenant_name`, `brand_name`, `domain`, `related_domains` (array), and `related_count`. The `related_domains` field lists other domains associated with the same tenant.

### Extract tenant info with jq

Pull the tenant ID and related domains from the response.

```
curl -s "https://azmap.dev/api/tenant?domain=target.example.com&extract=true" | jq '{tenant_id, tenant_name, related_domains}'
```

Outcome: prints a filtered JSON object with the tenant identifier and all domains sharing the same tenant — useful for discovering an organisation's full M365 domain footprint.

### Cache results for a list of domains

Query once per domain and store results to avoid repeat requests.

```
while read -r d; do
  curl -s "https://azmap.dev/api/tenant?domain=${d}&extract=true" >> tenants.json
  sleep 2
done < domains.txt
```

Outcome: appends one JSON line per domain to `tenants.json` with a 2-second delay between requests — respects the author's request not to loop aggressively against the endpoint.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; API response shape verified live against azmap.dev.*
