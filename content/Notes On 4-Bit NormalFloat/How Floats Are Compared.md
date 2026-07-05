- [[#Exponent Representation: Why Bias Instead of Two's Complement? ]]
    - [[#For Monotonicity]]
- [[#How Floats Are Compared ]]
    - [[#Example ]]
    - [[#Why Two's Complement Would Break This ]]
    - [[#Biased-Exponent ]]
- [[#The Float Comparison Trick Math Proof]]
    - [[#The Proof]]


The IEEE 754 Format FP32 see ✨[[Floating Point Representation]]

# Exponent Representation: Why Bias Instead of Two's Complement?

Exponent is stored as an **8-bit unsigned integer (`float32`).** It ranges from `0` to `255`. The real exponent is recovered by subtracting `127`:

$$
\text{real exponent} = \text{stored bits} - 127
$$

| Stored bits (unsigned) | Real exponent |
| --- | --- |
| `00000000` = 0 | reserved (special) |
| `00000001` = 1 | $1 - 127 = -126$ |
| `01111110` = 126 | $-1$ |
| `01111111` = 127 | $0$ |
| `10000000` = 128 | $+1$ |
| `11111110` = 254 | $+127$ |
| `11111111` = 255 | reserved (special) |

So the usable real exponent range is `-126` to `+127`.

## **For Monotonicity**

The whole point of the bias is this:

**Bigger stored exponent bits ↔ bigger real exponent ↔ larger number magnitude.**

The **unsigned ordering** of the exponent bits matches the ordering of the actual exponent values. `00000001` < `10000000` as unsigned integers, *and* $-126 < +1$ as real exponents. 

---

# How Floats Are Compared

Take two **positive** floats and look at their 32-bit patterns. Because of the layout:

```
[ S=0 ][   Exponent   ][          Mantissa         ]
```

Simply **read all 32 bits as a single unsigned integer** and compare those integers, and we get the correct ordering of the floats

- The sign bit is the most significant bit. For positive numbers it's `0`.
- The next 8 bits are the exponent. A larger exponent = a larger number, and since it's biased, larger exponent = larger integer value in those bit positions.
- The remaining 23 bits are the mantissa. If two numbers have the *same* exponent, the one with the bigger mantissa is larger → Bigger mantissa = bigger integer in those low bit positions.

So the comparison naturally **cascades**: 

- Exponent dominates (it's in higher bit positions)
- Mantissa only matters as when exponents tie.

Oder: "sign, then exponent, then mantissa"

The ordering happens naturally from treating the bits as one integer.

## Example

Compare `2.0` and `3.0`:

```
2.0 = 0 10000000 00000000000000000000000
3.0 = 0 10000000 10000000000000000000000
```

Same sign, same exponent. As integers, `3.0`'s pattern is larger (its mantissa has that leading `1`)

Compare `2.0` and `5.0`:

```
2.0 = 0 10000000 00000000000000000000000   (exp bits = 128)
5.0 = 0 10000001 01000000000000000000000   (exp bits = 129)
```

`5.0`'s exponent bits are larger, so its integer is larger. The exponent decided it before the mantissa even mattered. 

## Why Two's Complement Would Break This

Two's complement puts negative numbers at the *top* of the bit range:

| Real exponent | Two's complement bits | As unsigned int |
| --- | --- | --- |
| $+1$ | `00000001` | 1 |
| $+127$ | `01111111` | 127 |
| $-1$ | `11111111` | **255** |
| $-126$ | `10000010` | **130** |

A number with real exponent `-1` (a small number like `0.5`) would have exponent bits `11111111`, which as an unsigned integer is `255` → *larger* than a number with exponent `+127`

Thus the "compare as integers" trick won’t work:

```
Number      Actual exp   Two's compl exp bits    Biased (e+127) bits
0.25          -2          11111110               01111101 (125)
0.5           -1          11111111               01111110 (126)
1.0            0          00000000               01111111 (127)
2.0            1          00000001               10000000 (128)
4.0            2          00000010               10000001 (129)
```

With biased exponent, stored bits ascend in perfect sync with the numeric value. With two’s complement, 0.5 would look “bigger” than 2.0. 

## Biased-Exponent

The bias fixes this by shifting everything so that the smallest exponent maps to the smallest bits and the largest to the largest, preserving order. That’s why we need bias. It ****is chosen to **make magnitude comparison equivalent to unsigned integer comparison.**

**Note:** The integer-comparison trick works directly only for positive floats. For negative floats the sign bit is `1` (making them look like huge integers) and their ordering is *reversed* (more-negative = larger magnitude = larger integer). 

See signed comparison in: 🔗[[Signed Comparison in IEEE 754]] 

---

# The Float Comparison Trick Math Proof

A positive normal float is stored as:

$$
v = 1.m \times 2^{E}
$$

where the **mantissa** satisfies $1.m \in [1, 2)$ and $E$ is the (unbiased) exponent. 

The key fact is that **the exponent dominates** because the mantissa is locked into the range $[1, 2)$. So we can prove this statement:

$$
\text{If } a > b \text{ (integers), and } 1 \le s, t < 2, \quad\text{then}\quad s \cdot 2^{a} > t \cdot 2^{b}.
$$

## The Proof

Since $a > b$ are integers, $a \geq b + 1$ (integers). Then:

$$
s \cdot 2^a \geq 1 \cdot 2^a = 2^a = 2 \cdot 2^{a-1} \geq 2 \cdot 2^{b}
$$

On the other side:

$$
t \cdot 2^b < 2 \cdot 2^b.
$$

Chaining these:

$$
s \cdot 2^a \geq 2 \cdot 2^b > t \cdot 2^b
$$

Important limits to make this work:

1. The mantissa **floor** $s \geq 1$ keeps $s \cdot 2^a$ from shrinking.
2. The mantissa **ceiling** $t < 2$ keeps $t \cdot 2^b$ from growing past one extra factor of $2$.
3. The exponent gap is at least $1$, which exactly bridges the $2\times$ gap the mantissa can never close.

This is **why** comparing the bit patterns as integers works: the bits are laid out as `[sign | exponent | mantissa]`, with the exponent in the more significant position. A larger exponent always wins regardless of mantissa by the inequality above.