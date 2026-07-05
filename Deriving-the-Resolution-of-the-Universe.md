# Deriving the Resolution of n-Bit Spacetime (v2 — corrected)

*Revision note: this supersedes the original version. Corrections made:
(1) spatial resolution is now derived from the entropy/area law rather than
assumed to be $2^n$ or $n$; (2) the temporal process is identified precisely
as the Ehrenfest chain, with the correct mixing-time result substituted for
an earlier miscited "coupon collector" formula, and a periodicity issue in
the strict every-tick-flips version is flagged and fixed; (3) the
inflationary calibration in Section 4 is redone against the corrected
spatial law — the mismatch does not disappear, it gets substantially
worse, (4) the
Solution 2 hypercube edge-count claim, which was internally inconsistent
($n\cdot2^{n-1}$ asserted to scale like $n^2$), is corrected.*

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

**Important terminological fix from v1:** in this document, $n$ always means
the *entropy of the system in bits* — e.g. for a black hole,
$n = S_{BH} = \dfrac{\pi R^2}{l_P^2 \ln 2}$ (Bekenstein-Hawking entropy,
converted from nats to bits). It does **not** mean $\log_2$ of some length
scale. These two quantities differ by dozens of orders of magnitude for
astrophysical objects and were conflated in an earlier draft of this
document and its accompanying code; every equation below uses the entropy
convention consistently.

## 2 — Spatial Dimensions (Space)

### Solution 1 — the rope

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
Based on observational evidence, we don't live in a 1D spatial universe.

### Solution 2 — the hypercube (corrected)

Instead of a rope, the emergent observer sees the bitstring as an $n$-cube.
Every vertex of the $n$-cube is equidistant from the center (this is true
for trivial reasons — vertex-transitivity of the hypercube graph — for
every $n \ge 1$, not a discovery specific to $n=3$; it is a property of the
topology choice, not evidence favoring it over the rope).

**Correction:** the full $n$-cube has exactly $n\cdot 2^{n-1}$ edges — this
is a standard graph-theoretic fact and is correct as stated. What was
*not* correct in the earlier draft was the further claim that this
quantity "scales like $n^2$" or that it gives "entropy squared" behavior.
$n\cdot2^{n-1}$ is exponential in $n$; it cannot be equated with, or
approximated by, any polynomial in $n$ for the regime of interest here (at
$n=100$ the two already differ by roughly 28 orders of magnitude). If
"active edges" is meant to track only a $k$-dimensional sub-cube spanned by
bits currently in some state (e.g. currently 1), its edge count is
$k\cdot2^{k-1}$, which still grows exponentially in $k$ — polynomial
($k^2$ or similar) scaling does **not** emerge from this construction
without some further, currently unspecified rule for how $k$ relates to
$n$. This is left as an open problem rather than asserted; see the entropy
law actually used for calibration in Section 4, which instead derives
spatial size directly from the Bekenstein-Hawking area law, sidestepping
the hypercube edge-count route entirely.

### Solution 3

Many different bitstring-geometry mappings were studied (Paper III); they
fall between the rope and hypercube extremes above.

### Conclusion on spatial mapping

Nothing internal to the bitstring dictates which topology it should be read
under. The candidate resolution remains anthropic/Solomonoff-style: the
emergent observer interprets the bitstring under whichever topology
maximizes her probability of existence. The hypercube gives spherical
symmetry "for free," which is attractive, but as shown above its naive
edge-counting route to a spatial-size formula does not currently work; the
spatial-size formula that *does* work (Section 4) is derived independently,
from the entropy/area relationship, not from counting hypercube edges.

## 3 — Temporal Dimensions (Time)

### The process, precisely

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

### Two timescales, and why "coupon collector" was the wrong one

An earlier draft used a coupon-collector formula ($n(\ln n + \gamma)$,
the expected time to have touched every position at least once) as a
proxy for saturation time. This is a **category error**: coupon collector
answers a *coverage* question (has every coordinate been touched?), not
an *equilibration* question (has the Hamming-weight distribution reached
its typical shape?). These need not — and in this system do not — occur
on the same timescale.

The correct quantity for equilibration is the chain's **mixing time**.
Two distinct numbers are worth keeping separate:

- **Relaxation time** $n/2$: the exponential time-constant governing how
  fast the *mean* of $k$ approaches $n/2$. This is a soft, "roughly how
  fast" number.
- **Mixing (cutoff) time** $\dfrac{n}{4}\ln n$ (Diaconis–Shreve): the sharp
  threshold at which the *distribution* of $k$ transitions from "still far
  from equilibrium" to "statistically indistinguishable from equilibrium."
  The Ehrenfest chain exhibits a genuine cutoff phenomenon — before this
  time the chain is essentially still at its starting point; shortly after,
  it is at equilibrium. This is the number that should be used to answer
  "when has the system saturated," not $n/2$ and not the coupon-collector
  time (numerically verified against the exact 41-state chain for $n=40$:
  at $t=n/2=20$, total-variation distance to equilibrium is still 0.88;
  by $t=(n/4)\ln n \approx 37$, cutoff is underway; the coupon-collector
  time, $t\approx171$, is far past equilibration and answers a different
  question entirely).

### A technical fix: periodicity

If exactly one bit flips every tick with no "stay" option, Hamming-weight
parity flips every step, making the chain periodic with period 2 — it
never converges to a single stationary distribution over *all* ticks; it
oscillates between two interleaved sub-processes (even-tick and odd-tick).
Numerically, total-variation distance to the full stationary distribution
plateaus at exactly $0.5$ and never goes lower, for exactly this reason.
Two standard fixes, either compatible with "no external law":

- Describe the state only at even (or only odd) ticks — recovers a
  well-defined single equilibrium.
- Use a **lazy** version: at each tick, do nothing with probability $1/2$,
  flip a uniformly random bit otherwise. This is still "no externally
  chosen direction," just an explicit acknowledgment that "stay" and
  "flip" are both minimal possible outcomes. It rescales time by a factor
  of 2 and removes the periodicity outright.

This document adopts the even/odd-tick convention going forward, to
preserve the "a flip happens every tick, no exceptions" requirement stated
in Section 3.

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

*Caveat worth flagging explicitly:* if this framework is later used to
explain **why** a system is observed starting in a low-entropy corner
(rather than simply modeling what happens once it does), it will run into
the same difficulty Boltzmann himself encountered — a random fluctuation
to low entropy is exponentially more likely to be small and localized than
to produce an entire structured low-entropy universe (the "Boltzmann
brain" problem). This does not affect anything derived above, which only
assumes a given low-entropy starting point, not an explanation of it.

## 4 — Calibration Against Physical Systems

**The method.** Any physical system that (a) starts at zero entropy,
(b) evolves toward saturation along this process, and (c) has two
independently known points $(t=0, r=0)$ and $(t_1, r_1)$ in Planck units,
supplies enough information to fix $n$ and check the model's timescale
against known physics.

**Corrected spatial law.** Rather than the earlier (incorrect) $2^n$ or
$n$ assumptions, spatial size is now derived from the entropy/area
relationship directly:

$$
n = \frac{\pi R^2}{l_P^2 \ln 2} \quad\Longleftrightarrow\quad
R = l_P\sqrt{\frac{n \ln 2}{\pi}}.
$$

**Note on circularity:** for the black hole case, this relation is by
construction — $n$ is *defined* as the Bekenstein-Hawking entropy, which
is itself defined via the horizon area, so recovering $R$ from $n$ is a
tautological round-trip, not an independent check. Its value here is
different: it fixes, unambiguously, what "spatial resolution" must mean
for this model to be consistent with General Relativity's own entropy-area
law, replacing the earlier ad hoc guesses (rope: $n$; hypercube: $2^n$)
that were not tied to any independent physical relation.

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

## Verification

Numerical checks reproduced in `blackhole_info_v2.py`, `ehrenfest_check.py`,
`recurrence_check.py`, and `inflation_check.py` (see conversation history /
repository) — exact 41-state Markov chain computation for the Ehrenfest
mixing-time and periodicity claims, Monte Carlo confirmation of Kac's
recurrence formula, and direct recomputation of the inflation calibration
under the corrected spatial law.

## Open items (updated)

- Derive, rather than fit, the leftover black-hole normalization constant
  $\pi/(160\ln2)$.
- Resolve the inflation-calibration gap (currently $\sim10^{115}$–$10^{116}$
  orders of magnitude) — the exponential-time ansatz is the only candidate
  currently on the table and is underived.
- Find a principled rule for what "active dimensions/edges" means in the
  hypercube picture (Solution 2), since naive edge-counting does not
  reproduce polynomial entropy scaling.
- Reconcile the two distinct "temperature" quantities in play across this
  and the companion document: the real Hawking temperature $T_H$ (used to
  fix the black hole's flip rate) and the model's own internal
  $1/(dS/dm)$-type temperature from the entropy-derivative — these have
  not yet been shown to agree or to be related.
- Test the local-flip-rate hypothesis, or whatever eventually replaces it
  for inflation, against a third independent physical process (e.g.
  gravitational collapse/formation timescales) to guard against overfitting
  to the two data points used so far.