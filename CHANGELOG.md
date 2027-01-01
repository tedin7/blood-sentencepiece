# Changelog

## Unreleased

- Added interactive GitHub Pages documentation site (`index.html`, `site/`), agent skill (`skills/sillaba/SKILL.md`), `AGENTS.md`, and `SECURITY.md`.

## v0.1.1

- Pure-Blood SentencePiece Unigram tokenizer (`caps: []`) verified on Blood `0.0.28`.
- XLM-RoBERTa ID layout (`BOS=0`, `PAD=1`, `EOS=2`, `UNK=3`, `<mask>` last) and precompiled charmap normalization.
- Verified parity against Hugging Face `tokenizers` 0.23.3 across 7,546 texts (0 diffs on 1,500 real texts and 46 hand-crafted edge cases).
