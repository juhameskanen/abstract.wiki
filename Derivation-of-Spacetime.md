# Informational Derivation of Spacetime

## Assumptions (Conclusions as derived by the first three papers)

The universe is finite, informational, timeless and static, defined by $n$ bits, totaling $2^n$ configurations. 

By sorting these to increasing entropy order using random bit mutation, one gets a typical thermodynamical system rushing towards full equilibrium (max entropy $n$).



## Deriving Speed of Light $C$

Given input parameter: **$n$ (the number of bits)**.

We have one universal constant: **$c$ (the speed of light, which equals $1 \text{ space unit} / 1 \text{ time unit}$)**.

### 1. The Time Span Function: $t(n)$

The system takes $n \ln(n)$ bit-flips to reach equilibrium. Since 1 bit-flip is the minimum time resolution (1 Planck time unit, $t_P$), the total time span is simply:

$$
t_{\text{span}} = n \ln(n) \cdot t_P
$$

#### 2. The Space Size Function: $x(n)$

The only meaningful way to map  the number of bits to spatial resolution is $2^n$. Therefore, the maximum spatial size in fundamental units (Planck length units, $\ell_P$) is:

$$
x_{\text{size}} = 2^n \cdot \ell_P
$$


### How they choke on $n$ and connect via $c$

Because $c = \frac{\ell_P}{t_P} = 1$, we can express the physical space size and the time span relative to each other using *only* $n$ and $c$:

$$
x_{\text{size}}(n) = \frac{2^n}{n \ln(n)} \cdot c \cdot t_{\text{span}}
$$

This is the exact mathematical function that chokes in $n$.

It tells us that the spatial dimension ($2^n$) scales exponentially relative to the time dimension ($n \ln(n)$). 

