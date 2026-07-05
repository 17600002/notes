- [[#Normalized Numbers ]]
- [[#Case 1 - Subnormal Numbers ]]
    - [[#Underflow and Gradual Underflow]]
        - [[#Proof: The Biggest Subnormal]]
    - [[#Why Fixing the Exponent at -126]]
    - [[#Example of Subnormal]]
- [[#Case 2 - Zero ]]
- [[#Case 3 - Infinity ]]
- [[#Case 4 - NaN (Not a Number)]]
    - [[#Interesting Features of NaN]]
        - [[#Special values under the monotonic key (sorted by key)]]
- [[#Summary]]
    - [[#How This Connects to Quantization (a preview)]]


💡 **Normalized**, **denormal/subnormal**, special patterns and their edge cases

We categorize the numbers by its exponent field:

| Exponent bits | Category |
| --- | --- |
| `00000001` to `11111110` (1–254) | **Normalized** numbers |
| `00000000` (all zeros) | **Zero** or **Subnormal** |
| `11111111` (all ones) | **Infinity** or **NaN** |

---

# Normalized Numbers

(the usual case) 

These use the hidden-`1` trick. The value is:

$$
(-1)^S \times 1.\text{mantissa} \times 2^{(\text{exp bits} - 127)}
$$

The word **"normalized"** means the number has been written in that standard form with exactly one leading `1` before the binary point. 

- The implicit leading bit is `1`.

This covers the vast majority of numbers.

---

# Case 1 - Subnormal Numbers

💡 The hidden-bit, the fixed exponent of $-126$, gradual underflow, and the smallest subnormal $2^{-149}$.

**"Subnormal" and "denormal" are exactly the same thing.** "Denormal" is the older term. "Subnormal" is the modern preferred term. They are essentially the same.

**The problem subnormal numbers solve:** there’s nothing between the smallest normalized positive number and $0$.

The smallest normalized positive number is when exponent bits = 1 and mantissa = 0:

$$
1.0 \times 2^{-126} \approx 1.18 \times 10^{-38}
$$

When subtracting two nearly equal tiny numbers, we might get a result smaller than this but nonzero, and forced to round it to `0` (called "**underflow**"), losing information.

**The fix:** When the exponent bits are **all zeros**, IEEE 754 changes the rules:

1. The hidden leading bit becomes **`0`** instead of `1` (so the form is `0.mantissa`).
2. The real exponent is fixed at **`-126`** (not `0 - 127 = -127`).

$$
(-1)^S \times 0.\text{mantissa} \times 2^{-126}
$$

This lets us represent numbers in that gap, filling it with evenly spaced tiny values down toward zero. This way we trade away precision (fewer significant bits) for the ability to represent smaller magnitudes. This is called **gradual underflow**.

## Underflow and Gradual Underflow

**Underflow** means the result of an operation is closer to zero than the smallest *normal* representable number. In older, non‑IEEE systems this was usually handled by **flush‑to‑zero** (abrupt underflow): any value whose magnitude was below the threshold was simply set to zero. This is simple but creates a sudden gap between zero and the smallest representable non‑zero number, which can break numerical properties (e.g., `x - y` can evaluate to zero even when `x ≠ y`).

Gradual underflow is a feature of the IEEE 754 floating‑point standard that lets numbers “fade out” smoothly to zero instead of snapping abruptly to zero. It fills that gap with **subnormal** (denormalised) numbers. Instead of jumping straight to zero, the numbers lose precision bit‑by‑bit as they become smaller, finally reaching zero only when all bits are zero.

**How the largest subnormal connects smoothly to the smallest normal.** 

- The biggest subnormal is $(1 - 2^{-23}) \times 2^{-126}$
- The next number up is the smallest normal $1.0 \times 2^{-126}$.

They're exactly one step apart. This is the "seam" where gradual underflow stitches into the normal range.

### Proof: The Biggest Subnormal

Take the positive sign `s = 0` , the biggest mantissa is `0111 1111 1111 1111 1111 1111` or `7FFFFF` in hex form, denoted as `0x7FFFFF` 

In math form the significand corresponding to this biggest mantissa is 

$$
0.\underbrace{111\ldots1}_{23} {}_2 
= \sum_{k=1}^{23} 2^{-k}
= 1 - 0.\underbrace{000\ldots0}_{22}1_2 
= 1 - 2^{-23}
$$

- Geometric-series fact: "all ones after the point" equals "one minus the smallest place value."

So this the biggest subnormal is 

$$
1 \times (1 - 2^{-23}) \times 2^{-126}
$$

at $2^{-23} \times 2^{-126} = 2^{-149}$ distance from the smallest normal.

Exactly the same distance as the smallest subnormal $2^{-149}$ to $0$.

There are exactly $2^{23}$ evenly-spaced subnormal values between $0$ and the smallest normal number, each separated by a step of $2^{-149}$.

Subnormals behave like **fixed-point** numbers (evenly spaced), while normals behave like **floating-point** (spacing doubles every time the exponent increments). The subnormal region is where float "gives up" on its exponential spacing and falls back to a uniform grid. 

## Why Fixing the Exponent at `-126`

If subnormals used $2^{-127}$, there would be a spacing mismatch at the boundary between subnormals and the smallest normal $1.0 \times 2^{-126}$. Using $2^{-126}$ makes the subnormals line up *perfectly* with the normals

## Example of Subnormal

```
0 00000000 00000000000000000000001
```

Mantissa is just the last bit = $2^{-23}$. Value:

$$
0.00000000000000000000001_2 \times 2^{-126} = 2^{-23} \times 2^{-126} = 2^{-149}
$$

This (≈ $1.4 \times 10^{-45}$) is the **smallest positive float** that exists.

---

# Case 2 - Zero

When exponent bits = 0 **and** mantissa = 0, the value is **zero**. 

Note that because the sign bit can be `0` or `1`, there are technically **two zeros**:

```
0 00000000 00000000000000000000000   →  +0
1 00000000 00000000000000000000000   →  -0
```

Mathematically $+0 = -0$ and they compare as equal (`+0 == -0` is true), but their bit patterns differ and can behave differently (e.g., `1/+0 = +∞` but `1/-0 = -∞`).

If we compare them with the unsigned strategy:

- $+0 \to$ `0x80000000` = 2,147,483,648
- $-0 \to$ `0x7FFFFFFF` = 2,147,483,647
- Unsigned Strategy pseudo code
    
    ```c
    uint32_t MonotonicKey(float f) {
        uint32_t u = reinterpret_bits_as_uint(f);  // read as UNSIGNED
        if (u & 0x80000000)   return ~u;            // negative float: flip ALL bits
        else                  return u | 0x80000000;// positive float: set sign bit
        // then compare results as UNSIGNED int32
    } 
    ```
    

They become **adjacent** keys, differ by exactly 1, with $-0$ just barely below $+0$. So the sort treats them as distinct-but-neighboring, almost equal.

---

# Case 3 - Infinity

When exponent bits = all ones (`11111111`) **and** mantissa = 0:

$$
(-1)^S \times \infty
$$

```
0 11111111 00000000000000000000000   →  +∞
1 11111111 00000000000000000000000   →  -∞
```

When a number is too big to represent (overflow) we get infinity. Or from operations like `1.0 / 0.0`

Infinity sits at the extremes of number comparison:

- $+\infty$ has the **largest** exponent and zero mantissa, so it maps to the largest finite key among reals → it sits above every real number
- $-\infty$ maps to the smallest key, below everything

This is consistent with the ordering discussed in 🔗[[How Floats Are Compared]]

---

# Case 4 - NaN (Not a Number)

When exponent bits = all ones (`11111111`) **and** mantissa is nonzero:

```
x 11111111 [any nonzero mantissa]   →  NaN
```

NaN represents an undefined or unrepresentable result, like `0.0/0.0`, `∞ - ∞`, or `sqrt(-1)`. 

## Interesting Features of NaN

NaN has the **max** exponent and a **nonzero** mantissa. 

- As a bit pattern it sorts to the extreme ends, beyond the infinities
- But mathematically, **NaN compares as `false` to everything,** **including itself** (`NaN == NaN` is `false`)

So if we compare NaN as with the monotonic key trick (🔗[[How Floats Are Compared]]), we’d sort NaN beyond the infinities, but the *IEEE float comparison* says NaN is unordered with all values.

This is why bit-tricks for sorting must usually special-case NaN.

```
      NaN      ───▶  -∞  ───▶ negative ───▶  -0  ───┐
 (extreme keys)                 reals                   |
      NaN      ◀───  +∞  ◀─── positive ◀───  +0  ◀──┘     
 (extreme keys)                 reals     
```


### Special values under the monotonic key (sorted by key)

| Value     | Raw bits (hex) | Raw uint32 | Monotonic key |
| --------- | -------------- | ---------- | ------------- |
| NaN (b)   | 0xFFC00000     | 4290772992 | 4194303       |
| $-\infty$ | 0xFF800000     | 4286578688 | 8388607       |
| $-100$    | 0xC2C80000     | 3267887104 | 1027080191    |
| $-1$      | 0xBF800000     | 3212836864 | 1082130431    |
| $-0$      | 0x80000000     | 2147483648 | 2147483647    |
| $+0$      | 0x00000000     | 0          | 2147483648    |
| $+1$      | 0x3F800000     | 1065353216 | 3212836864    |
| $+100$    | 0x42C80000     | 1120403456 | 3267887104    |
| $+\infty$ | 0x7F800000     | 2139095040 | 4286578688    |
| NaN (a)   | 0x7FC00000     | 2143289344 | 4290772992    |

---

# Summary

| Name | Sign | Exponent bits | Mantissa | Implicit bit |
| --- | --- | --- | --- | --- |
| **Normalized** | any | 1 to 254 | any | `1` |
| **Subnormal** (= denormal) | any | all 0s (0) | nonzero | `0` |
| **Zero** ($\pm 0$) | any | all 0s (0) | all 0s (0) | — |
| **Infinity** ($\pm\infty$) | any | all 1s (255) | all 0s (0) | — |
| **NaN** ("Not a Number") | any | all 1s (255) | nonzero | — |

**Edge cases:** $\pm 0$ map to adjacent keys; $\pm\infty$ bound all the reals; NaN sorts to the extremes with the monotonic key trick but is *unordered* under true IEEE comparison.

| Name      | Sign | Exponent | Mantissa | Meaning           |
| --------- | ---- | -------- | -------- | ----------------- |
| $+0$      | 0    | all 0s   | all 0s   | positive zero     |
| $-0$      | 1    | all 0s   | all 0s   | negative zero     |
| $+\infty$ | 0    | all 1s   | all 0s   | positive infinity |
| $-\infty$ | 1    | all 1s   | all 0s   | negative infinity |

---

## How This Connects to Quantization (a preview)

Quantizing is choosing **which numbers the few bits can best represent.** This is exactly the design problem IEEE 754 solved, but with extreme constraints (4 bits instead of 32).

The key concepts map directly:

- **Where to place representable values** (the bias/exponent idea → NF4 places its 16 levels non-uniformly, clustered where neural network weights actually live).
- **The gap near zero problem** (subnormals → quantization formats care a lot about representing small values accurately, since many weights are near zero).
- **Non-uniform spacing** (floats are denser near zero, sparser far away → NF4 deliberately uses non-uniform spacing too, but follows a *normal distribution* rather than powers of two).

In fact, the "NF" in NF4 stands for **"NormalFloat".** It's a 4-bit data type whose 16 representable values are chosen to be optimal for data that follows a **normal (Gaussian) distribution**, which is roughly how neural network weights are distributed. Instead of spacing values by powers of 2 (like floats) or evenly (like integers), NF4 spaces them according to the quantiles of a Gaussian. 

See more on 🔗[[Spacing - Subnormals, floats, integers, NF4]]