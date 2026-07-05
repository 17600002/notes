- [[#The Core Idea: Scientific Notation]]
    - [[#1 - Binary Scientific Notation]]
    - [[#2 - The IEEE 754 Format FP32]]
        - [[#Point 1 - The hidden "1"]]
        - [[#Point 2 - The biased exponent ]]
        - [[#Point 3 - Special reserved values]]
    - [[#A Full Example: Encode 5.75]]
    - [[#A Decoding Example]]
- [[#Common Floating Point Formats ]]
- [[#More on Floating Point Representation]]
    - [[#Why "Floating" Point?]]
    - [[#Important: Not Everything Fits ]]
- [[#Summary ]]

# Floating Point Representation

# The Core Idea: Scientific Notation

The core idea behind floating point representation is scientific notation, but in binary form.

Recall scientific notation for a decimal number:

$$
+ 6.022 \times 10^{23}
$$

This has three parts:

- A **sign** (positive here)
- A **mantissa** (also called *significand*): `6.022`
- An **exponent**: `23`

> Distinguish: **"Significand" vs "Mantissa"**
> Strictly
> 
> - *Significand* is the whole $1.\text{mantissa}$ (or $0.\text{mantissa}$)
> - *Mantissa* is just the fractional bits.
> 
> But both terms are used loosely.
> 

---

Floating point storage is **the same idea, but in binary**. Computers store numbers as:

$$
(-1)^{\text{sign}} \times 1.\text{mantissa} \times 2^{\text{exponent}}
$$

The layout describes details about how many bits each part gets:

```
Bit layout: [1 sign bit | 8 exponent bits | 23 mantissa (fraction) bits]
```

To convert a decimal number into FP32 form, we

1. First write it into binary scientific notation
2. Turn its sign, exponent and mantissa into binary form following IEEE 754 format
3. Place the corresponding values in bit layout

## 1 - Binary Scientific Notation

How to deal with binary fractions: just as decimal digits after the point mean $\frac{1}{10}, \frac{1}{100}, \dots$ , binary digits after the point mean $\frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \dots$:

| Bit position | ... | $2^1$ | $2^0$ | . | $2^{-1}$ | $2^{-2}$ | $2^{-3}$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Value | ... | 2 | 1 | . | 0.5 | 0.25 | 0.125 |

**Example:** Convert `5.75` to binary

- Integer part: $5 = 101_2$
- Fraction part: $0.75 = 0.5 + 0.25 = 2^{-1} + 2^{-2} = 0.11_2$
- So: $5.75 = 101.11_2$

In **binary scientific notation** (normalize so there's exactly one `1` before the point):

$$
101.11_2 = 1.0111_2 \times 2^2
$$

We moved the point 2 places left, so the exponent is `2`.

## 2 - The IEEE 754 Format FP32

The standard layout for a 32-bit float divides the bits like this:

```
 [ S ][   Exponent   ][          Mantissa         ]
  1 bit    8 bits                23 bits
```

| Field | Bits | Purpose |
| --- | --- | --- |
| **Sign (S)** | 1 | 0 = positive, 1 = negative |
| **Exponent** | 8 | the power of 2 (stored with a bias) |
| **Mantissa** | 23 | the fractional digits after `1.` |

---

Three points needs noticing:

### Point 1 - The hidden **"1"**

By definition a binary in it’s normalized form (exactly one `1` before the point)

$$
1.0111_2 \times 2^2
$$

**always starts with a leading `1`** 

Thus we could save 1 bit by only storing the part **after** the point (the mantissa). This gives a free extra bit of precision.

### Point 2 - **The biased exponent**

The exponent needs to represent both negative and positive powers (e.g., $2^{-5}$ and $2^{10}$). Normally we store signed integer with Two’s Complement.

(More on Two‘s Complement 🔗[[Integer Representations]])

But here we add a fixed **bias** of `127` to the real exponent before storing:

$$
\text{stored exponent} = \text{real exponent} + 127
$$

For example

- A real exponent of `2` is stored as `129`
- A real exponent of `-3` is stored as `124`.

This lets us compare floats more easily as if they were integers. See: 🔗[[How Floats Are Compared]] 

### Point 3 - **Special reserved values**

The exponent values of all-zeros (`0000 0000`) and all-ones (`1111 1111`) are reserved for special things (zero, infinity, NaN). 

| Exponent | Mantissa | Meaning |
| --- | --- | --- |
| all 0s | all 0s | $\pm 0$ |
| all 0s | nonzero | *denormal* (very tiny numbers) |
| all 1s | all 0s | $\pm \infty$ |
| all 1s | nonzero | NaN (Not a Number, e.g. $0/0$) |

More on these special values see: 🔗[[Four Special Value Categories ]]

---

## A Full Example: Encode `5.75`

**1. Sign bit:** The number is positive → `S = 0`

**2. Normalize:** $5.75 = 1.0111_2 \times 2^2$

**3. Exponent:** Real exponent is `2`. Add the bias:

$$
2 + 127 = 129 = 10000001_2
$$

**4. Mantissa:** Take the digits after the point in `1.0111` → mantissa is `0111`. Pad with zeros on the **right** to fill 23 bits:

$$
0111000\,00000000\,0000000
$$

**Putting everything together:**

```
 S    Exponent          Mantissa
 0    10000001    01110000000000000000000
```

So `5.75` is stored as:

```
0 10000001 01110000000000000000000
```

## A Decoding Example

Now we try the reverse: given these bits, what is the number?

```
1 10000010 10100000000000000000000
```

**1. Sign:** `1` → negative.

**2. Exponent:** $10000010_2 = 130$. Subtract bias: $130 - 127 = 3$.

**3. Mantissa:** Put the hidden `1.` back in front:

$$
1.101_2
$$

**4. Reconstruct:**

$$
1.101_2 \times 2^3
$$

Move the point 3 places right: $-1101.0_2 = -(8 + 4 + 1) = -13$.

**Answer: `-13.0`**

---

# Common Floating Point Formats

| Name | Total bits | Sign | Exponent | Mantissa | Bias |
| --- | --- | --- | --- | --- | --- |
| **Half** | 16 | 1 | 5 | 10 | 15 |
| **Single** (`float`) | 32 | 1 | 8 | 23 | 127 |
| **Double** (`double`) | 64 | 1 | 11 | 52 | 1023 |

---

# More on Floating Point Representation

## Why "Floating" Point?

The name comes from the fact that the binary point isn't in a fixed position. It **floats** depending on the exponent. 

- A small exponent puts it near tiny fractions
- A large exponent puts it among huge numbers.

This is what lets a single 32-bit number represent values from roughly $10^{-38}$ to $10^{38}$. Note that floats give *relative* precision, not *absolute* precision. Floats with larger exponent gets less precision. This is because float space values by powers of 2. The idea of relative precision is also what make NF4 more accurate than normal INT4. 

More on relative precision see: [[Spacing - Subnormals, floats, integers, NF4]]

## Important: Not Everything Fits

Try converting `0.1` to binary:

$$
0.1_{10} = 0.0001100110011001100\ldots_2
$$

It **repeats forever**, just like $\frac{1}{3} = 0.333\dots$ in decimal

Since we only have 23 mantissa bits, we must round it. This is why in many programming languages:

```
>>> 0.1 + 0.2
0.30000000000000004
```

This is the unavoidable consequence of finite storage. Floating point values are *approximations*. When calculating a number too tiny to be represented, we’d be forced to round it to `0`. This phenomenon is called “underflow”.

More on underflow, see [[Four Special Value Categories# Case 1 - Subnormal Numbers]] 

---

# Summary

To represent a number in floating point representation:

1. Write the number in **binary**.
2. **Normalize** to `1.xxx × 2^e`.
3. **Sign bit** = 0 or 1.
4. **Stored exponent** = real exponent + bias (127 for float).
5. **Mantissa** = the `xxx` digits after the point (the leading `1` is hidden).

$$
(-1)^{\text{sign}} \times 1.\text{mantissa} \times 2^{\text{exponent}}
$$

Example FP32 layout:

```
FP32 Bit layout: 
[1 sign bit | 8 exponent bits | 23 mantissa (fraction) bits]

    S           Exponent           Mantissa
    0           10000001           01110000000000000000000

```