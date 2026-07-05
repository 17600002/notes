- [[#The Stored State (with Double-Quant) ]]
- [[#The Unpacking Sequence ]]
    - [[#Step 1 - Recover the Block's Scale ]]
    - [[#Step 2 - Unpack the 4-bit Codes]]
    - [[#Step 3 - Look Up the NF4 Levels]]
    - [[#Step 4 - Rescale to Recover the Weight]]
    - [[#Step 5 - Do the matmul, then Discard]]
    - [[#On-the-Fly]]
        - [[#Why this is fast enough to be "on-the-fly"? ]]
- [[#The Full Process]]

# Dequantize On-the-Fly

# The Stored State (with Double-Quant)

```
Level 2 (outer):  [ FP32 super-scales ]   ← one per 256 first-level scales
Level 1 (inner):  [ 8-bit scale codes ]   ← one per 64 weights, quantized
Level 0 (data):   [ 4-bit weight codes ]  ← two packed per byte
Constant:         [ 16-entry NF4 table ]  ← the levels from NF4
```

Froze base model: 

- The base model weights are frozen and stored as NF4 (**4-bit**).
- The scale factors are stored as FP8 (8-bit)
- The double scale factors are stored as FP32 (32-bit)

LoRA adapter: The LoRA adapters are small, trainable, and stored in BF16 or FP16 (**16-bit)**. 

# The Unpacking Sequence

## Step 1 - **Recover the Block's Scale**

**Undo double quant**

The block's real scale was quantized to 8 bits. To restore it:

$$
s = (\text{8-bit scale code, read as its FP8 value}) \times (\text{FP32 super-scale for this group})
$$

This gives back an approximate FP32 scale $s$ for the block.

## Step 2 - Unpack the 4-bit Codes

Read the byte, split into two nibbles:

```
byte = 1011 0100
code_A = byte >> 4      = 0b1011 = 11
code_B = byte & 0x0F    = 0b0100 = 4
```

## Step 3 - **Look Up the NF4 Levels**

Index into the 16-entry table:

```
level_A = NF4_TABLE[11] = 0.3379
level_B = NF4_TABLE[4]  = -0.2844
```

## Step 4 - Rescale to Recover the Weight

Multiply that level by the block's **scaling factor** → recovers an approximate **16-bit** weight. 

**In compute dtype,** the `bnb_4bit_compute_dtype`

$$
w_A \approx \text{level}_A \times s, \qquad w_B \approx \text{level}_B \times s
$$

## Step 5 - Do the matmul, then *Discard*

The dequantized 16-bit block feeds the matrix multiply, is added to the LoRA path, and then **thrown away**. Only the 4-bit codes stays in memory.

During a forward pass through a layer:

```
                    (frozen)               (trainable, 16-bit)
   input  ──────▶  [NF4 base weight W]   ───▶  output_base
            |           ↓ dequantize
            │      [16-bit W_deq]
            │
            └───▶  [LoRA: B·A in 16-bit] ───▶  output_lora

   final output = output_base + output_lora
```

Note this happens **temporarily per matmul**

- The base model is *stored* in 4-bit, but *compute* still happens at 16-bit
- The gradients only flow into the LoRA adapters. The NF4 base weights are frozen, never updated
- Nothing dequantized is ever stored back.

## On-the-Fly

Means the dequantization process happens *temporarily,* per matrix-multiply. The dequantized values are **never stored.** They exist just long enough to do the math, then are discarded.

### Why this is fast enough to be "on-the-fly"?

The NF4 table lookup is 16 entries. It lives in fast registers/shared memory. Unpacking nibbles and rescaling are trivial arithmetic, **fused into the CUDA kernel** alongside the matmul. The dequantized values never make to slow global memory.

It's **memory-bound, not compute-bound:** The real bottleneck in LLM inference is *reading weights from memory*. Since 4-bit weights are 4 times smaller than 16-bit, this reads 4 times less data. Memory savings outweighs the extra dequantization math. 

---

# The Full Process

```
STORED (memory-resident)              ON-THE-FLY (per matmul, transient)
─────────────────────────            ────────────────────────────────────

 4-bit code ──┐
              ├─ unpack nibbles ───▶ index NF4 table ───▶ level ∈ [-1,1]
 (2 per byte)─┘                                              │
                                                             │  × scale
 8-bit scale ──┐                                             ▼
               ├─ × super-scale ───▶ FP32 scale s ───▶ FP16 weight ŵ
 FP32 super ───┘                                             │
                                                             ▼
                                                    ┌─────────────────┐
 LoRA A,B (16-bit, trainable) ─────────────────────►│  matmul + add   │───▶ output
                                                    └─────────────────┘
                                                             │
                                                    (dequantized ŵ discarded)
```