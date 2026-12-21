---
parent: subwiz
---

# Install — subwiz

## pipx (recommended)

```
pipx install subwiz
```

## pip

```
pip install subwiz
```

## Model download

The nanoGPT model and tokenizer (hosted at HuggingFace as HadrianSecurity/subwiz) download automatically on first run. To force a fresh download:

```
subwiz -i subdomains.txt --force-download
```

## Device selection

By default subwiz auto-detects the compute device. Override with:

```
subwiz -i subdomains.txt -d cpu
```

Supported values: `auto`, `cpu`, `cuda`, `mps`.

## Verify the install

```
subwiz --help
```
