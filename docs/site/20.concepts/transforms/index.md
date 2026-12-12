---
title: Transforms
description: A complete catalogue of PTWM Preprocessing Graph nodes.
---

# Transforms

PTWM's Preprocessing Graph (PPG) routes every tensor through a typed DAG of preprocessing operations, known as **transforms**. 

Each transform alters the structure or layout of the tensor's bytes to prepare them for entropy coding, exposing skewed distributions or aligning bitwise structures (like IEEE 754 exponents) onto byte or nibble boundaries.

## Available Transforms

- [Alpha-Stable Normalize](/concepts/transforms/alpha-stable-normalize)
- [Bit Reorder](/concepts/transforms/bit-reorder)
- [Block Microscaling Repack](/concepts/transforms/block-microscaling-repack)
- [Burrows-Wheeler](/concepts/transforms/burrows-wheeler)
- [Byte Split](/concepts/transforms/byte-split)
- [Concat](/concepts/transforms/concat)
- [Delta](/concepts/transforms/delta)
- [Index Bitwidth Pack](/concepts/transforms/index-bitwidth-pack)
- [IntDelta](/concepts/transforms/int-delta)
- [Mantissa Zero Strip](/concepts/transforms/mantissa-zero-strip)
- [Move to Front](/concepts/transforms/move-to-front)
- [MxFp4 Deinterleave](/concepts/transforms/mxfp4-deinterleave)
- [Predictor XOR](/concepts/transforms/predictor-xor)
- [Reshape](/concepts/transforms/reshape)
- [Spherical Normalize](/concepts/transforms/spherical-normalize)
