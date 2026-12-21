# Tamil BPE tokenizer

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/5) | [Issues](https://github.com/godisai-in/tamil-bpe-tokenizer/issues) | [Project board](https://github.com/orgs/godisai-in/projects/11)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are building

A tokenizer that represents Tamil text in fewer tokens than common language model tokenizers, with an honest comparison.

## Intended approach

1. Measure before building: fix a benchmark set and count tokens for existing tokenizers, including `ghilli-tokenizer`.
2. Collect only text whose licence allows reuse, and record each source.
3. Keep the benchmark set out of the training data.
4. Train BPE and unigram variants at several vocabulary sizes.
5. Report tokens per word, tokens per character and unknown-token rate, together with decode correctness.

## Design

```mermaid
flowchart LR
    A[Licensed sources] --> B[Clean and de-duplicate]
    B --> C[(Training corpus)]
    B --> D[(Held-out benchmark)]
    C --> E[Train BPE and unigram]
    E --> F[Tokenizer files]
    F --> G[Round-trip tests]
    F --> H[Benchmark]
    D --> H
    X[Existing tokenizers] --> H
    G --> P[Hugging Face export]
    H --> P
```

## Sample workflow

```mermaid
flowchart TD
    A[Run the baseline benchmark] --> B[Add corpus sources]
    B --> C[Clean]
    C --> D[Train one vocabulary size]
    D --> E{Decode equals input}
    E -- no --> C
    E -- yes --> F[Benchmark]
    F --> G{Better than baselines}
    G -- not yet --> D
    G -- yes --> H[Publish with model card]
```

Intended use once published:

```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("<published model id>")
print(len(tok("தமிழ் ஒரு செம்மொழி")["input_ids"]))
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Baseline | [1](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/1), [2](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/2) | A table of current tokenizers exists |
| Corpus | [3](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/3), [4](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/4) | Clean corpus with sources recorded |
| Training | [5](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/5), [6](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/6) | Variants trained and decoding is correct |
| Release | [7](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/7), [8](https://github.com/godisai-in/tamil-bpe-tokenizer/issues/8) | Published with a benchmark report |

## Open questions

- Split on bytes, code points or Tamil letters (grapheme clusters)?
- Is the goal a standalone tokenizer or extending an existing model's vocabulary? The second needs model retraining.
