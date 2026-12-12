---
title: PTWM
description: Lossless compression for PyTorch weights via exponent-plane separation, microscaling-aware codecs, and a random-access container.
hero:
  lead: PTWM is a lossless weight-compression library for PyTorch checkpoints. It exploits the byte-level structure of IEEE 754 floats and the layout of microscaling formats (MXFP4 / NVFP4) to recover compression beyond what generic byte-level codecs reach, with parallel encode and decode through a native Rust extension.
  specs:
    - Lossless
    - MXFP4 and NVFP4
    - Native Rust core
  links:
    - label: Quickstart
      to: /quickstart
      trailingIcon: i-lucide-arrow-right
    - label: GitHub
      to: https://github.com/tue-p8n/ptwm
      target: _blank
      icon: i-simple-icons-github
      color: neutral
      variant: outline
features:
  - name: Exponent-plane separation
    description: IEEE 754 bit-reorder plus byte / nibble split isolates the exponent into its own plane. The resulting plane carries ≈ 2.6 bits/byte of entropy on trained weights; the raw byte stream appears near-uniform.
  - name: Microscaling-aware codecs
    description: An order-1 arithmetic coder fitted to MXFP4 E8M0 scale distributions compresses the scale plane to ≈ 0.16 of original. NVFP4 FP8-E4M3 scales route through an FP8-split chain.
  - name: Random-access container
    description: The .ptwm format bundles tensors with a name-indexed manifest, per-plane codec dispatch records, and hash-verified payloads. A reader fetches a single tensor without scanning the rest.
  - name: Native Rust core
    description: PyO3 extension with rayon-parallel encode and decode, zero-copy buffer protocol, and pure-Rust Huffman and rANS codecs. No C dependencies.
  - name: safetensors and HuggingFace integration
    description: The patch_safetensors() and patch_transformers() helpers decompress sibling .ptwm payloads inside the standard load_state_dict path; calling code requires no changes.
  - name: Command-line interface
    description: The ptwm compress and ptwm decompress commands accept single files, directories, and delta compression against a reference checkpoint.
---

## Round trip

```python [example.py]
from ptwm import Compressor, Decompressor, CompressionConfig, Format
import torch

config = CompressionConfig(input_format=Format.TORCH)
compressor, decompressor = Compressor(config), Decompressor()

tensor = torch.randn(1024, 1024, dtype=torch.bfloat16)
restored = decompressor.decompress(compressor.compress(tensor))
assert torch.equal(tensor, restored)
```

Run `pip install ptwm`.
It requires Python 3.12+, PyTorch 2.6+, and Linux.
The [quickstart](/quickstart) walks through installation and a first round trip.

## Expected ratios

Compressed bytes ÷ raw bytes; lower is better.
The ranges are theoretical per data type;
measured numbers across production checkpoints
(Llama 3, Mixtral, GPT-OSS, Qwen, DiT)
are on the [benchmarks page](/benchmarks).

| Data type | Ratio | Source of the gain |
| --- | --- | --- |
| `bfloat16`, `float16`, `float32` | ≈ 0.55 – 0.75 | Exponent-plane separation. |
| `float8_e4m3fn`, `float8_e5m2` | ≈ 0.70 – 0.85 | Nibble split and plane-aware Huffman. |
| MXFP4 (FP4 + E8M0) | ≈ 0.86 – 0.90 | The FP4 nibble plane is near-uniform; the random-access container and the scale codec carry the gain. |
| NVFP4 (FP4 + FP8-E4M3) | ≈ 0.90 | As MXFP4, with an FP8-aware scale codec; FP4 nibbles dominate the residual. |

## API reference

The reference covers the [Python package](/api/ptwm)
and the [Rust crate](/api/ptwm-core).
