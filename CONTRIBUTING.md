# Contributing to `blood-sentencepiece`

Thank you for contributing! `blood-sentencepiece` (`sentencepiece`) is an independent MIT-licensed pure-Blood library.

## Prerequisites

- Blood `0.0.28` (`blood --version`)

See [JOIN.md](JOIN.md) for install commands and the 1-line coding-agent prompt.

## Development Workflow

1. Fork and create a branch from `main`.
2. Preserve `caps: []`, zero `unsafe`, zero FFI, and the single `proto` dependency.
3. Add targeted tests in `src/tokenizer_tests.blood` for new tokenizer features or edge cases (avoid committing large `.model` binaries).
4. Run all checks:
   ```sh
   blood check --all-errors
   blood lint
   BLOOD_NO_VERDICT_CACHE=1 blood test
   ```
5. Open a pull request explaining the behavior change, parity impact against SentencePiece / Hugging Face `tokenizers`, and verification results.

## Conventions

- **Errors over panics:** Reject malformed or unsupported `.model` inputs with `Error` rather than trapping.
- **Unicode & special tokens:** Note any behavior differences caused by Unicode version updates (e.g., GB9c Indic virama handling).

## AI Assistance

AI-assisted contributions are welcome provided the author reviews the diff, confirms all checks pass, and documents any caveats clearly in the PR.
