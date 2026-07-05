- [[#Unsigned Integer → Signed Integer]]
- [[#How to Store Signed Integer]]
    - [[#Method 1 - Signed Bit Representation]]
    - [[#Method 2 - One’s Complement]]
    - [[#Method 3 - Two’s Complement]]
    - [[#Differences Between 1’s and 2’s Complement]]
- [[#Two’s Complement In more Detail]]
    - [[#The Rule for Two’s Complement (N bits) ]]
# Unsigned Integer → Signed Integer

An unsigned integer can only represent non-negative numbers. A signed integer can represent negative, positive and zero values.

Take the 8-bit unsigned integer (`uint8`) for example. It can have all 8 bits to represent number, so it ranges from `0` (binary form `0000 0000`) to `255` (binary form `1111 1111`, $\sum_{i=0}^{7} 2^i = 2^8 -1 = 255$) 

A signed integer needs to also track negative numbers, so for the same bits occupied, a signed integer has a max positive value roughly half of an unsigned integer.

# How to Store Signed Integer

## Method 1 - Signed Bit Representation

Use the most significant bit (MSB) for the sign: `0` for positive, `1` for negative. Use the remaining bits to represent magnitude. 

- Term: Most significant bit (MSB) and Lest significant bit (LSB)
    
    MSB: bit with the greatest value or weight (furthest to the left)
    
    LSB: bit with the lowest value (furthest to the right); determines even or odd
    

For a 8-bit signed integer

```
0 0 0 1 0 1 0 0 -> Positive number +20
1 0 0 1 0 1 0 0 -> Negative number -20
```

Range: $-(2 ^{n-1} -1 )$ to $2^{n-1} -1$

Two zeros: positive zero $+0$  as `0000 0000` and negative zero$-0$  as `1000 0000`

## Method 2 - One’s Complement

Positive number representation stay the same way as Method 1. Negative numbers are represented by flipping all the bits in its positive counterpart. 

For a 8-bit signed integer

```
0 0 0 1 0 1 0 0 -> Binary number     +20
1 1 1 0 1 0 1 1 -> One's compelement -20
```

Range: $-(2 ^{n-1} -1 )$ to $2^{n-1} -1$

Two zeros: positive zero $+0$  as `0000 0000` and negative zero$-0$  as `1111 1111`

**Benefit:** 

- The addition of the inverted value and the original always produce an “all ones” number → Zero
- The word “complement”: such pairs of mutually additive invers numbers

## Method 3 - Two’s Complement

This is how signed integers are really stored in modern computers.

Positive numbers representation still stay the same. To get its negative counterpart, we:

1. Invert all the bits (one’s complement)
2. Add 1 to the lest significant bit

```
0 0 0 1 0 1 0 0 -> Binary number      +20
1 1 1 0 1 0 1 1 -> One's compelement  -20
             +1
1 1 1 0 1 1 0 0 -> Two's compelment   -20
```

Range: $-(2 ^{n-1})$ to $2^{n-1} -1$

Only one zero now: `0000 0000`

Benefit: Handles arithmetic operations naturally 

## Differences Between 1’s and 2’s Complement

|  | One’s Complement | Two’s Complement |
| --- | --- | --- |
| Representation of Zero | Two <br> positive: `0000 0000` <br> negative: `1111 1111` | One <br> Only positive zero <br>  |
| Range | $-2^{n-1} -1$ to $2^{n-1} -1$ | $-2^{n-1}$ to $2^{n-1} -1$ |
| Arithmetic | Requires end-around carry | Simpler natural carry handling |
| Usage | Rarely used | Widely Used  |

---

# Two’s Complement In more Detail

See more on: https://www.cs.cornell.edu/~tomf/notes/cps104/twoscomp.html

## Rule for Two’s Complement (N bits)

The most significant bit has *negative weight*. For an 8‑bit number, the bits `b7 b6 b5 b4 b3 b2 b1 b0` represent:

```
value = -b7 × 2⁷ + b6 × 2⁶ + … + b0 × 2⁰
        ↑ negative weight 
```

**In practice**, to negate a number you: **invert all bits and add 1**.

- **Example 1:** Represent +5 and –5 in 8‑bit two’s complement
    
    +5 in binary: `00000101`
    
    To get –5: invert → `11111010`, add 1 → `11111011`.
    Check: `1×2⁷ + 1×2⁶ + 1×2⁵ + 1×2⁴ + 1×2³ + 0×2² + 1×2¹ + 1×2⁰`
    = –128 + 64 + 32 + 16 + 8 + 0 + 2 + 1 = –128 + 123 = –5
    
- **Example 2:** The 8‑bit ranges.
    
    Most positive: `01111111` = +127
    
    Most negative: `10000000` = –128
    
    There’s one more negative than positive because zero is “positive” (all zeros).
    

Two’s complement is used in essentially all CPUs because **addition works identically to unsigned addition.** Don’t need special hardware for negative numbers.