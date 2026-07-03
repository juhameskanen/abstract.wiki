# Deriving the Resolution of n-Bit Spacetime

## Assumptions

The universe is a single finite bitstring. It is static and timeless. There is no external agent, clock, or law that acts on it from outside. Time, wherever it appears below, is the internal traversal of an observer through the space of configurations — never an externally imposed parameter. Anything that requires an outside "bit-flipper" to make a choice is disallowed and must be replaced by a combinatorial or probabilistic argument that needs no such choice.



## 1$ — Definition of n

A bitstring of length $n$ is an ordered sequence of $n$ bits. $n$ is the **bit count** — the length of the string.

Examples:

- $n = 8$ for a byte.
- $n = 32$ for a 32-bit integer.

The $n$ bits can be arranged into $2^n$ distinct bitstrings (configurations).



## 2$ — From bitstrings to spacetime

**Question:** how can an $n$-bit string be interpreted as physical spacetime?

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

Conclusion under this reading: $n$ bits = one spatial slice (content); $2^n$ possible slices = space of instants; observer traversal across distinct slices (configurations) = time.

**Solution 2 — the hypercube-sphere.** Instead of treating the bitstring as a rope, the emergent observer sees it as a hypercube. Map each bitstring $x\in\{0,1\}^n$ to $\hat x = (2x_1-1,\dots,2x_n-1)\in\{-1,1\}^n$ (standard $\pm1$/Ising-spin encoding). Every vertex of the $n$-cube, under this map, lands *exactly* on the sphere $S^{n-1}$ of radius $\sqrt n$ in $\mathbb R^n$ — not approximately, exactly, since $\|\hat x\|^2 = n$ for every $x$. This isn't a large-$n$ asymptotic result; it's true already at $n=3$. The rope-and-knot picture, generalized to the hypercube, becomes a walk confined to the surface of a sphere from the very first step — the sphere doesn't emerge gradually, it's the exact ambient geometry the whole time.

**Open question raised by Solution 2, not yet resolved:** nothing internal to the bitstring dictates which topology (rope, hypercube, or otherwise) or which reading order it should be interpreted under — that choice is not handed to us by the bits themselves, the same way no external law hands us which bit flips in §3. The candidate resolution is anthropic/Solomonoff-style: the emergent observer interprets the bitstring under whichever topology maximizes her probability of existence. This is not yet formalized — it is flagged here as the mechanism that would make the topology choice non-arbitrary, to be developed on its own rather than assumed.

**Scope note for §3–§6 below:** the derivations that follow were built on **Solution 1 (the rope)** specifically — the Ehrenfest walk on Hamming weight $k$, the $n\times T_{\text{eq}}$ resolution formula, and the two-point calibration all treat $k(t)$ (linear bit count) directly as spatial resolution. Solution 2 does **not** obviously inherit this machinery unchanged: on the hypercube-sphere embedding, the natural spatial-distance quantity (arc length from the starting vertex) has different — and considerably worse-behaved — rate properties than raw $k(t)$ (its rate diverges at $t=0$ rather than being capped at 1). So §3–§6 should currently be read as *"derivation under Solution 1"*, not as *"the derivation"* — Solution 2 needs its own parallel treatment, or the anthropic selection idea above needs to settle which of the two is even the right one to develop further, before they can be merged into one account.



## 3$ — The minimal-change rule (why single bit-flips, and why they drive disorder up)

*[Developed under Solution 1 — see scope note above.]*

Observational fact: the observer's traversal is *ordered* in the sense of tending toward higher-disorder configurations.

Since there is no god dictating this, the only philosophically acceptable mechanism is a **purely random, probability-driven process**, built from nothing but counting:

1. **Minimal change:** the smallest possible change between two consecutive configurations is a single bit flip. Nothing smaller exists on a bitstring.
2. **No preferred bit:** with no external law to choose *which* bit flips, the choice is uniform over the $n$ positions.
3. **The flip rule needs no notion of entropy.** The process is mechanical: pick one of $n$ positions uniformly at random, toggle it. No entropy computation, no before/after comparison, no lookup table. An emergent internal observer does not need to know what entropy is to end up in the next configuration — the rule is blind.
4. Starting from the all-zero string and repeatedly applying the blind flip rule induces a random walk that is exactly the classical **Ehrenfest urn process**: from state $k$, flip to $k+1$ with probability $\frac{n-k}{n}$, flip to $k-1$ with probability $\frac{k}{n}$. Since $k=0$ has zero probability of decreasing and $n-k > k$ whenever $k < n/2$, the walk drifts toward $k = n/2$ in expectation.
5. **Measure-independence for large $n$.** Near $k = n/2$, the string is "typical" under essentially *any* reasonable disorder measure simultaneously (Hamming weight, sub-block Shannon entropy, algorithmic complexity, etc.), by concentration of measure on the hypercube $\{0,1\}^n$. This is why "entropy increases" survives regardless of which specific entropy definition one plugs in, for sufficiently large $n$ — it is a geometric fact about $\{0,1\}^n$, not a choice of measure.



## 4$ — Temporal resolution: relaxation time

*[Developed under Solution 1 — see scope note in §2.]*

The naive bound $n \times 2^n$ from §2 is not achieved. It's not meaningful to keep counting bit-flips past the point of statistical equilibrium: bits keep flipping after equilibrium is reached, but tracing further flips adds no further disorder — the system is already typical. ("Full equilibrium" here is a statistical, fuzzy threshold, not an exact one.)

The meaningful temporal length is therefore the answer to the question: what is the number of bit-flips that drive a bitstring of $n$ bits from zero entropy to full equilibrium.

**Temporal resolution is therefore:**
$$\text{Resolution} = n \times \langle T_{\text{eq}} \rangle$$
where $\langle T_{\text{eq}}\rangle$ is the expected number of single-bit-flip steps for the Ehrenfest walk (starting at the zero string) to reach statistical equilibrium ($k \approx n/2$).

**Therefore:**
$$\langle T_{\text{eq}} \rangle \sim \frac{n}{2} \qquad (\Theta(n))$$

**Note on the underlying curve:** the mean-field limit of this walk gives $k(t) = \frac{n}{2}\left(1-e^{-2t/n}\right)$ — a smooth exponential saturation. This is only *approximately* matched by a logarithmic remap of de Sitter expansion time, not exactly — the degree of match (and against which entropy definition: raw Hamming weight vs. Shannon per-symbol entropy) is still to be pinned down against the actual simulation code, not assumed.



## 5$ — Solving for n from two boundary points (the calibration method)

*[Developed under Solution 1 — see scope note in §2. Status: the black hole worked example below currently fails its own consistency check — see the open issue at the end of this section.]*

In physics, minimal spatial and temporal length is called the Planck length/time. In our model the minimal spatial length is one bit, and the minimal temporal length is one bit flip.

$$
\text{One bit-flip} = \text{one Planck time.} \qquad \text{One unit of spatial resolution} = \text{one Planck length.}
$$

**The curve.** The bit-flip model predicts a universal *shape* for spatial size as a function of bit-flip count, fixed by §3–4:

$$
k(t) = \frac{n}{2}\left(1 - e^{-2t/n}\right)
$$

Written in dimensionless form ($k/n$ vs. $t/n$) the shape is the same for every $n$ — $n$ only rescales both axes.

**The method.** Any physical system that (a) starts at zero spatial size, (b) evolves toward saturation along this curve, and (c) has **two independently known points** $(t=0, r=0)$ and $(t_1, r_1)$ — both expressed in Planck units via the postulate above — supplies exactly enough information to solve the one free parameter $n$ for that system: the value of $n$ that makes the model curve pass through $(t_1, r_1)$.

**Example A — black hole.**
- Point 1: $(t=0,\ r=0)$ — the singularity.
- Point 2: $(t_{\text{eh}},\ r_{\text{eh}})$ — the event horizon, where $r_{\text{eh}}$ is the horizon radius and $t_{\text{eh}}$ is the proper time for infall from horizon to singularity, both computed in Planck units from ordinary GR given only the black hole's mass.
- Time runs singularity → horizon, i.e. reversed relative to the model's "zero → equilibrium" direction; the curve is symmetric under this relabeling so the fit is unaffected.
- Equilibrium (entropy saturation) is assumed to sit at the event horizon.

**Example B — early universe (inflation).**
- Point 1: $(t=0,\ r=0)$ — the initial singularity.
- Point 2: $(t_{\text{inf}},\ r_{\text{inf}})$ — end of the inflationary period, in Planck units.

**Open issue — the model's own speed limit is currently violated.** The curve $k(t)$ has maximum slope exactly 1 (at $t=0$), so any two-point fit requires $r_1/t_1 < 1$. For a solar-mass black hole (radius and infall time computed from standard GR): $r_{\text{eh}}/t_{\text{eh}} \approx 1.5$ — already over the limit, with no valid $n$. Using Bekenstein–Hawking entropy (area-based) instead of radius as the spatial point makes this dramatically worse, not better ($S_{\text{eh}}/t_{\text{eh}}$ scales linearly with black hole mass, reaching $\sim10^{39}$ for a solar mass). This is unresolved. Candidates under investigation: the infall-time formula/equilibrium-point assumption may need revision, or the "1 bit-flip = 1 Planck time" postulate may need a rate constant (e.g. if the originating simulation flips more than one bit per discrete tick) rather than being taken literally 1:1. **Do not treat the calibration in this section as validated until this is resolved.**

**Deliberate simplification, flagged for later:** both worked examples above are 1D (a single radial coordinate), matching the 1D bitstring picture used throughout §1–4. Real space is not 1D — this is the same open problem as the spherical-topology extension in §6, not a new one.



## 6$ — Spherical topology from finiteness + isotropy

*[This section concerns Solution 1's spatial embedding specifically; note that Solution 2 already gives an exact spherical embedding by construction, via a different route — see §2. The two results are not yet reconciled.]*

**Observation:** the universe is homogeneous and isotropic — it looks the same everywhere and in every direction.

**Standard result (Robertson–Walker / cosmological principle):** any space that is homogeneous and isotropic everywhere — not just from one vantage point — must be a constant-curvature space. There are exactly three: positive curvature (sphere $S^n$), zero curvature (flat $\mathbb{R}^n$), negative curvature (hyperbolic $H^n$). Isotropy alone does not distinguish between these three — flat space is exactly as homogeneous and isotropic as a sphere.

**What breaks the tie:** finiteness, already established as a first-principles axiom (§1 — the universe is a finite bitstring). Of the three constant-curvature geometries, $\mathbb{R}^n$ and $H^n$ are infinite in volume as simply-connected spaces; forcing them finite requires imposing additional, arbitrary topological identifications (e.g. a flat torus), which is not minimal. The sphere is the unique one of the three that is finite without requiring any extra imposed structure.

**Conclusion:**
$$\text{finite (axiom, §1)} + \text{homogeneous \& isotropic (observation)} \implies \text{constant curvature} \implies \text{sphere (uniquely, by finiteness)}$$

**Open, not yet resolved:** this fixes the *topology* (spherical) but not the *dimension* $n_{\text{dim}}$ of that sphere (is space $S^2$, $S^3$, ...?). A Solomonoff-induction / complexity-based argument for dimension count was proposed but is not yet settled — it requires first fixing *which* complexity is being measured (complexity of an arbitrary $n_{\text{dim}}$-dimensional geometry, which grows quickly and would suppress high dimensions strongly; vs. complexity of already-assumed-spherical $S^{n_{\text{dim}}}$, which reduces to specifying the integer $n_{\text{dim}}$ itself and is cheap for any $n_{\text{dim}}$). Since spherical symmetry is established first in this section, the correct object to measure is the latter, giving at most mild (polynomial, not exponential) suppression of higher dimensions — a substantially weaker claim than "exponentially suppressed," and still to be derived rigorously. Independent corroboration for $n_{\text{dim}}=3$ specifically exists via Ehrenfest's (1917) stability argument (stable bound orbits only exist in 3 spatial dimensions, via Bertrand's theorem) — a separate, non-informational line of reasoning worth citing but not yet integrated here.



## Known open items (running list)

1. **§2:** Choice of topology/reading-order for the bitstring is unformalized. Candidate: anthropic/Solomonoff selection by the emergent observer. Not developed.
2. **§2/§6:** Solution 1 (rope) and Solution 2 (hypercube-sphere) are not reconciled. §3–§6 currently only develop Solution 1.
3. **§4:** The "approximately logarithmic" match between bit-flip entropy growth and de Sitter expansion needs to be checked against the actual simulation code (which entropy definition — Hamming weight or Shannon per-symbol — and what fit residual), not assumed.
4. **§5:** Black hole calibration currently violates the model's own speed limit under two different spatial-resolution identifications (radius, and area/entropy). Unresolved — likely candidates are the infall-time formula, the equilibrium-point assumption, or an unaccounted rate constant in the bit-flip-to-Planck-time postulate.
5. **§5/§6:** The 1D radial simplification used in the worked examples has not yet been redone against the spherical topology derived in §6.
6. **§6:** Dimension count ($n_{\text{dim}}=3$) is argued informally via complexity of specifying an integer, plus independent Ehrenfest-orbit-stability corroboration; not yet a rigorous derivation.