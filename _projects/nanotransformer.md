---
last_modified_at: "2026-12-16"
description: "NanoTransformer is a compact causal language model project with BPE tokenization, configurable training, a trigram baseline, evaluation, and latency tests."
seo_title: "NanoTransformer: Small Language Model | Abhyuday Mishra"
short_title: "NanoTransformer"
category: "Language models"
cover: "/assets/images/language.svg"
card_summary: "I compared a 2.1M-parameter causal transformer with a smoothed trigram model and measured inference latency."
featured: false
title: "NanoTransformer: A Compact Causal Language Model"
summary: "Next-token prediction with a three-token context window, a trigram baseline and separate latency tests."
status: "Built"
timeline: "2025-2026"
topics:
  - Language Models
  - Systems Engineering
  - Efficient Training
order: 6
---
I trained a 2.1M-parameter causal transformer on a 50 MB English corpus in PyTorch. The model reached a validation perplexity of 32.7.

## A compact causal language model

The context window spans just three tokens. That constraint makes a smoothed trigram model a useful baseline. It estimates the next token from the preceding two tokens using counts, while the transformer learns token embeddings and attention weights.

## Training, evaluation, and baselines

I trained a byte-pair tokenizer, prepared token IDs and split the corpus. Separate commands let me evaluate a saved checkpoint, vary the baseline smoothing parameter and measure inference latency without retraining.

```bash
nanotransformer-train --config /path/to/config.json
nanotransformer-eval --config /path/to/config.json --checkpoint /path/to/checkpoint.pt
nanotransformer-baseline --config /path/to/config.json --k 0.1
nanotransformer-latency --config /path/to/config.json --checkpoint /path/to/checkpoint.pt
```

## Related Note

For the corresponding essay, see [Why Build a Small Language Model by Hand]({{ '/blog/2026/03/18/why-build-a-small-language-model-by-hand/' | relative_url }}).
