<p align="center">
  <a href="https://tedin7.github.io/sillaba/">
    <img src="site/headline.png" alt="sillaba — Pure-Blood SentencePiece Unigram Tokenizer" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/sillaba/">Live Site</a> ·
  <a href="skills/sillaba/SKILL.md">Agent Skill</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/sillaba/actions/workflows/ci.yml"><img src="https://github.com/tedin7/sillaba/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/sillaba/"><img src="https://bloodpkg.org/badge/tedin7/sillaba.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/sillaba/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="sillaba live demo preview">
    </picture>
  </a>
</p>

A SentencePiece **Unigram** tokenizer in pure [Blood](https://github.com/anomalyco/blood) for the XLM-RoBERTa family: XLM-R, multilingual E5, BGE-M3. It reads `sentencepiece.bpe.model` and gives the token ids that Hugging Face `tokenizers` gives.

No `unsafe`, no FFI, `caps: []`. The only dependency is Blood's own `proto`. Verified on Blood `0.0.28` (compatible from `0.0.22`).

## Install

```sh
blood pkg add github:tedin7/sillaba@v0.1.1 --name sentencepiece
```

## You need | You write

| You need | You write |
| --- | --- |
| Load `sentencepiece.bpe.model` bytes | `let t = sentencepiece.Tokenizer.xlm_roberta(model)?` |
| Encode with `<s> … </s>` truncated to `max_len` | `let ids = t.encode_single("query: ciao mondo", 512)` |
| Encode bare pieces without special wrap | `let bare = t.encode("ciao mondo")` |
| Resolve piece text or `<mask>` token ID | `let name = t.piece(ids[1])` · `let m = t.mask_id()` |

## Agent Skill

```sh
npx skills add tedin7/sillaba
```

See [`skills/sillaba/SKILL.md`](skills/sillaba/SKILL.md) and [`AGENTS.md`](AGENTS.md).

## How close it is

Compared with `tokenizers` 0.23.3 and the multilingual E5 vocabulary (250,002 ids) on 7,546 texts:

| Texts | Different |
| --- | --- |
| 1,500 real ones, mostly Italian and technical | 0 |
| 46 chosen by hand: emoji, Arabic, Thai, control characters, special tokens | 0 |
| 6,000 random mixes of awkward characters | 9 |

All nine have an Indic virama right after something that is not a consonant (`½्क`). Blood's `std.text` splits characters by Unicode 18, which changed that rule (GB9c); `tokenizers` follows an older version.

Loading the vocabulary takes about 30 ms, encoding about 85,000 short texts per second on one core of an arm64 tablet.

## Help build it

Paste this into your coding agent (or pick an issue on the [live site](https://tedin7.github.io/sillaba/#issues)):

```text
Clone https://github.com/tedin7/sillaba, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick an open issue, keep caps: [] with zero unsafe/FFI, run blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test, and open a PR.
```

## Limits

- Unigram models only. BPE, word and character models, user-defined pieces and byte fallback fail with `Unsupported`.
- Ids follow the XLM-RoBERTa layout (`<s>` 0, `<pad>` 1, `</s>` 2, `<unk>` 3, then the pieces, `<mask>` last), not the raw SentencePiece ids.
- Encoding only: no decoding, no text pairs, no character offsets.
- `<s>`, `</s>`, `<pad>`, `<unk>` and `<mask>` written in the text become special tokens, as in `tokenizers`. Remove them first if the text is not trusted.

## Development

```sh
blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```

Independent project, not part of Blood, SentencePiece or Hugging Face. Written with an AI assistant (Claude). MIT licence.
