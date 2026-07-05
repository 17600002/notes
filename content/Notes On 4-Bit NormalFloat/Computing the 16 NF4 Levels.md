- [[#Two Spacing Strategies]]
    - [[#1 - The Uniform Spacing Approach ]]
    - [[#2 - The Right Way: Quantiles ]]
- [[#The QLoRA Construction]]
    - [[#Step 1 - Choose the Probability Points]]
    - [[#Step 2 - Evaluate the Quantile Function]]
    - [[#Step 3 - Normalize into [−1,1] ]]
- [[#Asymmetry and Exact Zero]]
    - [[#The Asymmetry Fix]]
- [[#Why This Is "Information-Theoretically Optimal" ]]
- [[#The Resulting Table ]]
    - [[#Bit-Packing Detail ]]
- [[#Summary]]
---
Goal: We have 4 bits, corresponding to 16 available numbers. We want to place 16 real numbers so that, *for Gaussian-distributed data*, quantization error is minimized. 

The key idea is **information-theoretically optimal quantization**: put more levels where there are more data.

---

# Two Spacing Strategies

## 1 - The Uniform Spacing Approach

For a Gaussian distribution, most values cluster near $0$ and few live in the tails

The naive approach spaces levels **uniformly**: $-1, -\frac{14}{15}, \ldots, +1$. This places just as many levels in the empty tails as in the crowded center, thus wastes resolution. 

## 2 - The Right Way: Quantiles

We want each of the 16 levels to be equally *likely.* Each should "own" the same amount of probability mass. This is the idea of a **quantile**: divide the Gaussian's area under the curve into equal slices, and place a level at the center of each slice.

---

# The QLoRA Construction

The construction uses the Gaussian's **quantile function** $Q(p)$ . This is the inverse of its cumulative distribution: "given a probability $p$, what value sits at that percentile?"

More on quantiles, see 🔗[[What is Quantile]] 

## Step 1 - **Choose the Probability Points**

We want 16 levels. Split the probability range into evenly spaced points and take the quantile at each. Roughly:

$$
p_i = \frac{i + \text{offset}}{16}, \quad i = 0, 1, \ldots, 15
$$

A small `offset` keeps us away from $p=0$ and $p=1$, where the Gaussian quantile blows up to $Q(0) = -\infty$ and $Q(1) = +\infty$. The offset pulls the endpoints in from the infinite tails to finite, sensible quantiles.

## Step 2 - Evaluate the Quantile Function

Compute $Q(p_i)$ for each point. This gives 16 raw values, densely packed near $0$ and spreading out toward the tails.

Ref: https://statproofbook.github.io/P/norm-qf.html

For random variable $X \sim \mathcal{N} (\mu, \sigma^2)$, the quantile function is

$$
Q_X (p) = \mu + \sigma \sqrt{2} \cdot \text{erf}^{-1} (2p-1)
$$

where $\text{erf}^{-1}(x)$ is the inverse error function. Take the midpoint of the quantile for each piece:

$$
q_i = \frac{1}{2}\left(
Q_X(\frac{i}{2^k + 1}) + Q_X(\frac{i+1}{2^k+1})
\right)
$$

An example NF4 16 levels placed at Gaussian quantiles: 

<iframe src="/static/embeds/nf4-16_levels_placed_at_gaussian_quantiles.html" width="100%" height="600" style="border:none;"></iframe>


In the FP32 section we discussed relative precision ✨[[Floating Point Representation]] 

In fact **quantization is the art of deciding where to place a limited number of representable values.** 

- IEEE 754 places them by powers of two (great for general numbers).
- NF4 places them by Gaussian quantiles (great for neural weights).

It’s the same fundamental question, with different answer for a different distribution. Compare the different choice of “levels” for different spacing: 

- Integers would place these 16 lines evenly;
- Floats would cluster them near 0 by powers of 2;
- NF4 clusters them to match the bell.

More on spacing 🔗[[Spacing - Subnormals, floats, integers, NF4]] 

---

In practice they assumed a standard $\mathcal{N}(0,1)$ rather than $\mathcal{N}(0,\sigma)$. This is safe because only need each block to be *approximately* Gaussian-shaped and centered at ~$0$, and the next step rescales every block into **$[-1,1]$**, absorbing the block's actual $\sigma$ into the scale factor $s$. 

---

## **Step 3 - Normalize into $[-1, 1]$**

First divide all values by the largest absolute one, so the levels fit in $[-1, 1]$

$$
w_{\text{norm}} = \frac{w}{\max_j |w_j|} \in [-1, 1].
$$

The per-block scale is $s = \max_j |w_j|$

Then map each normalized weight to the nearest of the 16 fixed NF4 levels. Store the scale and the index, and we are done.

---

# Asymmetry and Exact Zero

You might have noticed the levels in the above diagram is not entirely symmetric. This is because real neural network weights include **many exact or near-zero values** (from initialization, pruning, ReLU-dead units, etc.) but a **symmetric** 16-level quantile scheme has an **even** count pairs mirrored around $0$ with no center point. 

If NF4 had *no* level exactly at $0$, every zero weight would map to its most adjacent level, causing a systematic error on the most common value. Therefore we want a level exactly at `0.0` so those quantize with zero error. 

## The Asymmetry Fix

QLoRA's **build two separate quantile sets and merge them, dropping one duplicate zero.**

For 4-bit $k = 4$

1. Compute the negative side using $2^{k-1}= 8$ quantiles for range $[\ldots, 0]$ → values including a $0$
2. Compute the positive side using $2^{k-1}+1 = 9$ quantiles for $[0, \ldots]$ → also includes a $0$
3. **Concatenate and remove the duplicated $0$**, leaving **7 negative + 1 zero + 8 positive = 16** levels

We get a slight asymmetry with 8 positive and 7 negative and exactly one level at **$0.0$**, and all 16 available numbers are used, no space wasted.

We could use an odd number of levels, for example 15, to have a level at 0, but that would waste one number available.

---

# Why This Is "Information-Theoretically Optimal"

The goal of quantization is to **minimize expected error** given the data distribution. Information theory says: place levels so each "bin" carries roughly equal probability mass (equal-area slicing of the Gaussian). This minimizes quantization error for that distribution. And that is the core idea of NF4's quantile construction. **It's optimal *for* data that's Gaussian.**

The zero-forcing introduces a slight asymmetry to guarantee exact-zero representation. This is worth it considering zeros are very common and important in model weights.

---

# The Resulting Table

The 16 NF4 levels are computed **once, offline**, with `created_normal_map`. Offset, probability split and quantile functions are all **fixed.** (See https://github.com/bitsandbytes-foundation/bitsandbytes/blob/main/bitsandbytes/functional.py#L168)

The result is a look-up table approximately as these fixed constants:

| Index (4-bit) | Binary | NF4 value | Region |
| --- | --- | --- | --- |
| 0 | 0000 | -1.000000 | negative (7 levels) |
| 1 | 0001 | -0.696193 | negative (7 levels) |
| 2 | 0010 | -0.525073 | negative (7 levels) |
| 3 | 0011 | -0.394917 | negative (7 levels) |
| 4 | 0100 | -0.284441 | negative (7 levels) |
| 5 | 0101 | -0.184773 | negative (7 levels) |
| 6 | 0110 | -0.091050 | negative (7 levels) |
| 7 | 0111 | **0.000000** | **EXACT ZERO** |
| 8 | 1000 | 0.079580 | positive (8 levels) |
| 9 | 1001 | 0.160930 | positive (8 levels) |
| 10 | 1010 | 0.246112 | positive (8 levels) |
| 11 | 1011 | 0.337915 | positive (8 levels) |
| 12 | 1100 | 0.440710 | positive (8 levels) |
| 13 | 1101 | 0.562617 | positive (8 levels) |
| 14 | 1110 | 0.722957 | positive (8 levels) |
| 15 | 1111 | 1.000000 | positive (8 levels) |

So the **shape** (Gaussian) is handled once by the fixed quantile table. The **scale** (per-block $\sigma$, roughly) is handled by the per-block absmax $s$. With NF4 we get a **fixed 16-value** table and a bunch of **per-block scale.**

## Bit-Packing Detail

Since each code is 4 bits and memory is byte-addressed (8 bits), `bitsandbytes` **packs two codes per byte**:

```
one byte:  [ code_A (4 bits) | code_B (4 bits) ]
            high nibble         low nibble
```

> A nibble is a 4 bits, half a byte


So for a block of 64 weights → 64 codes → **32 bytes** per block. Before double quantization we have:

```
Level 1 (inner):  [ 32-bit scale raw   ]  ← one per 64 weights, not quantized yet
Level 0 (data):   [ 4-bit weight codes ]  ← two packed per byte
Constant:         [ 16-entry NF4 table ]  ← the levels from NF4
```

---

# Summary

To compress floating point to NF4 format:

1. Take a standard normal distribution $\mathcal{N}(0,1)$
2. Cut it into 16 equal-probability bins with a slight asymmetry so we have $0$
3. Put a representative value at the **center** of each bin (the quantile midpoint)
4. Normalize so the range is $[-1, 1]$,
5. Save all the 4-bit levels and the scale factor.

The bell curve is tall in the middle and thin in the tails, so equal area slices are narrow near $0$ wide in the tails. We get fine precision near zero, and coarse precision in on the edges. 

Because model follow Gaussian distribution, this spacing is information theoretically optimal.