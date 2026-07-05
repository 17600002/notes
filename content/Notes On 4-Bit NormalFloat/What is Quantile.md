- [[#Definition]]
    - [[#CDF and its inverse, the Quantile function]]
- [[#The Gaussian Quantile Function & Error Function]]
    - [[#What Is erf ?]]
    - [[#Inverting to Get the Quantile]]

Ref: https://statproofbook.github.io/P/norm-cdf

# Definition

**Definition.** For a random variable $X$, the quantile function $Q_X(p)$ answers: *"What value $x$ has probability $p$ of $X$ falling below it?"* 

Formally, it's the **inverse of the CDF** (cumulative distribution function):

$$
Q_X(p) = F_X^{-1}(p), \quad \text{where } F_X(x) = P(X \le x).
$$

Example:

- If $Q_X(0.9) = 2\text{ m}$ → $90\%$ of people are shorter than  $2 \text{ m}$  → people with $2\text{m}$ height is in the top $10\%$.
- The quantile function just goes **backwards**: you feed it a probability, it returns the threshold value.

## CDF and its inverse, the Quantile function

Top: CDF $F(x) = P(X \leq x)$ rises from $0$ to $1$. Feed it a value $x$, get a probability $p$

Bottom: Quantile $Q(p) = F^{-1}(p)$ is the SAME curve reflected. Feed it a probability $p$, get the value $x$. 

Move the slider!

<iframe src="/static/embeds/cdf_and_its_inverse_the_quantile_function.html" width="100%" height="1000" style="border:none;"></iframe>

---

# The Gaussian Quantile Function & Error Function

For $X \sim \mathcal{N}(\mu, \sigma^2)$, the cumulative distribution function (CDF) is:

$$
F_X(x) = \frac{1}{2}\left[1 + \operatorname{erf}\!\left(\frac{x-\mu}{\sigma\sqrt{2}}\right)\right].
$$

## What Is $\text{erf}$ ?

The **error function** is the (rescaled) integral of the Gaussian bell:

$$
\operatorname{erf}(z) = \frac{2}{\sqrt{\pi}} \int_0^z e^{-t^2}\, dt.
$$

It's just "the area under the bell from $0$ to $z$," normalized so that $\operatorname{erf}(\infty) = 1$ and $\operatorname{erf}(-\infty) = -1$. 

- It shows up because you *cannot* write the Gaussian's integral with elementary functions
- So mathematicians gave that integral a name: `erf`.

## Inverting to Get the Quantile

Set $F_X(x) = p$ and solve for $x$:

$$
p = \frac{1}{2}\left[1 + \operatorname{erf}\!\left(\frac{x-\mu}{\sigma\sqrt 2}\right)\right]
$$

$$
2p - 1 = \operatorname{erf}\!\left(\frac{x-\mu}{\sigma\sqrt 2}\right)
$$

$$
\operatorname{erf}^{-1}(2p-1) = \frac{x-\mu}{\sigma\sqrt 2}
$$

and we get the Quantile function:

$$
\boxed{\,x = Q_X(p) = \mu + \sigma\sqrt 2 \cdot \operatorname{erf}^{-1}(2p-1)\,}
$$

The **inverse error function** $\operatorname{erf}^{-1}(y)$ answers: *"what $z$ gives $\operatorname{erf}(z) = y$?"* 

- It has no closed form (like `erf` itself), so it's computed numerically
- But conceptually it's just "undo the bell-integral."
- The $(2p-1)$ shifts $p \in [0,1]$ into $\operatorname{erf}$'s natural domain $[-1,1]$.