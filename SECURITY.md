# Security Policy

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
<https://github.com/tedin7/sillaba/security/advisories/new>

## Security Model

- `sentencepiece` (`tedin7/sillaba`) declares `caps: []`, zero `unsafe`, zero FFI, and depends only on Blood's official `proto` package.
- **Important integration note:** literal special tokens (`<s>`, `</s>`, `<pad>`, `<unk>`, `<mask>`) inside untrusted text currently map to special token IDs, matching Hugging Face `tokenizers`. Callers accepting untrusted user text should strip or sanitize them before calling `encode` (tracked in issue #3).

## Supported Versions

The latest release (`v0.1.x`) receives security fixes.
