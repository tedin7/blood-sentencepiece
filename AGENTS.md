# AGENTS.md — `sillaba`

Guidelines for AI coding agents working in `tedin7/sillaba` (package name `sentencepiece`).

## Mission & Invariants

- Pure-Blood SentencePiece **Unigram** tokenizer for XLM-RoBERTa, multilingual E5, and BGE-M3 (`Blood 0.0.28`, MIT).
- Package name in `package.blood` is **`sentencepiece`**, not `sillaba`.
- Keep `caps: []`, zero `unsafe`, zero FFI, and only the official `proto` dependency.

## Repository Map

- `src/charmap.blood` — SentencePiece precompiled charmap normalization
- `src/tokenizer.blood` — `Tokenizer`, `Error`, `BOS/PAD/EOS/UNK` constants, `xlm_roberta`, `encode`, `encode_single`, `piece`, `mask_id`, `vocab_size`
- `src/tokenizer_tests.blood` — unit tests
- `skills/sillaba/SKILL.md` — agent skill reference

## Verification

```sh
blood map --sig
blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Contributing Rules

- Preserve parity with Hugging Face `tokenizers` 0.23.3 on the XLM-RoBERTa ID layout (`<s>=0, <pad>=1, </s>=2, <unk>=3, ..., <mask>=last`).
- Keep `Unsupported` errors explicit for model modes that are not yet implemented.
- Note literal special-token behavior (`<s>`, `</s>`, `<pad>`, `<unk>`, `<mask>`) when touching input handling.
