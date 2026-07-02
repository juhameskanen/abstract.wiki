# Deriving the Information Content of the Universe

## Basic Assumptions

As derived in Paper 3, the universe is a relaxed, random system rushing from a zero-entropy state toward full equilibrium. This process results in a typical entropy curve. From Paper 1, we also recall that the universe is static and finite, and that there are no external "bit-flippers." This provides the motivation for random bit-flipping: a single bit flip is the minimal possible change. Therefore, we assume that one bit flip determines the minimal temporal resolution.

Now we ask: if the information content of the universe were $n$ bits, what would be the maximum spatial and temporal resolutions? Let us take $n=3$ as an example, which yields the following states:

|   | t=0 | t=1 | t=2 | t=3 | t=4 | t=5 | t=6 | t=7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bit 1** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| **Bit 2** | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| **Bit 3** | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |

Conclusion: the resolution of each spatial slice is $n$. At maximum, there can be $2^n$ spatial slices. So the maximum spatial resolution of $n$ bit universe is $n$, and the maximum temporal resolution would be $2^n$.

But as noted, there are no external bit-flippers to force the system to visit every single configuration toward full saturation. The only philosophically satisfactory explanation is a random process. As stated earlier, the minimal possible random change is a single bit flip.

This traces out a subset of all possible configurations, mapping to the classical Ehrenfest urn (1907)—the textbook model specifically constructed to explain thermodynamic relaxation.

$$
t_{\mathrm{bitflips}} \approx \frac{n}{4}\ln n.
$$

Now, if we knew the entropy evolution curve of any system, we could ask: what is the number of bits that yields such a curve?



## Spatial and Temporal Resolutions of the Universe

Given a universe of $n$ bits evolving as a purely entropic system under random bit flips, we ask: what are the resolutions of space and time?

### Spatial Resolution

We identify the entropy $S$ of the system with its spatial resolution in Planck units. For a system of $n$ bits, the maximum entropy is $n$, so the maximum spatial resolution is:

$$\Delta x_{\max} = n \cdot \ell_P$$

### Temporal Resolution

The system starts in a zero-entropy state (e.g., all bits set to zero). The minimal change is a single random bit flip. Under repeated random bit flips, the entropy grows approximately linearly with the number of flips in the early regime ($t \ll n$). The characteristic time to reach near-full equilibrium is $\Theta(n)$, but we will calibrate directly using the known point at the end of inflation.

### The Aspect Ratio

We define the aspect ratio as the ratio of spatial to temporal resolution. During the early entropic expansion, we have $S(t) \approx k \cdot t$ (where $k \approx \mathcal{O}(1)$), so the aspect ratio is large and determined by the calibration point.

### Calibration Against Inflationary Cosmology

We use the inflationary period as the best available realization of rapid entropic expansion from a near-zero entropy state.

#### Converting to Planck Units

Standard inflationary cosmology gives:

* **Duration:** $\Delta t \approx 10^{-35}\text{ s}$
* **Radial expansion:** $\Delta x \approx 10^{26}\text{ m}$

In Planck units, these become:

$$\Delta t_P \approx 1.86 \times 10^{8} \quad (\text{Planck times / bit flips})$$

$$\Delta x_P \approx 6.19 \times 10^{60} \quad (\text{Planck lengths})$$

At the end of inflation, the entropy has reached $S_{\mathrm{inf}} \approx 6.19 \times 10^{60}$.

## Solving for $n$

Since the maximum entropy of an $n$-bit system is $n$, and we have reached $S_{\mathrm{inf}} \approx 6.19 \times 10^{60}$ after $1.86 \times 10^8$ random bit flips, we solve numerically:

$$\Large \boxed{n \approx 6.19 \times 10^{60} \text{ bits}}$$

