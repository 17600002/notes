- [[#Why Do We Need Blocks?]]
    - [[#How the Chopping Actually Works ]]
    - [[#How to Decide Block size? ]]
- [[#Double Quantization]]
    - [[#The Overhead Problem]]
    - [[#Quantizing the Quantizers ]]
        - [[#Why 8-bit and not NF4 for the scales? ]]
- [[#Summary]]

# Why Do We Need Blocks?

The NF4 levels only span $[-1, 1]$ while real weights can have a large range. Before mapping, we normalize. But over what group of weights do we compute the normalization constant?

**Two extremes, both not ideal:**

1. **One scale for the whole tensor:** cheap (one scale), but a single huge outlier weight can set the scale for millions of weights, squashing all the normal ones into a tiny sub-range and wasting most levels.
2. **One scale per weight:** perfect normalization, but nee to store as many scales as weights → zero compression

Processing in block makes a compromise: we first chop the flattened weight tensor into contiguous chunks of size $B$, then give each block its own scale. This localizes the effect of outliers (a big weight only ruins its own neighbors) while keeping scale overhead small.

$$
\text{scale} = \max_{i \in \text{block}} |w_i|
$$

Each weight is divided by its block's scale (bringing it to $[-1,1]$), then mapped to the nearest NF4 level. To dequantize, multiply back by the scale. **One FP32 scale per 64 weights.**

## How the Chopping Actually Works

The weight tensor is **flattened to 1D** and sliced into consecutive runs of $B$ elements:

```
flattened weights:  [ w0 w1 w2 ... w63 | w64 ... w127 | w128 ... w191 | ...]
                     └─── block 0 ────┘ └── block 1 ──┘ └── block 2 ──┘ ...
                          scale s0          scale s1        scale s2    ...
```

For each block:

1. Compute $s = \max_i |w_i|$ over the block (the "absmax").
2. Normalize: $\hat{w}_i = w_i / s$, bringing every value into $[-1, 1]$.
3. For each $\hat{w}_i$, find the **nearest of the 16 NF4 levels,** store its **4-bit code**.
4. Store the scale $s$ (which double-quant then compresses).

## How to Decide Block size?

Trade precision for compression efficiency:

| Smaller $B$ (e.g., 32) | Larger $B$ (e.g., 128) |
| --- | --- |
| Better precision (scale fits local weights tightly) | Worse precision (outliers affect more weights) |
| More scales → more overhead | Fewer scales → less overhead |
| Less compression | More compression |

The overhead per weight is $\frac{\text{scale bits}}{B}$. Doubling $B$ halves the overhead, but each scale now has to cover twice as many (potentially more varied) weights. **`bitsandbytes`** uses **$B = 64$.** 

The double-quant blocks (grouping the *scales*) use $B = 256$ by default, since scales are less sensitive. 

# Double Quantization

## **The Overhead Problem**

We need rooms to store the scales. With **64 weights per block** and **one FP32 (32-bit) scale per block**:

$$
\frac{32 \text{ bits}}{64 \text{ weights}} = 0.5 \text{ extra bits per weight}
$$

So a "4-bit" model is really costing 4.5 bits/weight, a 12.5% overhead.

## **Quantizing the Quantizers**

The fix: take all those FP32 scales and quantize them too. 

The scales themselves form a set of numbers we can block-quantize:

- Group the FP32 scales into blocks (e.g., 256 of them).
- Quantize each scale down to **8-bit** (an FP8-style format).
- Store one *second-level* FP32 scale per block of 256 first-level scales.

**The savings:**

$$
\underbrace{\frac{8}{64}}_{\text{8-bit scale per 64 wts}} + \underbrace{\frac{32}{64 \times 256}}_{\text{2nd-level scale}} \approx 0.127 + 0.002 = 0.129 \text{ bits/weight}
$$

Overhead is cut from **0.5 → ~0.13 bits/weight**, saving roughly 0.37 bits/weight. 

### **Why 8-bit and not NF4 for the scales?**

1. The scales are **always positive** (they're max absolute values) and **don't follow a Gaussian.** They have their own distribution, so NF4's bell-shaped levels would be a poor fit. A more uniform 8-bit format suits them better.
2. The scales are *precision-sensitive.* An error in a scale corrupts an entire block of 64 weights at once, so they need to be more accurate. 8 bits gives that safety margin while still saving lots of space versus 32 bits.

 `bitsandbytes`' double-quant uses an 8-bit format for the scales.

---

# Summary

After Double Quantization we have:

```
Level 2 (outer):  [ FP32 super-scales ]   ← one per 256 first-level scales
Level 1 (inner):  [ 8-bit scale codes ]   ← one per 64 weights, quantized
Level 0 (data):   [ 4-bit weight codes ]  ← two packed per byte
Constant:         [ 16-entry NF4 table ]  ← the levels from NF4
```