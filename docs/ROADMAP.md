# Roadmap — `blood-sentencepiece`

## What it does today (`v0.1.1`)

`blood-sentencepiece` (package `sentencepiece`) is a pure-Blood (`caps: []`), zero-`unsafe`, zero-FFI SentencePiece **Unigram** tokenizer depending only on Blood's official `proto` package:

- **Model loading (`src/tokenizer.blood`):** Reads `sentencepiece.bpe.model` bytes (`Tokenizer.xlm_roberta(model)`) and maps ids to the XLM-RoBERTa layout (`BOS = 0`, `PAD = 1`, `EOS = 2`, `UNK = 3`, pieces, `<mask>` last). Rejects unsupported model types (BPE, word, character, user-defined pieces, byte fallback) with `Error.Unsupported`.
- **Normalization (`src/charmap.blood`):** Applies SentencePiece precompiled charmap normalization.
- **Encoding API (`src/tokenizer.blood`):** `vocab_size`, `mask_id`, `piece(id)`, `encode(text)`, and `encode_single(text, max_len)` (`<s> ... </s>` truncated to `max_len`).
- **Parity & performance:** Verified against Hugging Face `tokenizers` 0.23.3 on multilingual E5 (250,002 ids) across 7,546 texts (0 diffs on 1,500 real texts and 46 hand-crafted edge cases; 9 Unicode 18 GB9c Indic virama diffs on 6,000 random strings). Loads in ~30 ms and encodes ~85,000 short texts/sec on one arm64 core.
- **Verification:** `6` unit tests passing under Blood `0.0.28` (`check`, `lint`, `test`).

## How we're expanding it

### Near-term

- **Decoding (`decode(ids)` / `decode_single(ids, skip_special_tokens)`):** Convert token ids back to text, collapsing the leading SentencePiece metaspace (`▁`) and optionally stripping special tokens (`<s>`, `<pad>`, `</s>`, `<mask>`).
- **Text-pair encoding (`encode_pair(a, b, max_len)`):** Support `<s> a </s></s> b </s>` XLM-RoBERTa pair formatting with configurable truncation for rerankers and NLI models.
- **Raw SentencePiece id mode:** Offer a constructor (`Tokenizer.sentencepiece(model)`) that preserves raw `.model` token ids instead of remapping to the XLM-RoBERTa offset layout.

### Medium-term

- **Safe untrusted-text mode:** Provide an option (e.g., `encode_literal` or `add_special_tokens` control) that prevents literal `<s>`, `</s>`, `<pad>`, `<unk>`, or `<mask>` inside untrusted user text from being promoted to special token ids.
- **Character / byte offset mapping:** Return `(start, end)` UTF-8 byte or char spans alongside token ids for highlighting, RAG citation grounding, and NER pipelines.
- **Byte-fallback support:** Support SentencePiece `<0xXX>` byte-fallback pieces so Unigram models trained with byte fallback load cleanly instead of returning `Unsupported`.

### Longer-term

- **BPE model support:** Evaluate adding SentencePiece BPE mode for Llama/Gemma-style `.model` files while preserving `caps: []` and minimal dependencies.
- **Standalone parity test harness:** Add a small reproducible Python comparison script referencing `tokenizers` for automated regression checking across synthetic multilingual edge cases.
