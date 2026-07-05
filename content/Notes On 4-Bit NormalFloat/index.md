- [[#What is NormalFloat4]]
- [[#Data Types in Machine Learning]]
    - [[#FP32]]
    - [[#FP16 and BF16 ]]
- [[#How NormalFloat4 Works]]
    - [[#Overview]]
    - [[#The Detailed Quantization Process]]
    - [[#Configuration Example]]
- [[#Extended Reading]]

# What is NormalFloat4

NormalFloat4 (NF4) is an efficient 4-bit quantization format. It reduces memory usage dramatically while preserving model quality. This is done with Gaussian distributed spacing rather than even spacing so that precision matches the distribution of neural network weights.

In practice the models are often trained with 32-bit (FP32) or 16-bit (FP16 or BF16), nice for precision but too large to run on local computers. Quantization techniques trade precision for memory and speed, shrinking model to a size small enough to run on-device. 

NF4 is one of those quantization techniques that maps high-precision floats to 4 bits. It was proposed as a new data type in the [QLoRA paper](https://arxiv.org/pdf/2305.14314). To understand how NF4 works, we first recall how floating point numbers are stored.

# Data Types in Machine Learning

In Machine Learning (ML) model weights are usually stored as floating point numbers. The number of parameters and their precision, or data type, determine how large the model is.

## FP32

The standard data type in ML *training* is Float32 (FP32). A FP32 can store a number of a wide range with good precision with 32 bits:

```
Bit layout: [1 sign bit | 8 exponent bits | 23 mantissa (fraction) bits]
Range: ±1.4e-45 to ±3.4e+38
Precision: ~7 decimal digits
```

To understand how numbers are actually represented in FP32, read this first:

✨[[Floating Point Representation]]

FP32 was the original deep learning standard. While models are still typically *trained* in FP32 (or mixed precision), running *inference* at full 32-bit is now considered wasteful. Inference pass new data through the trained model to make a prediction thus does not require gradient updates. Smaller data formats in 16-bit or 8-bit are used to reduce memory.

## FP16 and BF16

FP16 stands for 16-bit Floating Point, or Half Precision. BF16 stands for 16-bit Brain Floating Point. They are stored in similar structure as FP32, but with less bits, and make **opposite** trade-offs:

| Format | Sign | Exponent | Mantissa | Range | Precision |
| --- | --- | --- | --- | --- | --- |
| **FP32** | 1 | 8 | 23 | huge | high |
| **FP16** | 1 | **5** | **10** | narrow (~$10^{\pm5}$) | better |
| **BF16** | 1 | **8** | **7** | huge (same as FP32) | worse |

BF16 keeps FP32's exponent (8 bits) but sacrifices mantissa. So BF16 has the **same dynamic range** as FP32. It won't overflow or underflow where FP32 wouldn't at the cost of precision. It has fewer significant digits thus coarser. 

FP16 does the reverse. It keeps more mantissa and less exponent. So FP16 has more precision but its narrow exponent range means large values overflow to infinity, causing training instabilities.

Transforming FP32 to FP16 or BF16 is a *rounding* operation:

- **FP32 → BF16** is almost trivial: since BF16 shares FP32's exponent, just **truncate (or round) the mantissa** from 23 bits to 7. Basically just chop off the low 16 bits.
- **FP32 → FP16** requires re-biasing the exponent (bias 127 → 15) and may overflow to $±\infty$ for large values, so it needs more care.

In practice BF16 is preferred for its matching range with FP32. Safe from overflow.

# How NormalFloat4 Works

## Overview

The original weights of the pre-trained base model are FP32, a 32-bit float per parameter. The model is first loaded with BF16 or FP16, a 16-bit float per parameter. NF4 maps each weight to one of **16 possible values** ($4$ bits = $2^4$ levels).

The 16 levels are **not evenly spaced.** They're spaced closer together near zero because neural network weights follow a bell-shaped Gaussian distribution (normal distribution) centered at $0$. This gives more precision where there's more density. 

Since the NF4 levels range from $[-1, 1]$, we need to normalize the weights. NF4 does per block, dividing all values within a block by its maximum absolute value. This is the block’s scaling factor, normally FP32 thus adds overhead. The QLoRA paper then introduces **Double Quantization** to compress the per-block scaling factors to FP8. The weights are stored in 4-bit in NF4 format.

When training the base model with LoRA layers, the original weight matrix stays frozen in 4-bit. But LoRA matrices compute datatype is usually BF16 or FP16 for better precision. The compute datatype need to agree for addition and matmul to work. So 4-bit weights are **dequantized on-the-fly to BF16 or FP16** and matrix multiplies happen in standard precision. 

| Component | Storage | Trainable |
| --- | --- | --- |
| Original weight matrix (frozen) | 4-bit NF4 | No |
| LoRA A (down-projection) | BF16/FP16 | Yes |
| LoRA B (up-projection) | BF16/FP16 | Yes |
| LoRA output = input · A · B | computed in BF16/FP16 | — |

## The Detailed Quantization Process

How are the 16 NF4 Levels computed and how are 16-bit floats mapped to the 16 levels: 

1️⃣[[Computing the 16 NF4 Levels]]

Why do we process weights in blocks and how to “Double Quantization” the scale factor:

2️⃣[[Block-Wise Quantization and Double Quantization]]

How to dequantize the quantized weights and scale factor for LoRA training:

3️⃣[[Dequantize On-the-Fly]]

## Configuration Example

An example `bitsandbytes` quantization config:

```python
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,                      # store base weights as NF4 (4-bit codes + scales)
    bnb_4bit_compute_dtype=torch.bfloat16,  # dequantize-on-the-fly to BF16 for each matmul
    bnb_4bit_use_double_quant=True,         # also quantize the per-block scales (0.5 → 0.13 bits/wt)
    bnb_4bit_quant_type="nf4"               # use the Gaussian-optimized 16-level grid
)
```

---

# Extended Reading

Floating point representation

🔗[[Integer Representations]]

🔗[[How Floats Are Compared]]

🔗[[Signed Comparison in IEEE 754]]

🔗[[Four Special Value Categories ]]

Relative precision

🔗[[What is Quantile]]

🔗[[Spacing - Subnormals, floats, integers, NF4]]