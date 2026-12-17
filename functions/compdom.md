# Compdom

**compdom** - compare domain names and validate URL ownership

## Description

**compdom** is a shell function designed to compare two URLs and determine
if one domain belongs to or matches the other. It extracts the domain portion
from full URLs (removing protocols, paths, ports, and `www.` prefixes),
then performs a right-to-left matching algorithm to validate domain ownership.

This function is useful for security checks, URL validation, and verifying
that a given URL belongs to an official or authorized domain.

## Notes

The function normalizes URLs by stripping common components:

- Protocol schemes (`http://`, `https://`, `ftp://`, etc.)
- Port numbers (`:8080`, `:443`, etc.)
- Path segments and query strings
- `www.` sub-domain prefix

Matching is performed right-to-left, meaning `api.example.com` will match
`example.com`, but `example.com` will not match `api.example.com`.

## Synopsis

`compdom` *OFFICIAL_URL* *COMPARISON_URL*

## Arguments

- *OFFICIAL_URL*
  The official or reference domain to match against.
  Accepts full URLs or domain names.
  Example: `https://example.com/path`

- *COMPARISON_URL*
  The URL to validate against the official domain.
  Accepts full URLs or domain names.
  Example: `https://subdomain.example.com`

## Output

No output is generated. The function communicates via exit code.

## Exit Codes

- **0** — The comparison URL domain matches or belongs to the official URL domain.
- **1** — The domains do not match or the comparison fails.

## Demonstration

Validating a sub-domain against an official domain:

```bash
if compdom "https://example.com" "https://api.example.com"; then
	log i "Domain is authorized"
else
	log w "Domain is not authorized"
fi
```

Comparing URLs with different protocols and paths (will exit `0`):

```bash
compdom 'example.com' 'https://subdomain.example.com/path/to/page'
```

Checking if a domain doesn't match (will exit `1`):

```bash
compdom 'example.com' 'malicious.net'
```
