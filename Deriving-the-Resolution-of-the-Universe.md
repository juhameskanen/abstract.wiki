# Deriving the Resolution of n-Bit Spacetime

* Working derivation, static/timeless universe, no external dynamics assumed.*

**Ground rule for the whole derivation:** the universe is a single finite bitstring. It is static and timeless. There is no external agent, clock, or law that acts on it from outside. Time, wherever it appears below, is the internal traversal of an observer through the space of configurations — never an externally imposed parameter. Anything that requires an outside "god" to make a choice is disallowed and must be replaced by a combinatorial or probabilistic argument that needs no such choice.


## 1$ — Definition of n

A bitstring of length $n$ is an ordered sequence of $n$ bits. $n$ is the **bit count** — the length of the string — not to be confused with entropy or with $2^n$.

- $n = 8$ for a byte.
- $n = 32$ for a 32-bit integer.

The $n$ bits can be arranged into $2^n$ distinct bitstrings (configurations). This distinction matters because "information content" is ambiguous in casual usage — it is sometimes used to mean entropy, sometimes bit count. Here $n$ always means bit count.



## 2$ — From bitstrings to spacetime

**Question:** how can an $n$-bit string be interpreted as physical spacetime?

**Rejected earlier interpretation:** treating the $n$ bits as an address/pointer, giving $2^n$ spatial positions. This is wrong — a bitstring is not a coordinate label, it must describe the *contents* of the world at an instant.

**Correct new interpretation:** each one of the $2^n$ possible configurations describes one complete spatial slice. The bitstring's $n$ bits are the spatial content of that slice — not a pointer to it.

- Spatial resolution: $n$ (bits per slice).
- Temporal resolution (naive upper bound): $2^n$ (number of distinct possible slices).
- Naive maximal resolution: $n \times 2^n$. This is an absolute ceiling, not a claim that all $2^n$ configurations describe an observer, and not a claim that this bound is achieved (see §4 — it isn't).

Example spacetime $n=3$

|   | t=0 | t=1 | t=2 | t=3 | t=4 | t=5 | t=6 | t=7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bit 1** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| **Bit 2** | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| **Bit 3** | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |


Conclusion: the only self-consistent picture is — $n$ bits = one spatial slice (content); $2^n$ possible slices = space of instants; observer traversal across distinct slices = time.



## 3$ — The minimal-change rule (why single bit-flips, and why they drive disorder up)

Observation (not an imported law of physics — obtainable by looking at the universe even before thermodynamics was formalized): the observer's traversal is *ordered* in the sense of tending toward higher-disorder configurations. (Note: Solomonoff induction later gives a computable reason the past must look ordered/low-disorder; not used here.)

Since there is no god dictating this, the only philosophically acceptable mechanism is a **purely random, probability-driven process**, built from nothing but counting:

1. **Minimal change:** the smallest possible change between two consecutive configurations is a single bit flip. Nothing smaller exists on a bitstring.
2. **No preferred bit:** with no external law to choose *which* bit flips, the choice is uniform over the $n$ positions.
3. **The flip rule needs no notion of entropy.** The process is mechanical: pick one of $n$ positions uniformly at random, toggle it. No entropy computation, no before/after comparison, no lookup table. An emergent internal observer does not need to know what entropy is to end up in the next configuration — the rule is blind.
4. **Disorder increase is a theorem about the rule, not an input to it.** Starting from the all-zero string and repeatedly applying the blind flip rule induces a random walk on Hamming weight $k$ (number of 1-bits) that is exactly the classical **Ehrenfest urn process**: from state $k$, flip to $k+1$ with probability $\frac{n-k}{n}$, flip to $k-1$ with probability $\frac{k}{n}$. Since $k=0$ has zero probability of decreasing and $n-k > k$ whenever $k < n/2$, the walk drifts toward $k = n/2$ in expectation — with no entropy measure ever having been consulted to produce this drift.
5. **Measure-independence for large $n$.** Near $k = n/2$, the string is "typical" under essentially *any* reasonable disorder measure simultaneously (Hamming weight, sub-block Shannon entropy, algorithmic complexity, etc.), by concentration of measure on the hypercube $\{0,1\}^n$. This is why "entropy increases" survives regardless of which specific entropy definition one plugs in, for sufficiently large $n$ — it is a geometric fact about $\{0,1\}^n$, not a choice of measure.

Result: the flip rule is purely mechanical and needs no god and no entropy reference to run; entropy-increase is an emergent, measure-agnostic statistical fact *about* the rule's output, discovered after the fact rather than assumed.


## 4$ — Corrected temporal resolution: relaxation time, not $2^n$ and not $n \ln n$

The naive bound $n \times 2^n$ from §2 is not achieved. It's not meaningful to keep counting bit-flips past the point of statistical equilibrium: bits keep flipping after equilibrium is reached, but tracing further flips adds no further disorder — the system is already typical. ("Full equilibrium" here is a statistical, fuzzy threshold, not an exact one.)

The meaningful temporal length is therefore the answer to the question: what is the number of bit-flips that drive a bistring of $n$ bits from zero entropy to full equilibrium.

**Temporal resolution is therefore:**
$$\text{Resolution} = n \times \langle T_{\text{eq}} \rangle$$
where $\langle T_{\text{eq}}\rangle$ is the expected number of single-bit-flip steps for the Ehrenfest walk (starting at the zero string) to reach statistical equilibrium ($k \approx n/2$) — **not** a full enumeration of $2^n$ states, and **not** a "visit every state" coupon-collector count (both previously rejected).

**Therefore:**
$$\langle T_{\text{eq}} \rangle \sim \frac{n}{2} \qquad (\Theta(n), \text{ not } \Theta(n\ln n))$$
$$\text{Resolution} = n \times \langle T_{\text{eq}}\rangle \sim \frac{n^2}{2} \qquad (\Theta(n^2), \text{ not } \Theta(n^2 \ln n))$$


## 5$ — Solving for n from two boundary points (the calibration method)

**Postulate (must be stated explicitly, not left implicit — this is what licenses comparing unrelated physical systems on one footing, and is the step a critical reader will challenge first):**

$$
\text{One bit-flip} = \text{one Planck time.} \qquad \text{One unit of spatial resolution} = \text{one Planck length.}
$$

**The curve.** The bit-flip model predicts a universal *shape* for spatial size as a function of bit-flip count, fixed by §3–4:

$$
k(t) = \frac{n}{2}\left(1 - e^{-2t/n}\right)
$$

Written in dimensionless form ($k/n$ vs. $t/n$) the shape is the same for every $n$ — $n$ only rescales both axes. This is the same curve obtained by remapping de Sitter expansion from linear cosmic time to logarithmic bit-flip time (§4).

**The method.** Any physical system that (a) starts at zero spatial size, (b) evolves toward saturation along this curve, and (c) has **two independently known points** $(t=0, r=0)$ and $(t_1, r_1)$ — both expressed in Planck units via the postulate above — supplies exactly enough information to solve the one free parameter $n$ for that system: the value of $n$ that makes the model curve pass through $(t_1, r_1)$.

This is a two-point curve fit.

**Example A — black hole.**
- Point 1: $(t=0,\ r=0)$ — the singularity.
- Point 2: $(t_{\text{eh}},\ r_{\text{eh}})$ — the event horizon, where $r_{\text{eh}}$ is the horizon radius and $t_{\text{eh}}$ is the proper time for infall from horizon to singularity, both computed in Planck units from ordinary GR given only the black hole's mass.
- Time runs singularity → horizon, i.e. reversed relative to the model's "zero → equilibrium" direction; the curve is symmetric under this relabeling so the fit is unaffected.
- Equilibrium (entropy saturation) is assumed to sit at the event horizon.

**Example B — early universe (inflation).**
- Point 1: $(t=0,\ r=0)$ — the initial singularity.
- Point 2: $(t_{\text{inf}},\ r_{\text{inf}})$ — end of the inflationary period, in Planck units.


**Deliberate simplification, flagged for later:** both examples above are 1D (a single radial coordinate), matching the 1D bitstring picture used throughout §1–4. Real space is not 1D. This mismatch is acknowledged and deferred — it is the same open problem as the spherical-topology extension, not a new one introduced here.



## 6$ — Spherical topology from finiteness + isotropy

**Observation:** the universe is homogeneous and isotropic — it looks the same everywhere and in every direction. (This rules out e.g. cube-like topologies, where a diagonal line of sight is geometrically distinguishable from a face-perpendicular one — but that's a special case of the more general requirement below, not the core argument.)

**Standard result (Robertson–Walker / cosmological principle):** any space that is homogeneous and isotropic everywhere — not just from one vantage point — must be a constant-curvature space. There are exactly three: positive curvature (sphere $S^n$), zero curvature (flat $\mathbb{R}^n$), negative curvature (hyperbolic $H^n$). Isotropy alone does not distinguish between these three — flat space is exactly as homogeneous and isotropic as a sphere.

**What breaks the tie:** finiteness, already established as a first-principles axiom (§1 — the universe is a finite bitstring). Of the three constant-curvature geometries, $\mathbb{R}^n$ and $H^n$ are infinite in volume as simply-connected spaces; forcing them finite requires imposing additional, arbitrary topological identifications (e.g. a flat torus), which is not minimal. The sphere is the unique one of the three that is finite without requiring any extra imposed structure.

**Conclusion:**
$$
\text{finite (axiom, §1)} + \text{homogeneous \& isotropic (observation)} \implies \text{constant curvature} \implies \text{sphere (uniquely, by finiteness)}
$$

This replaces any informal argument from asymmetric viewing directions (e.g. cube diagonals) with a derivation that reuses an axiom already committed to in §1, rather than introducing a new heuristic.

**Open, not yet resolved:** this fixes the *topology* (spherical) but not the *dimension* $n_{\text{dim}}$ of that sphere (is space $S^2$, $S^3$, ...?). A Solomonoff-induction / complexity-based argument for dimension count was proposed but is not yet settled — it requires first fixing *which* complexity is being measured (complexity of an arbitrary $n_{\text{dim}}$-dimensional geometry, which grows quickly and would suppress high dimensions strongly; vs. complexity of already-assumed-spherical $S^{n_{\text{dim}}}$, which reduces to specifying the integer $n_{\text{dim}}$ itself and is cheap for any $n_{\text{dim}}$). Since spherical symmetry is established first in this section, the correct object to measure is the latter, giving at most mild (polynomial, not exponential) suppression of higher dimensions — a substantially weaker claim than "exponentially suppressed" and still to be derived rigorously. Independent corroboration for $n_{\text{dim}}=3$ specifically exists via Ehrenfest's (1917) stability argument (stable bound orbits only exist in 3 spatial dimensions, via Bertrand's theorem), which is a separate, non-informational line of reasoning worth citing but not yet integrated into this derivation.

TODO