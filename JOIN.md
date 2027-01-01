# Join `tedin7/blood-sentencepiece`

Welcome — `blood-sentencepiece` (package `sentencepiece`) is a pure-Blood (`caps: []`) SentencePiece Unigram tokenizer for XLM-RoBERTa, multilingual E5, and BGE-M3 models.

## 1-Line Coding-Agent Prompt

Copy and paste this into Claude Code, Codex, Antigravity, OpenCode, or another coding agent:

```text
Clone https://github.com/tedin7/blood-sentencepiece, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open `good first issue` or `help wanted` issue (or ask me which one), preserve `caps: []` and zero `unsafe`/FFI, verify with `blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`, and prepare a PR.
```

## Local Setup (Blood 0.0.28)

```sh
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz -o /tmp/blood.tar.gz
echo "6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  /tmp/blood.tar.gz" | sha256sum -c -
mkdir -p "$HOME/.blood" && tar -xzf /tmp/blood.tar.gz -C "$HOME/.blood" --strip-components=1
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use `blood guide` for syntax/ownership rules and `blood guide std` for standard library signatures.

## Verify Before Opening a PR

```sh
git clone https://github.com/tedin7/blood-sentencepiece
cd blood-sentencepiece
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Code Map

| File | Responsibility |
| --- | --- |
| `src/charmap.blood` | NFKC / SentencePiece normalizer charmap loader and applicator |
| `src/tokenizer.blood` | Protobuf `ModelProto` loader, Viterbi Unigram encoder, XLM-RoBERTa id layout (`BOS`, `PAD`, `EOS`, `UNK`, `mask_id`) |
| `src/tokenizer_tests.blood` | Unit tests verifying vocabulary loading, normalization, special tokens, and encoding (6 tests) |

## PR Rules

- Keep `package.blood` at `caps: []` with only Blood's official `proto` dependency.
- Keep zero `unsafe` and zero FFI.
- When changing normalization or Viterbi scoring, check parity against Hugging Face `tokenizers` / SentencePiece fixtures and add targeted tests in `src/tokenizer_tests.blood`.
