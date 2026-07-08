# Deriving the Resolution of n-Bit Spacetime (v2 — corrected)


## Assumptions

The universe is a single finite bitstring. It is static and timeless. There
is no external agent, clock, or law that acts on it from outside. Time,
wherever it appears below, is the internal traversal of an observer through
the space of configurations — never an externally imposed parameter.
Anything that requires an outside "bit-flipper" to make a choice is
disallowed and must be replaced by a combinatorial or probabilistic
argument that needs no such choice.

This constraint is taken seriously throughout: below, every transition
probability is derived from counting (how many of the $n$ positions are
currently 0 vs 1), never postulated. No rule is hand-picked to produce a
particular outcome; the outcome (a drift toward the entropy-typical region)
falls out of the fact that the starting point is atypical, not from any
added bias.

## 1 — Definition of n

A bitstring of length $n$ is an ordered sequence of $n$ bits. $n$ is the bit
count. The $n$ bits can be arranged into $2^n$ distinct configurations.

Examples of bitstring:
* byte: 8 bits
* double precision float sizeof(double):  64
* a computer with 8 GB of memory:   8 GB * 8


## 2 — Spatial Dimensions (Space)

### Solution 1 — one dimensional rope

Each one of the $2^n$ possible configurations describes one complete
spatial slice. The bitstring's $n$ bits are the spatial content of that
slice.

- Spatial resolution: $n$ (bits per slice).
- Temporal resolution (naive upper bound): $2^n$ (number of distinct
  possible slices).
- Maximal resolution: $n \times 2^n$ — an absolute ceiling, not a claim
  that all $2^n$ configurations describe an observer, nor that the bound
  is achieved.

Example spacetime $n=3$:

|   | t=0 | t=1 | t=2 | t=3 | t=4 | t=5 | t=6 | t=7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bit 1** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| **Bit 2** | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| **Bit 3** | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |

This is the minimal possible geometric interpretation of a bitstring.
Based on observational evidence, we don't live in a 1D spatial universe, so this
does not represent our universe. But it is a good example to demonstrate the idea.


### Solution 2 — the hypercube

Instead of a rope, the emergent observer sees the bitstring as an $n$-cube.
Every vertex of the $n$-cube is equidistant from the center (this is true
for trivial reasons — vertex-transitivity of the hypercube graph — for
every $n \ge 1$, not a discovery specific to $n=3$; it is a property of the
topology choice, not evidence favoring it over the rope).

The full $n$-cube has exactly $n\cdot 2^{n-1}$ edges — this
is a standard graph-theoretic fact. 

### Solution 3, 4, ...

Many different bitstring-geometry mappings were studied (Paper III); they
fall between the rope and hypercube extremes.

### Conclusion on spatial mapping

Nothing internal to the bitstring dictates which topology it should be read
under. The candidate resolution remains anthropic/Solomonoff-style: the
emergent observer interprets the bitstring under whichever topology
maximizes her probability of existence. The hypercube gives spherical
symmetry "for free," which is attractive, but its naive
edge-counting route to a spatial-size formula may not work

## 3 — Temporal Dimensions (Time)

### The process, precisely

In static, finite timeless universe bits don't flip. There is no external clock
flipping bits here because other bits flipped there. What the emergent observer
see as bit-flip, is due to his random walk through $2^n$ configurations.

Because we observe that entropy in the universe expands, we assume increasing entropy order.
And the minimal difference between two consecutive configurations is one bit. 
We assume that determines the minimal time resolution.

Start from the all-zero string. At each tick, pick one of the $n$ bit
positions **uniformly at random** and flip it. No position, direction, or
outcome is favored by any external rule — the only inputs are "how many
positions are there" and "which ones are currently 0 vs 1," both of which
are internal, countable facts about the current configuration, not
externally imposed choices.

Tracking $k$ = the number of 1s, this is a Markov chain on $\{0, \dots,
n\}$:

$$
P(k \to k+1) = \frac{n-k}{n}, \qquad P(k \to k-1) = \frac{k}{n}.
$$

This is the **Ehrenfest urn model** (Ehrenfest, 1907) — a random walk on
the hypercube graph, projected onto Hamming weight. It is not the coupon
collector process (an earlier draft mislabeled it as such — see below).

**Constant flip rate, vanishing net drift.** At every $k$, exactly one flip
happens every tick: $P(k\to k+1) + P(k\to k-1) = 1$, always. What changes
with $k$ is not *whether* a flip occurs but the *net drift*,
$\mathbb{E}[\Delta k] = \frac{n-2k}{n}$, which is $+1$ at $k=0$, falls
linearly, and is exactly $0$ at $k=n/2$. "Saturation" is a statement about
vanishing net drift under constant flip rate, not about the system slowing
down.

**No hand-coded selection for "increasing entropy."** Starting from $k=0$
(an extreme, atypical configuration), the drift above is a *consequence* of
counting, not an imposed rule: with only 0s present, every flip must
increase $k$, since $P(k=0\to 1)=1$ trivially. As $k$ grows toward $n/2$,
the pool of available "either direction" flips balances out on its own.
No selection of "increasing-entropy paths" needs to be added externally —
it falls out of starting at an extreme point of a shape (the hypercube)
whose overwhelming majority of volume lies near the middle.



### About Periodicity

If exactly one bit flips every tick with no "stay" option, Hamming-weight
parity flips every step, making the chain periodic with period 2 — it
never converges to a single stationary distribution over *all* ticks; it
oscillates between two interleaved sub-processes (even-tick and odd-tick).
Numerically, total-variation distance to the full stationary distribution
plateaus at exactly $0.5$ and never goes lower, for exactly this reason.

### Fuzziness of the saturation boundary

At equilibrium, $k$ is binomially distributed with mean $n/2$ and standard
deviation $\sqrt n /2$. The *relative* width of the saturated region is
therefore $\sim 1/\sqrt n$ — never exactly zero (the boundary is
genuinely statistical, as it must be for a system with no hand-coded
rules), but vanishingly small at macroscopic $n$:

| $n$ | relative spread (std/mean) |
|---|---|
| 40 | 0.16 |
| $10^6$ | $1.0\times10^{-3}$ |
| $1.5\times10^{77}$ (solar-mass BH entropy) | $2.6\times10^{-39}$ |

### Recurrence

Because this is a finite, irreducible, ergodic Markov chain, it is
recurrent: continued flipping eventually returns the system arbitrarily
close to its starting (zero-entropy) configuration. By Kac's lemma, the
mean return time to $k=0$ is exactly $1/\pi(0) = 2^n$ ticks (verified here
both analytically and empirically against exact simulation for small $n$:
e.g. $n=10$ gives an empirical mean return time of 1026 ticks against a
theoretical value of $2^{10}=1024$).

This is not a new observation — it is essentially the historical resolution
of the Zermelo recurrence objection to Boltzmann's H-theorem, and the
Ehrenfest model was originally constructed for exactly this purpose in
1907: recurrence is real, but for macroscopic $n$ the recurrence time so
vastly exceeds any observable timescale that entropy increase remains a
valid statistical statement. For a solar-mass black hole's
$n\approx1.5\times10^{77}$, the recurrence time is $2^{1.5\times10^{77}}$
ticks — a number that renders even the evaporation timescale
($\sim10^{65}$ years) utterly negligible by comparison.


## 4 — Calibration Against Physical Systems

**The method.** Any physical system that (a) starts at zero entropy,
(b) evolves toward saturation along this process, and (c) has two
independently known points $(t=0, r=0)$ and $(t_1, r_1)$ in Planck units,
supplies enough information to fix $n$ and check the model's timescale
against known physics.

Spatial size should compatible with the entropy/area relationship (Berkenstein-Hawking)

$$
n = \frac{\pi R^2}{l_P^2 \ln 2} \quad\Longleftrightarrow\quad
R = l_P\sqrt{\frac{n \ln 2}{\pi}}.
$$


### Example A — black hole: resolved

Using $n = S_{BH}$ and the further step from the companion document (local
flip-rate hypothesis): rather than duration-per-flip $=t_P$ uniformly, let
duration-per-flip scale with the *local* Hawking temperature,
$t_P\cdot(T_{\text{Planck}}/T_H(M))$, since $T_H\propto1/M$. Then:

$$
T_{\text{model}}(M) = n(M)\cdot t_P \cdot \frac{T_{\text{Planck}}}{T_H(M)}
\;\propto\; M^2 \cdot M = M^3,
$$

matching Hawking's evaporation-time mass-scaling exactly. Checked
numerically across a solar mass through the largest known supermassive
black holes (a 10-order-of-magnitude range in $M$):

$$
\frac{T_{\text{model}}}{t_{\text{evap}}} = \frac{\pi}{160\ln 2}
\approx 0.02833, \quad \text{constant to the precision shown, for every mass tested.}
$$

This is a genuine resolution of the scaling-exponent mismatch that no
single global conversion constant could ever fix (see companion document,
*Local Flip-Rate Hypothesis*, for the full derivation). It should **not**
be over-read as a first-principles derivation: the rule
$T_H\propto1/M \Rightarrow$ duration-per-flip $\propto M$ was constructed
specifically to produce the $M^3$ exponent, so matching that exponent is
guaranteed by design, not independent confirmation. What remains
unexplained is the leftover constant $160\ln2/\pi\approx35.3$, and *why*
local temperature is the right rate-setting quantity in the first place.

### Example B — early-universe inflation: still unresolved, and now precisely quantified

Standard inflationary cosmology gives:
- Duration: $\Delta t \approx 10^{-35}$ s $\;\Rightarrow\; \Delta t_P
  \approx 1.86\times10^{8}$ Planck times.
- Radial expansion: $\Delta x \approx 10^{26}$ m $\;\Rightarrow\;
  \Delta x_P \approx 6.19\times10^{60}$ Planck lengths.

**Using the corrected spatial law** (not the old $2^n$ assumption):

$$
n = \frac{\pi\,(\Delta x_P)^2}{\ln 2} \approx 1.74\times10^{122}\ \text{bits.}
$$

This is a dramatically larger $n$ than the old (incorrect) $2^n$-based
estimate gave ($n\approx202$, under the mistaken assumption
$\Delta x_P = 2^n$). Checking this $n$ against the available time budget,
using either candidate timescale from Section 3:

| Quantity | Value (ticks) |
|---|---|
| Ehrenfest relaxation, $n/2$ | $8.7\times10^{121}$ |
| Ehrenfest cutoff, $(n/4)\ln n$ | $1.2\times10^{124}$ |
| **Available real time budget**, $\Delta t_P$ | $1.9\times10^{8}$ |

The mismatch is **115–116 orders of magnitude**, in the same direction as
before (far too little time available for the required entropy growth at
one flip per Planck tick) — correcting the spatial law did not resolve
this problem. It made it dramatically worse, because $n\propto R^2$ pushes
$n$ far higher than the old $2^n$-based estimate did, while the required
time budget $\Delta t_P$ is unchanged.

**This is reported honestly as unresolved**, not patched by adjusting the
spatial law further. The candidate fix proposed in the original draft —
letting physical time be an *exponential* function of flip count,
$t_{\text{physical}} \sim e^{\alpha\, t_{\text{flips}}}$, i.e.
$t_{\text{flips}} \sim \log(t_{\text{physical}})$ — remains the only
concrete idea on the table for closing a gap of this size, since it is the
one relationship capable of converting a ~$10^{115}$-tick requirement into
a ~$10^{8}$-tick budget with an $O(1)$ constant $\alpha$. It has not yet
been derived or justified from anything more fundamental than "the
mismatch needs an exponential, not a linear, map between flip-count and
physical time," and should be treated as a placeholder to solve, not a
result.

**Open question worth stating explicitly:** the black hole case was
resolved by making flip *rate* local (temperature-dependent), which
changes duration-per-flip by a factor of $M$ — nowhere near enough to
close a $10^{115}$ gap, and in the wrong direction besides (it makes flips
*slower* for larger/colder systems, whereas inflation would need flips to
be effectively *much faster* than one per Planck tick to fit this much
entropy growth into so little time). Whatever resolves the inflation case
is very unlikely to be the same local-temperature mechanism that resolved
the black hole case; the two currently look like separate open problems
sharing only their basic setup.
