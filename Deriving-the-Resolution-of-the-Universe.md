# Deriving the Resolution of n-Bit Spacetime

## Assumptions

The universe is a single finite bitstring. It is static and timeless. There is no external agent, clock, or law that acts on it from outside. Time, wherever it appears below, is the internal traversal of an observer through the space of configurations — never an externally imposed parameter. Anything that requires an outside "bit-flipper" to make a choice is disallowed and must be replaced by a combinatorial or probabilistic argument that needs no such choice.



## 1$ — Definition of n

A bitstring of length $n$ is an ordered sequence of $n$ bits. $n$ is the **bit count** — the length of the string.

Examples:

- $n = 8$ for a byte.
- $n = 32$ for a 32-bit integer.

The $n$ bits can be arranged into $2^n$ distinct bitstrings (configurations).

We then ask: how can an $n$-bit string be interpreted as physical spacetime?


## 2$ — Spatial Dimensions (Space)

**Solution 1 — the rope.** Each one of the $2^n$ possible configurations describes one complete spatial slice (like a frame in an animation). The bitstring's $n$ bits are the spatial content of that slice.

- Spatial resolution: $n$ (bits per slice).
- Temporal resolution (naive upper bound): $2^n$ (number of distinct possible slices).
- Naive maximal resolution: $n \times 2^n$ — an absolute ceiling, not a claim that all $2^n$ configurations describe an observer, and not a claim that this bound is achieved (see §4 — it isn't).

Example spacetime $n=3$:

|   | t=0 | t=1 | t=2 | t=3 | t=4 | t=5 | t=6 | t=7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bit 1** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| **Bit 2** | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| **Bit 3** | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |

Each spatial slice is like a rope with knots. Number of knots is the spatial size. 
Resolution of the rope would go up with the Hamming distance (minimal differentiable structures, fabric of space)

Conclusion under this reading: $n$ bits = one spatial slice (content); $2^n$ possible slices = space of instants; observer traversal across distinct slices (configurations) = time.

This is minimal possible geometric interpretation of bitstring. Based on observational evidence, we don't live in 1D spatial universe.


**Solution 2 — the hypercube-sphere.** Instead of treating the bitstring as a rope, the emergent observer sees it maximally "rich" - as a hypercube. Map each bitstring $x\in\{0,1\}^n$ to $\hat x = (2x_1-1,\dots,2x_n-1)\in\{-1,1\}^n$ (standard $\pm1$/Ising-spin encoding). Every vertex of the $n$-cube, under this map, lands *exactly* on the sphere $S^{n-1}$ of radius $\sqrt n$ in $\mathbb R^n$ — not approximately, exactly, since $\|\hat x\|^2 = n$ for every $x$. This isn't a large-$n$ asymptotic result; it's true already at $n=3$. The rope-and-knot picture, generalized to the hypercube, becomes a walk confined to the surface of a sphere from the very first step — the sphere doesn't emerge gradually, it's the exact ambient geometry the whole time.

How would observer made of those binary vertices and edges would measure the size of her universe? By means of differentiable structures only. 
If all bits are zero there is only one possible emergent structure (point).

Let $k$ be the number of active *connections* (pairs of 1-bits). This is $\binom{k}{2}\sim k^2/2$. Size grows quadratically in $k$.

**Solution 3  —  ... ** Many arbitrary bitstring - geometry mappings studied (Paper-III), but they all fall between the above mentioned two extremes. 

Nothing internal to the bitstring dictates which topology (rope, hypercube, or otherwise) or which reading order it should be interpreted under — that choice is not handed to us by the bits themselves. The candidate resolution is anthropic/Solomonoff-style: the emergent observer interprets the bitstring under whichever topology maximizes her probability of existence.

Which geometric mapping maximizes the observers probability of existence?  

**N-dimensional Hypercube:** Maximally rich geometric interpretation. This also gives us spherical symmetry, we don't have to postulate it separately (as it is postulated in GR). 


## 3$ — Temporal Dimensions (Time)

Observational fact: the observer's traversal is *ordered* in the sense of tending toward higher-disorder configurations.

The meaningful temporal length of time is the answer to the question: what is the number of bit-flips that drive a bitstring of $n$ bits from zero entropy to full equilibrium.

Since there is no god dictating any specific path through the configurations, a philosophically sound mechanism is a **purely random, probability-driven process**, built from nothing but counting. 

Two interpretations exist:

**1. Minimal change (random walk):** the smallest possible change between two consecutive configurations is a single bit flip. Nothing smaller exists on a bitstring.

With no external law to choose *which* bit flips, the choice is uniform over the $n$ positions.

Starting from the all-zero string and repeatedly applying the blind flip rule induces a random walk that is exactly the classical **Ehrenfest urn process**. The number of time ticks to drive $n$ bits from zero entropy to full saturation is $\approx n/2$.

**2. Maximal change:** This is the classical birthday-paradox problem. There is no "one bit at a time"  rule whatsovever, the whole set of bits can change between two consecutive configurations. The temporal resolution spawned by $n$ bits is 2^{n/2}}$. 



## 4$ — Solving for n from two boundary points: calibration Against Inflationary Cosmology.

**The method.** Any physical system that (a) starts at zero spatial size, (b) evolves toward saturation along this curve, and (c) has **two independently known points** $(t=0, r=0)$ and $(t_1, r_1)$ — both expressed in Planck units via the postulate above — supplies exactly enough information to solve the one free parameter $n$ for that system: the value of $n$ that makes the model curve pass through $(t_1, r_1)$.

**Example A — black hole.**
- Point 1: $(t=0,\ r=0)$ — the singularity.
- Point 2: $(t_{\text{eh}},\ r_{\text{eh}})$ — the event horizon, where $r_{\text{eh}}$ is the horizon radius and $t_{\text{eh}}$ is the proper time for infall from horizon to singularity, both computed in Planck units from ordinary GR given only the black hole's mass.
- Time runs singularity → horizon, i.e. reversed relative to the model's "zero → equilibrium" direction; the curve is symmetric under this relabeling so the fit is unaffected.
- Equilibrium (entropy saturation) is assumed to sit at the event horizon.

**Example B — early universe (inflation).**
- Point 1: $(t=0,\ r=0)$ — the initial singularity.
- Point 2: $(t_{\text{inf}},\ r_{\text{inf}})$ — end of the inflationary period, in Planck units.


In physics, minimal spatial and temporal length is called the Planck length/time. In our model the minimal spatial length is one bit, and the minimal temporal length is one bit flip.


Standard inflationary cosmology gives for the inflationary epoch \cite{inflation}:
* Duration: $\Delta t \approx 10^{-35}$ s
* Radial expansion: $\Delta x \approx 10^{26}$ m

In Planck units:
$$
\Delta t_P = \frac{10^{-35}}{5.39\times10^{-44}} \approx 1.86\times10^{8}
\;\text{Planck times (bit-flip steps)},
$$

$$
\Delta x_P = \frac{10^{26}}{1.616\times10^{-35}} \approx 6.19\times10^{60}
\;\text{Planck lengths (spatial cells)}.
$$

The question: what is the number of bits in the system that after $\Delta t_P$ has reached spatial size $\Delta x_P$. 

Answer: more than there is available. There is no $n$ that could reach $\Delta t_P$  within $n$ max steps.  The system has built-in speed limit that is too low to describe the evolution of real universe.  

The model's own speed limit is currently violated. The curve $k(t)$ has maximum slope exactly 1 (at $t=0$), so any two-point fit requires $r_1/t_1 < 1$. For a solar-mass black hole (radius and infall time computed from standard GR): $r_{\text{eh}}/t_{\text{eh}} \approx 1.5$ — already over the limit, with no valid $n$. Using Bekenstein–Hawking entropy (area-based) instead of radius as the spatial point makes this dramatically worse, not better ($S_{\text{eh}}/t_{\text{eh}}$ scales linearly with black hole mass, reaching $\sim10^{39}$ for a solar mass). 

Candidates under investigation: the infall-time formula/equilibrium-point assumption may need revision, or the "1 bit-flip = 1 Planck time" postulate may need logarithmic mapping to make it compatible with standard linear time in physics. 



## 6$ — Spherical topology from finiteness + isotropy

*[This section concerns Solution 1's spatial embedding specifically; note that Solution 2 already gives an exact spherical embedding by construction, via a different route — see §2. The two results are not yet reconciled.]*

**Observation:** the universe is homogeneous and isotropic — it looks the same everywhere and in every direction.

**Standard result (Robertson–Walker / cosmological principle):** any space that is homogeneous and isotropic everywhere — not just from one vantage point — must be a constant-curvature space. There are exactly three: positive curvature (sphere $S^n$), zero curvature (flat $\mathbb{R}^n$), negative curvature (hyperbolic $H^n$). Isotropy alone does not distinguish between these three — flat space is exactly as homogeneous and isotropic as a sphere.

**What breaks the tie:** finiteness, already established as a first-principles axiom (§1 — the universe is a finite bitstring). Of the three constant-curvature geometries, $\mathbb{R}^n$ and $H^n$ are infinite in volume as simply-connected spaces; forcing them finite requires imposing additional, arbitrary topological identifications (e.g. a flat torus), which is not minimal. The sphere is the unique one of the three that is finite without requiring any extra imposed structure.

## Unresolved

Black hole calibration currently violates the model's own speed limit under two different spatial-resolution identifications (radius, and area/entropy). The problem may not be in the model itself, but in the mapping of bit-flip time to physical time. 
