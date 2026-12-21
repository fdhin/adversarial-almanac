---
name: "subwiz"
categories:
  - recon
version: "v1.0.1"
homepage: "https://github.com/hadriansecurity/subwiz"
origin: "github"
recipe: "upstream"
packaged-by: []
build-system: python
meta-checked: "2026-12-21"
github-repo: "hadriansecurity/subwiz"
github-stars: 399
github-pushed: "2026-09-24"
github-archived: false
github-issues: 9
github-match: "exact"
gh-checked: "2026-12-21"
github-commits-year: 3
gh-activity-checked: "2026-12-21"
worth: 5.6
worth-basis: "full (activity+popularity+recency+adoption)"
worth-checked: "2026-12-21"
license: "MIT"
---

# subwiz

> GPT-based subdomain prediction using beam search

## What it's for

subwiz uses an ultra-lightweight nanoGPT transformer (17.3M parameters) trained on 26M tokens of subdomain data to predict the most likely subdomain names for a given apex domain. It takes a seed list of known subdomains, runs beam search to generate the N most probable candidates, and optionally resolves them via DNS. Since v1.0.0 the model is conditioned on the apex domain including the TLD, and the training dataset is 5x larger than the original. The `--multi-apex` flag handles multiple apex domains in a single run. The model is hosted on Hugging Face (HadrianSecurity/subwiz) and downloads automatically on first run. subwiz does NOT perform brute-force enumeration or active scanning — it generates candidates from learned patterns, so it produces no network traffic until the DNS resolution step. Wildcard-DNS zones can inflate results with false positives; the `--wildcard filter` mode (enabled by default) removes subdomains that resolve to the wildcard IP set, though pairing output with dedicated wildcard-aware resolvers such as puredns or dnsx provides stronger filtering. The model is reusable outside the CLI via the Python API (`subwiz.run(...)`).

## Typical use cases

### Predict subdomains from a seed list

Feed known subdomains and generate the 500 most likely candidates.

```
subwiz -i subdomains.txt
```

Outcome: Downloads the model on first run, generates up to 500 predicted subdomains, resolves them, and prints those that resolve.

### Generate more candidates without resolution

Produce raw model output without DNS checks for offline analysis.

```
subwiz -i subdomains.txt -n 2000 --no-resolve
```

Outcome: Prints 2000 predicted subdomain names to stdout without attempting DNS resolution.

### Run across multiple apex domains

Process a seed file containing subdomains from several apex domains.

```
subwiz -i mixed_subdomains.txt --multi-apex
```

Outcome: Groups input by apex, runs inference per apex, and prints combined predictions.

### Write predictions to a file quietly

Save results to a file with minimal terminal output for pipeline use.

```
subwiz -i subdomains.txt -o predictions.txt -q
```

Outcome: Writes resolved predictions to `predictions.txt` and prints only found domains to stdout.

### Use the Python API

Generate predictions programmatically from within a Python script.

```python
import subwiz
results = subwiz.run(input_domains=["www.example.com", "api.example.com"])
```

Outcome: Returns a list of predicted and resolved subdomains for the given apex.

*No corpus evidence — upstream-only. Rewritten from the owner's 2026-12 research report; commands and flags verified against upstream hadriansecurity/subwiz.*
