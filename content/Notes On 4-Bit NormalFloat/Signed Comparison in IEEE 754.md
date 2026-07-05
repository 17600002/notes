- [[#The Bit Layout (float32) ]]
    - [[#Positives Work Perfectly]]
    - [[#Problem: Negatives Are Reversed]]
- [[#Comparison Strategy: Be Consistent]]
    - [[#Method 1 - Produce a Signed Key, Compare as Signed]]
    - [[#Method 2 - Produce an Unsigned Key, Compare as Unsigned]]
    - [[#Example for The Unsigned Strategy]]
        - [[#Example 1 - The float -100 ]]
        - [[#Example 2 - Ordering ]]
- [[#Summary ]]


# The Bit Layout (float32)

```
Bit layout: [1 sign bit | 8 exponent bits | 23 mantissa bits]
```

The sign bit is the **most significant** bit. If we read all 32 bits as an **unsigned** integer, we get this ordering of the number line:

```
unsigned int value:  small ────────────────────────────► large
                     [+0 ... +∞]            [−0 ... −∞]
float value:          0 ──────► +∞      then −0 ──────► −∞
```

## Positives Work Perfectly

For positive floats ($s = 0$), larger float = larger bit pattern. 

## Problem: Negatives Are Reversed

For negative floats ($s = 1$):

- More negative number = **larger magnitude** = larger exponent/mantissa bits.
- So $-100$ has *bigger* exponent bits than $-2$.
- As a raw integer, the bit pattern of $-100$ is **larger** than that of $-2$.

**The smaller (more negative) float has a larger exponent or mantissa.** The ordering is **flipped** for negatives

---

# Comparison Strategy: Be Consistent

The standard trick transforms the bits into a **monotonic** signed key. 

A **key** is an integer you derive from the float’s raw bit‑pattern. **Monotonic** means *order‑preserving*: for any two floats `a` and `b`,

```
a < b   ⟺   key(a) < key(b)   (using signed integer comparison)
```

---

In C-like pseudocode:

`reinterpret_bits_as_int` take these 32 bits and pretend they represent an integer. The bits don't change. Only the **interpretation** of them changes. The same 32 bits can be read two ways:

1. As unsigned `uint32` : value in $[0, 2^{32} - 1]$, all bits are magnitude
2. As signed `int32` (two’s complement): value in $[-2^{31}, 2^{3}， -1]$, top bit means positive or negative

Real C equivalents: `memcpy`, a `union`, or (since C++20) `std::bit_cast<uint32_t>(f)`

## Method 1 - Produce a Signed Key, Compare as Signed

```c
int32_t MonotonicKey(float f) {
    int32_t i = reinterpret_bits_as_int(f);         // read as SIGNED
    if (i < 0)            return  i ^ 0x7FFFFFFF;   // negative float: flip exp+mantissa, keep sign bit set
    else                  return  i;                // positive float: leave as is
    // then compare results as SIGNED int32
}
```

- `int32` 32‑bit signed integer `i`
    
    Two’s‑complement representation
    
- **`i ^ 0x7FFFFFFF` -** a bitwise XOR with constant `0x7FFFFFFF`
    
    `0x7FFFFFFF` in binary form is a single 0 at the most significant bit (bit 31) and zeros elsewhere
    
    ```
    0x7FFFFFFF  =  0111 1111 1111 1111 1111 1111 1111 1111 (binary)
    ```
    
    XOR with `1` flips a bit; XOR with `0` leaves it unchanged
    
    The expression **`i ^ 0x7FFFFFFF`** leaves the **sign bit unchanged** while flipping everything else
    

The signed comparison already understands the top bit as "negative", so positives (top bit `0`) naturally sit above negatives (top bit `1`). We just need to fix the *internal reversal* of negatives, which **`^ 0x7FFFFFFF`** does by flipping exponent + mantissa while leaving the sign bit alone

## Method 2 - Produce an Unsigned Key, Compare as Unsigned

```c
uint32_t MonotonicKey(float f) {
    uint32_t u = reinterpret_bits_as_uint(f);  // read as UNSIGNED
    if (u & 0x80000000)   return ~u;            // negative float: flip ALL bits
    else                  return u | 0x80000000;// positive float: set sign bit
    // then compare results as UNSIGNED int32
} 
```

- `uint32` **unsigned 32-bit integer**
    
    Interpret 32 bits as a plain non-negative whole number, using **base 2 (binary)**
    
    $$
    \text{value}=b_{31}⋅2^{31}+b^{30}⋅2^{30}+⋯+b_1⋅2^1+b_0⋅2^0
    $$
    
    Range: $0$ *to* $2^{32}-1$ = $4{,}294{,}967{,}295$.
    
- **`u & 0x80000000`** - a bitwise AND with constant `0x80000000`
    
    `0x80000000` is a 32-bit hexadecimal literal. In binary it is a single 1 at the most significant bit (bit 31) and zeros elsewhere
    
    ```
    0x80000000 = 1000 0000 0000 0000 0000 0000 0000 0000 (binary)
    ```
    
    0 AND x = 0, 1 AND 1 = 1
    
    The expression **`u & 0x80000000`** then sets **all places 0 except the most significant bit (bit31)**
    
    **→ `u & 0x80000000`** is non-zero if and only if the sign bit is `1` → Negative float
    
- **`u | 0x80000000`** - a bitwise OR with the constant `0x80000000`
    
    0 OR x = x, 1 OR x = 1
    
    The expression **`i | 0x80000000`** therefore **sets the sign bit to 1** and leaves all other bits **unchanged**
    
- **`~u`** - the **bitwise NOT** operator.
    
    It flips every bit of `u`: 0 becomes 1, 1 becomes 0.
    

We manually set/clear the top bit to arrange the halves, then compare as pure magnitude (unsigned).

**Positive floats** (`i | 0x80000000`): just *set* the sign bit to `1`. 

- This shifts all positives into the upper half, so they sit **above** the negatives. Their internal order is preserved (we only touched the top bit, equally for all).
- Values where the sign bit is 1 are negative two’s‑complement numbers, but now they represent positive floats

**Negative floats** (`~i`, flip everything): two effects at once.

1. Flipping the sign bit (which was 1) clears it → pushes negatives into the **lower** half, below all positives. 
2. Flipping the exponent and mantissa bits **reverses** their order → so $-100$ (big magnitude) now reads as *smaller* than $-2$. 

---

## Example for The Unsigned Strategy

### Example 1 - The float `-100`

The float **`-100`** has these 32 bits:

```
1 10000101 10010000000000000000000
^ sign     ^ mantissa
  ^^^^^^^^ exponent
```

Now read **all 32 bits** straight as an unsigned base-2 number:

```
1100 0010 1100 1000 0000 0000 0000 0000   (binary)
```

Adding up the powers of 2 where there's a **`1`** gives the decimal **3,267,887,104** → Raw bits (uint32). It's the same bits, just *interpreted* as a number.

- Decimal: $\sum b_i 2^i$

<iframe src="/static/embeds/reinterpret_bits.html" width="100%" height="500" style="border:none;"></iframe>


---

### Example 2 - Ordering

This table sorts floats by true value. The **raw uint** (`uint32` in decimal) column jump around for negatives, while the **monotonic key** column increases steadily.

| Float value | Raw bits (uint32) | Raw order OK? | Monotonic key | Key order OK? |
| --- | --- | --- | --- | --- |
| **-100** | 3267887104 | Yes | 1027080191 | Yes |
| **-2** | 3221225472 | No | 1073741823 | Yes |
| **-1** | 3212836864 | No | 1082130431 | Yes |
| **-0.5** | 3204448256 | No | 1090519039 | Yes |
| **0** | 0 | No | 2147483648 | Yes |
| **0.5** | 1056964608 | Yes | 3204448256 | Yes |
| **1** | 1065353216 | Yes | 3212836864 | Yes |
| **2** | 1073741824 | Yes | 3221225472 | Yes |
| **100** | 1120403456 | Yes | 3267887104 | Yes |

---

# Summary

| Case         | What's stored                        | Naive int compare | Fix                                                                   |
| ------------ | ------------------------------------ | ----------------- | --------------------------------------------------------------------- |
| **Positive** | sign=0, bits ascend with value       | Works directly    | Set sign bit (`i\|0x80000000`) to lift above negatives                |
| **Negative** | sign=1, bits ascend with *magnitude* | Reversed          | Flip **all** bits (`~i`): clears sign **and** reverses internal order |

A more negative float has the larger exponent/mantissa bits. This is why we must flip those bits (not just the sign) to restore the correct ordering.