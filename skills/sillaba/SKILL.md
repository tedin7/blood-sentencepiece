---
name: sillaba
description: Use when tokenizing text for XLM-RoBERTa, multilingual E5, or BGE-M3 using sentencepiece.bpe.model in pure Blood with tedin7/sillaba (package name sentencepiece).
---

# sillaba (Pure-Blood SentencePiece Unigram Tokenizer)

Pure-Blood SentencePiece **Unigram** tokenizer for the XLM-RoBERTa family (XLM-R, multilingual E5, BGE-M3), reading `sentencepiece.bpe.model` directly (`v0.1.1`, Blood `0.0.28`, MIT). Zero `unsafe`, zero FFI, `caps: []`.

## Install

```sh
blood pkg add github:tedin7/sillaba@v0.1.1 --name sentencepiece
```

## Package Name & Capabilities

- Package name is **`sentencepiece`** (not `sillaba`).
- `caps: []` — only dependency is Blood's official `proto` (`caps: []`).

## Quick API (`src/tokenizer.blood`)

```blood
let t = sentencepiece.Tokenizer.xlm_roberta(model_bytes)?
let ids = t.encode_single("query: ciao mondo", 512) // <s> ... </s>, truncated to max_len >= 2
let bare = t.encode("ciao mondo")                   // no <s> or </s>
let piece = t.piece(ids[1])                         // Option<str>
let mask = t.mask_id()                              // u32
let total = t.vocab_size()                          // u64
```

Special ID constants: `BOS = 0u32`, `PAD = 1u32`, `EOS = 2u32`, `UNK = 3u32`.

## Common Pitfalls

- **Unigram only:** BPE, word, char, user-defined pieces, and byte fallback return `Error.Unsupported`.
- **XLM-RoBERTa ID layout** (`<s>=0, <pad>=1, </s>=2, <unk>=3, ..., <mask>=last`), NOT raw SentencePiece IDs.
- **Special-token injection:** literal `<s>`, `</s>`, `<pad>`, `<unk>`, `<mask>` in input become special token IDs. Strip them before calling `encode` on untrusted user text.
- `encode_single` has precondition `max_len >= 2u64`.
- Encoding only right now (no `decode` or `encode_pair` yet).

## Inspect & Verify

```sh
blood map --sig
blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```
