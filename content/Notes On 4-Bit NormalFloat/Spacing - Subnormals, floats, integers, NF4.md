- [[#What Does "Spacing" Actually Mean?]]
    - [[#Integers: Uniform (Evenly-Spaced) Everywhere]]
    - [[#Floats: Spacing Grows with Magnitude (Powers of 2)]]
    - [[#How Different Formats “Space” Their Representable Values ]]
- [[#Why Subnormals Are "Evenly-Spaced"]]
    - [[#Still a Gap to Zero?]]
- [[#NF4 and "Gaussian Spacing"]]
    - [[#The Core Idea of NF4]]
- [[#Summary]]

# What Does "Spacing" Actually Mean?

**"Spacing" = the gap between consecutive representable numbers.**

A number format can only represent *finitely many* values. If you plot them as dots on the number line, "spacing" is the distance between neighboring dots. Different formats space their dots differently.

## Integers: Uniform (Evenly-Spaced) Everywhere

Integers (two's complement) place dots **exactly 1 apart, everywhere**:

$$
\ldots, -2, -1, 0, 1, 2, 3, \ldots
$$

The gap is always $1$. Constant. The *representation* (two's complement) is the encoding. The *spacing* (uniform) is the consequence.

## Floats: Spacing Grows with Magnitude (Powers of 2)

For normal floats, **within each exponent band** $[2^e, 2^{e+1})$, there are $2^{23}$ evenly-spaced dots. But **the band itself doubles in width** each time $e$ increases. So:

- Between $1$ and $2$: spacing is $2^{-23}$
- Between $2$ and $4$: spacing is $2^{-22}$ (twice as big)
- Between $4$ and $8$: spacing is $2^{-21}$ (twice again)

The dots get **sparser** as numbers get bigger. So floats give *relative* precision (roughly constant number of significant digits), not *absolute* precision. Each doubling of magnitude doubles the spacing.

## How Different Formats “Space” Their Representable Values

<iframe src="/static/embeds/how_different_formats_space_their_representable_values.html" width="100%" height="850" style="border:none;"></iframe>

---

# Why Subnormals Are "Evenly-Spaced"

Look at the subnormal formula:

$$
(-1)^S \times 0.\text{mantissa} \times 2^{-126}
$$

The exponent is **frozen** at $-126$. It does not change as the value shrinks. Only the mantissa varies. 

Compare to normals: the exponent changes and causes the doubling-spacing. The mantissa is a 23-bit integer $M \in \{0, 1, 2, \ldots, 2^{23}-1\}$, and the value is:

$$
\text{value} = \frac{M}{2^{23}} \times 2^{-126} = M \times 2^{-149}.
$$

This is just **$M$ copies of the fixed step $2^{-149}$.** As $M$ steps $0, 1, 2, 3, \ldots$, the values step by exactly $2^{-149}$ each time. That's a constant gap, a *uniform spacing*, exactly like integers, but scaled by $2^{-149}$. Because the exponent is frozen, subnormals behave like *scaled integers*. A tiny uniform ruler from $0$ up to the smallest normal.

## Still a Gap to Zero?

The smallest positive subnormal is $2^{-149}$, and below it is $0$. So there's still one final gap of size $2^{-149}$ between the tiniest nonzero number and zero. But **that last gap is the same size as all the other subnormal gaps.** So instead of one *giant* gap (the size of the smallest normal $2^{-126}$ as in underflow) dropping straight to zero, we have many tiny equal steps. 

The underflow is "gradual" → lose precision bit by bit rather than all at once.

```mermaid
graph LR
    Z["0"] -->|"gap = 2⁻¹⁴⁹"| S1["2⁻¹⁴⁹<br/>smallest subnormal"]
    S1 -->|"gap = 2⁻¹⁴⁹"| S2["2×2⁻¹⁴⁹"] 
    S2 -->|"...uniform..."| SB["largest subnormal<br/>≈2⁻¹²⁶"]
    SB -->|"gap = 2⁻¹⁴⁹"| N1["2⁻¹²⁶<br/>smallest NORMAL"] 
    N1 -->|"gaps now GROW"| N2["normal range<br/>(spacing doubles each octave)"]
    style Z fill:#23,stroke:#8a
    style S1 fill:#23,stroke:#69b
    style SB fill:#23,stroke:#69b
    style N1 fill:#25,stroke:#6a6
```

---

# NF4 and "Gaussian Spacing"

Three spacing philosophies:

| Format | Spacing rule | Where precision is concentrated |
| --- | --- | --- |
| **Integers** | Uniform (constant gap) | Equally everywhere |
| **Floats** | Geometric (gap doubles per octave) | Near zero / small magnitudes (more dots there) |
| **Subnormals** | Uniform (frozen exponent) | A tiny uniform ruler near zero |
| **NF4** | Gaussian quantiles | Near zero, but *shaped to match a bell curve* |

## The Core Idea of NF4

NF4 is a 4-bit format → only $2^4 = 16$ representable values. 

The question is: **where should we place those 16 dots to lose the least information?**

Information optimal choice: **neural network weights are approximately Gaussian (bell-curve) distributed**, centered at $0$, which means most weights are small (near $0$), few are large (in the tails). So we want to **place more dots where weights are likely to be, and fewer where they're rare.**

This is the principle of *information-theoretically optimal quantization*: spend precision where the data lives.

🔗[[Computing the 16 NF4 Levels]] 

# Summary

**Spacing = how to distribute limited number of representable dots along the number line.**

- **Integers**: uniform spacing. Treats all magnitudes equally
- **Floats**: powers of 2. Huge data range, gives *relative* precision
- **Subnormals**: a uniform patch near zero to fill the abrupt gap to zero with even steps
- **NF4**: Gaussian. Data is bell-shaped around zero, so concentrate dots where data is dense.

NF4's Gaussian spacing deliberately uses *non-uniform* spacing to match a distribution.