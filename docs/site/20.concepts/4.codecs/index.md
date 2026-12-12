---
title: Codecs
description: Entropy coders used per plane, chosen by trial encoding, and how a plane records its codec.
---

# Codecs

PTWM ships several distinct plane codecs. The compressor trial-encodes each plane with every codec in the configured menu and selects the one that produces the smallest result. Selection is made per-plane, and no single codec is the default.

## Available Codecs

- [Arithmetic](/concepts/codecs/arithmetic)
- [Context Mixing Lite](/concepts/codecs/context-mixing-lite)
- [FPC](/concepts/codecs/fpc)
- [Huffman](/concepts/codecs/huffman)
- [Huffman LLM 5-Bit](/concepts/codecs/huff-llm)
- [Identity](/concepts/codecs/identity)
- [Neural Predictor](/concepts/codecs/neural-predictor)
- [Order-1 Arithmetic](/concepts/codecs/order1-arithmetic)
- [Order-1 Scale AC](/concepts/codecs/order1-scale-ac)
- [Per-Group Codebook](/concepts/codecs/per-group-codebook)
- [rANS](/concepts/codecs/rans)
- [tANS](/concepts/codecs/tans)
- [Zstd](/concepts/codecs/zstd)
- [Zstd Dictionary](/concepts/codecs/zstd-dict)

## Dispatch

Each plane gets its own codec dispatch record in the `.ptwm`
[container](/concepts/container). The decoder reads the dispatch
record, allocates the per-codec state, and runs the inverse codec.
