# Properties of Bitstrings

## 1. Setup

Consider a bitstring of $n$ bits. It is all there is: there is no external reader, interpreter, or reference machine. There are

$$
2^n
$$

distinct strings. The string is static and timeless. A bitstring carries no meaning of its own. Meaning enters only through an interpretation, and because nothing outside the string can supply one, any interpretation must be a relation between substructures of the same string. Weights, decoders and the "screen" on which images appear are therefore also patterns inside the string, not inputs.

Motivation. Take a simulation of a human (Alice) running on a computer, and optimise it until the last bit of code is gone, leaving pure data: the execution trace. If consciousness vanished at some code/data ratio, that ratio would have to be defined, and nothing in the computation depends on it. So the trace itself is Alice. The only "machine" is the reader that emerges inside the string, Alice herself, who experiences the trace as a walk through configurations, that is, as time and space.

## 2. Unobservable relabellings

### 2.1 Complement

Without an external reader, the symbols $0$ and $1$ are distinguishable only relative to each other. Flipping every bit therefore changes nothing intrinsic:

$$
s \sim \bar{s}.
$$

This is a global $\mathbb{Z}_2$ redundancy of the description. Consequences:

- For $n \ge 1$ a string is never equal to its own complement, so descriptions come in pairs and there are $2^{n-1}$ complement classes.
- An observer definition must be complement-closed (or be applied to the class $\{s, \bar{s}\}$). A fixed pattern such as 0110 is not itself complement-invariant, since its complement 1001 is a different pattern.

### 2.2 The interface image (additional assumption)

Let the string be read as a reader $R$ and a read $U$. What the observer has access to is the pattern of where they agree and where they differ:

$$
d = R \oplus U \qquad (d_i = 1:\ \text{different},\ d_i = 0:\ \text{same}).
$$

Exact consequences, given the XOR comparison:

- If $R = U$ then $d = 0\ldots0$: nothing is observed. Only difference is observable.
- For a fixed $d$, every $R$ determines $U = R \oplus d$, so $2^{|R|}$ pairs give the same image.
- XOR-ing any mask $m$ into both parts leaves $d$ unchanged: $(R \oplus m) \oplus (U \oplus m) = R \oplus U$. Complement is the special case $m = 1\ldots1$. The absolute content of each side is gauge, and only the relation is physical.

Movie analogy: a camera that can only record "this pixel differs from my own sensor state" reports contrast, not its own state or the world's.

Status: the mask symmetry is a larger symmetry than section 2.1 and is an extra assumption, namely that the observer reads by comparison (XOR). A different comparison rule changes the counts. If an observer predicate $O$ depends only on $d$, it is automatically complement-invariant, which resolves the closure requirement of section 2.1 for such predicates.

Unary and binary. The underlying objects can be featureless. Binary appears at the interface, because one act of comparison yields one same/different mark. The observer/observed cut is itself the binary distinction.

## 3. Splitting a bitstring

A split partitions the bit positions into two parts. A subset of positions (a mask) gives $2^n$ labelled splits of a given string, including the degenerate empty and full ones, and many more once the reading of each part is also specified. The same machinery covers two cases.

### 3.1 Code and data

One part is read as code and the other as data. The code acts on the data, producing a walk through state space. Nothing in the raw string privileges the split used by a given machine. The same bits admit many other code/data splits, each equally intrinsic. The "executable program" is only one reading among many.

### 3.2 Observer and observable

One part is the observer and the other the observable. What makes a part an observer is given by a definition (section 4), not by anything external to the string.

## 4. Observer as a definition

An observer is defined by a predicate $O$ on the string, for example:

- a bitmask, a fixed pattern of bits that must be present;
- a geometric shape in a space defined by some bitstring-to-geometry mapping;
- a DNA-like structure, a self-replicating pattern;
- the entire structure of a system together with its history, such as the full execution trace of a simulated human;
- any other predicate on the string, including a predicate on the interface image $d$ of section 2.2.

Observer-ness belongs to the definition, and the rest follows once the definition is given. An observer is not required to be conscious. All statements about observers are conditional on $O$. The observer can be anything from a toy image to a human or an AI.

## 5. Observers and programs are equivalence classes

A single observer or program is not a single bit pattern. Two separate sources of multiplicity make it a class:

1. Redundancy of the description. The global complement of section 2.1 (and, if assumed, the mask gauge of section 2.2), and the many strings that realise the same walk with different padding, dead code, encoding, or split point.
2. Coarse-graining. All strings that agree on the observer's defining bits are indistinguishable from the inside.

Any weighting over strings must sum over the whole class.

## 6. Mathematics as a subset of the readings

A Turing machine implements an axiomatic system, and every Turing machine can be described by a bitstring. Mathematics therefore corresponds to a subset of the possible readings of a bitstring: those that implement a formal system (axioms, inference rules, a proof checker).

- Counting. The number $2^n$ counts strings. The number of readings is larger, since it also counts the ways of specifying the reader (split points, machine models, encodings). "Mathematics is a small subset" is a claim about readings, not about strings.
- The criterion matters. Under a very broad definition almost every program enumerates some set of strings and so defines a trivial formal system. Under a narrow one (consistent, non-trivial, expressive enough for arithmetic), the fraction is expected to be small. This is an expectation, not a result.
- Halting is not the criterion. A theorem-enumerating machine typically never halts.
- Finite $n$. For a fixed finite $n$ every such question is decidable in principle, by exhaustion, and intractable in practice. Chaitin-type statements ($\Omega$, "a system of complexity $k$ determines about $k$ bits") concern unbounded program length and are not used here.

## 7. The probability of existence

Given an observer definition $O$, let $N(O)$ be the number of strings that realise $O$, that is, the size of its equivalence class. The probability of existence of $O$ is

$$
P(O) = \frac{N(O)}{2^n}.
$$

Compression. Suppose a realisation of $O$ fixes $k$ bits. These can be the whole of $O$ as raw data, or a decoder plus compressed data (like raw raster versus MPEG). The remaining $n-k$ bits are free, so that realisation contributes

$$
2^{n-k} \times (\text{number of admissible placements})
$$

strings. A shorter fixed part gives a larger class, so compressed realisations dominate by counting alone. The decoder lives inside the string, so its cost is part of $k$ and no reference machine enters.

Overlaps. Different realisations and placements of the same $O$ overlap as sets of strings. $N(O)$ is the size of their union, which lies between the largest single term and the sum of all terms. Using the dominant term is an approximation, and the sum is an upper bound. Complement-closure can add up to a factor of 2.

Size dependence. For a fixed pattern of $m$ bits with $N_{pos}$ placements,

$$
P(O) \lesssim N_{pos}\, 2^{-m}.
$$

Small observers are exponentially more probable than large ones, and no weights are assigned by hand. For a disk of radius $r$ occupying $m \approx \pi r^2$ bits, $P \propto 2^{-\pi r^2}$. The factor does not depend on the shape, only on its bit cost and number of placements. As $m \to n$ the free-bit factor $2^{n-m} \to 1$, so the largest observers have the least weight, and a single configuration out of $2^n$ is still enough for the observer to exist.

The bits outside the observer are not "don't care" bits to be discarded. They are the observed, and each arrangement is a different universe in which the observer could find herself.

All observers. Every predicate $O$ has a $P(O)$, and none is privileged. Which observers are conscious and intelligent, and whether a human-like observer is the most probable among them, is not established here.


### 7.1 Counting without double-counting

**Realizations.** A realization $r = (p, v)$ is a placement $p$ (a set of $m$ positions) together with fixed values $v$ on those positions. Its string set is

$$
S(r) = \{ s : s|_p = v \}, \qquad |S(r)| = 2^{n-m}.
$$

An observer-moment $f$ is a set $R(f)$ of realizations: all admissible patterns at all admissible placements, including any equivalences in force (complement, tolerance of the shape, padding, encodings). Its class size counts each string once:

$$
N(f) = \Big|\bigcup_{r \in R(f)} S(r)\Big|, \qquad w(f) = N(f)/2^n.
$$

**Bounds.** $\max_r |S(r)| \le N(f) \le |R(f)|\, 2^{n-m}$. Two compatible realizations overlap in $2^{n-|p \cup p'|}$ strings, and incompatible ones do not overlap. Complement at the same placement is exactly disjoint, so complement-closure contributes exactly a factor 2 there and nothing more.

**Saturation.** Let $\lambda(f) = |R(f)|\, 2^{-m}$, the expected number of realizations of $f$ present in a uniformly random string. Then $w(f) \le \min(1, \lambda)$. For $\lambda \ll 1$ the overlaps are negligible and $w(f) \approx \lambda$. For $\lambda \gtrsim 1$ the weight saturates (heuristically $w \approx 1 - e^{-\lambda}$ if occurrences are roughly independent; this is an approximation and fails for self-overlapping patterns).

Consequence: the preference for small observers holds only where $\lambda < 1$. Observers cheaper than about $\log_2 |R(f)|$ bits appear in almost every string and are not distinguished from each other by weight.

**Multiplicity of patterns.** $|R(f)| = c(m)\, N_{pos}$, where $c(m)$ is the number of admissible patterns of size $m$ (for a disk, all pixel variants within the shape tolerance). The size preference requires $c(m)\, N_{pos}\, 2^{-m}$ to fall with $m$, that is, $c(m)$ must grow more slowly than $2^m$. The tolerance defining the shape is therefore a free parameter of the theory, not a detail.

**Movies.** If a frame counts as an observer-moment only when it belongs to a complete history $M$, then

$$
N(f) = \Big|\bigcup_{M \ni f} S(M)\Big|.
$$

Early small frames carry more weight because more distinct histories pass through them, not because a history weights them more. All frames of a single history share the same $S(M)$, so a measure over (frame, movie) pairs that counts the movie weight once per frame would give no size preference. The measure must be taken over strings, with unions, never summed over overlapping movies.

**From weights to probabilities (a choice).**

- (A) Frame-level: $\Pr(f) = N(f)/\sum_g N(g)$. The sample space is pairs $(s, f)$ with $f$ present in $s$, so a string containing several observer-moments is counted once per moment.
- (B) String-first: pick $s$ uniformly among strings containing an observer, then a moment uniformly within it, so $\Pr(f) \propto \sum_{s \in S(f)} 1/\nu(s)$ with $\nu(s)$ the number of observer-moments in $s$.

These agree only if $\nu(s)$ is roughly constant. The page uses (A) (an assumption, not a derived result).

## 8. Internal and external views

- External view (a bookkeeping device). The set of all histories is symmetric under time reversal, so no arrow of time exists in it. There is no outside, and there is no picker that selects one history.
- Internal view. The question is conditional: given that I exist as this observer, which configuration am I most likely in? The weights of section 7 answer it, and they are not symmetric across sizes, so the most probable configuration is the small one.

The arrow of time is a label for the direction in which the weight falls, from the observer's own perspective. The asymmetry lives in the weights of configurations across the ensemble of strings, not inside any one history.

Assumption: "which frame am I in" counts each observer-moment as one sample, weighted by its class size. Weighting whole histories and then choosing a moment within each could give a different answer.

## 9. The walk as a movie

The history $O$ experiences is part of its structure, and the most probable walk is its dominant realisation, the one with the smallest $k$. The ordering of configurations is part of that realisation, so no separate ordering input is needed. Single-bit-flip (Ehrenfest) steps are one possible ordering, and this page does not assume they are exhaustive.

- Memory. For the frames to be one observer's history, later frames must contain the observation record of earlier ones. The observer's size grows with her record.
- Smoothness. Weigh a whole movie of $T$ frames by $2^{-k}$, where $k$ is the number of fixed bits. A jumpy movie needs fresh parameters every frame, so $k$ grows roughly linearly in $T$. A smoothly moving and growing disk needs a start, a rate and a continuity rule, so $k$ is roughly independent of $T$. Smooth movies therefore dominate. This is schematic, and it requires that a short continuity-exploiting decoder exists inside the string.
- Compression gives no arrow. A shrinking disk compresses as well as a growing one. The arrow comes only from section 8.

Movie analogy: a video of a ball flying across the screen compresses to a few numbers plus "keep going", while a ball teleporting randomly costs as much as raw footage.

## 10. The screen

A bitstring has no geometry of its own. A screen is a set of adjacency relations saying which positions are neighbours, and under section 1 it cannot be given. The same bits can look like noise under one adjacency and like a smooth disk under another. The description is the pixel content plus the adjacency, weighted by $2^{-k}$ in total. Dimension and topology are then whichever adjacency makes the observer's movie cheapest to describe.

The geometric filter (the observer as a shape) is the GR side, and the compression codec is the QM side. Both are features of one description, and the selected pairing is the jointly shortest one.

## 11. Reported result: inertia and attraction

On a fixed flat rectangular 2D screen, with no hand-coded law of motion, the author's implementation gives:

- Inertia. A sharp turn needs many high-frequency modes to represent, which raises the description length and suppresses the measure exponentially. Straight, steady motion is cheapest.
- Attraction. Two bodies close together share more information, so their joint description is shorter than the separate ones, and closer configurations carry more weight.

These are reported implementation results with the mechanisms sketched only. No force law, signature, or field equation is derived on this page.

## Summary

| Property | Statement |
| :--- | :--- |
| Length | $n$ bits |
| Configurations | $2^n$ strings, no external reader |
| Position permutations | $n!$ reorderings of bit positions (reading-order convention) |
| Configuration permutations | $(2^n)!$ reorderings of the set of configurations (reversible transition rules) |
| Transition functions | $(2^n)^{2^n}$ maps on configuration space, including irreversible ones |
| Symmetry | Global complement, so descriptions come in pairs ($2^{n-1}$ classes). Mask gauge $R\oplus m,\ U\oplus m$ as an additional assumption |
| Position order | Retained as information, not quotiented out |
| Interface | Only the difference $d = R \oplus U$ is observable |
| Splits | Choice of mask; code/data and observer/observable use the same machinery |
| Observer | Any predicate on the string (complement-closed); not required to be conscious |
| Programs and observers | Equivalence classes (redundancy of description plus coarse-graining) |
| Mathematics | The subset of readings implementing formal systems |
| Output | $P(O) = N(O)/2^n$; compressed realisations dominate by counting; $P \lesssim N_{pos}2^{-m}$ |
| Arrow of time | Internal: weight gradient across configurations |
| Smoothness | Smooth movies dominate by total fixed bits (schematic) |
| Screen | Adjacency is part of the description; chosen by minimal description |
| Inertia, attraction | Reported implementation result on a fixed 2D screen |

## Assumptions and open items

Assumptions:

1. Uniform counting over the $2^n$ strings (the zero-information case).
2. $O$ is an input: it is the only choice the construction takes.
3. Realisations are compared through their fixed bits $k$, with overlaps handled as in section 7.
4. The XOR comparison and mask gauge of section 2.2.
5. Each observer-moment is one sample (section 8).
6. The codec is taken as given by the framework's axioms and not derived on this page.

Open:

- What the reader is compared against when the observer is inside the string (a separate part, the rest, or the whole string including itself), and so how long $d$ is. This is not settled.
- The two countings are not yet unified. With $|R| = |U| = n/2$, each image $d$ has exactly $2^{n/2}$ realisations, so equal weight and no size preference. The small-observer preference comes from section 7, where the observer's $m$ bits sit in a larger string with free bits.
- That memory forms a nested chain of observers (section 9) is stated as a mechanism and is not derived.
- Dimension and topology from minimal description (section 10) are proposed, not derived.
- The functional form of attraction, the GR field equations, Lorentzian signature and the Born rule are not established here.

---

[&uarr; Up](Home) | [&larr; Previous](Substrate-Independence) | [Next &rarr;](Self-Interpretive-Information-Principle)

*© 2024 The Abstract Universe Project. All rights reserved.*