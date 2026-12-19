# Total Emergence and Irreducible Randomness

## 1. Foundational Axioms

- **A1 (Observer):** An observer capable of observing and reasoning exists.
- **A2 (Complete ToE):** A complete Theory of Everything exists. "Complete" is taken strictly: it accounts for all observations of the observer and descends to a foundation where nothing remains unexplained. Under A2, there is nothing "outside" this theory.
- **P1 (Principle of Sufficient Reason / No Unexplained Foundation):** Any predefined structure (laws, constants, symmetries, state spaces, or intrinsic properties) at the base leaves an unexplained "why this rather than that?" and is not allowed.
- **P2 (No Arbitrary Cutoff):** The same principle forbids imposing a stopping point on an allowed construction ($n$ vs. $n+1$), since an arbitrary cap would itself be predefined structure.

## 2. Core Framing: Observer-Side Language vs. The Base

- **Zero predefined structure at the base:** Follows from A2 and P1.
- **No ontology:** Under complete emergence, there is no notion of fundamental substance or intrinsic properties belonging to the base.
- **Ownership of all formalisms:** Every symbol, split, mathematical expression, and information-theoretic measure (such as entropy) belongs strictly to the **observer's descriptive language**—not to the base itself.
- **Analogy (Two's Complement):** Raw bits carry no intrinsic meaning. The string `11` can be read as unsigned `3` or signed `-1`; the interpretation belongs entirely to the reader/observer. Likewise, arguing that the base is structureless is itself a high-level structure owned by the observer, not a property attributed to the base.

## 3. Emergence of Unary

One minimal construction available in the observer's descriptive language is a **split**:

$$
U \longrightarrow (A, B)
$$

- Here, $U, A, B$ are symbols in the observer's language, not intrinsic objects in the base.
- The observer can describe the resulting parts in the exact same way as the whole. In the observer's own mathematics, this self-similarity can be illustrated by:

$$
0 = 0 + 0 \qquad \text{or} \qquad \kappa = \kappa + \kappa \quad (\text{for infinite cardinals } \kappa \text{ in ZFC, under Choice}).
$$

- **Cardinal arithmetic note:** For any infinite cardinal $\kappa$ in ZFC, $2\kappa = \kappa$ holds universally (and solving $2\lambda = \kappa$ uniquely yields $\lambda = \kappa$). Because cardinality is blind to order and internal structure, it collapses the whole and its parts into indistinguishable copies.
- **Symmetry at Step 3:** Although $A$ and $B$ are written as distinct symbols, swapping $A \leftrightarrow B$ is an automorphism of this split structure, so the labels carry no relational difference.
- **Unary objects, two-ness, and zero entropy:** "Two-ness" here is the observer's count, not a property of the base, and it is not yet a binary bit (which requires distinguishable states or roles). A collection of indistinguishable unary objects has only one possible state under this reading, so from the observer's standpoint its entropy is zero—no information exists at this level.

## 4. Emergence of Binary (Relational Distinction & Symmetry Reduction)

By P2 (no arbitrary cutoff), the split can be iterated:

$$
\begin{aligned}
U &\longrightarrow (A, B), \\
A &\longrightarrow (A_1, A_2).
\end{aligned}
$$

- **First real distinction via symmetry reduction:** Adding the nested split reduces the automorphism group of the construction. Swapping $A \leftrightarrow B$ is no longer an automorphism because $A$ has sub-parts while $B$ does not. Parts are individuated purely by their relational position in the nesting:

$$
A_1 \subset A, \qquad B \not\subset A.
$$

- **Balanced-split caveat:** On a symmetric/balanced refinement—such as $A \to (A_1, A_2)$ and $B \to (B_1, B_2)$—the swap $A \leftrightarrow B$ returns as an automorphism unless an extra relation is introduced.
- **Reading-induced ordering:** Splits alone yield unordered distinctions (asymmetry only). When the observer reads the tree sequentially—which aligns with the ordinal parallel ($\omega + \omega \neq \omega$) and, in the broader project, with how ordering of arrangements functions as time—order enters as a consequence of that reading. Order is a feature of the observer's reading convention, like the labels `0`/`1`, not a property of the base. Under that reading convention, branch labels correspond to fixed positional roles at each node, so swapping them is no longer an automorphism.
- **Binary trees and strings:** Iterating the nested split yields a binary tree whose paths can be encoded as finite binary strings:

$$
s \in \{0, 1\}^{*}.
$$

## 5. Path to Mathematics and Computation

Once ordered binary representations and their observer-side interpretation are available, standard constructions carry the chain forward:

$$
\text{Binary strings} \longrightarrow \text{Numbers} \longrightarrow \text{Arithmetic} \longrightarrow \text{Computation} \longrightarrow \text{Turing machines}.
$$

- **Binary strings $\to$ Numbers:** Positional or structural encoding becomes available as a consequence of sequential reading, mapping paths/sequences to numerical representations.
- **Numbers $\to$ Arithmetic:** Defining operations (addition, multiplication, order) on those representations yields arithmetic.
- **Arithmetic $\to$ Computation $\to$ Turing machines:** Encoding state transitions and tape rules recovers computable functions and universal computation.

**Conclusion (scoped to A1):** Using the observer's already-assumed reasoning capacity (A1), this sequence shows how **mathematical structures** (numbers, arithmetic, computation) and **information** can emerge as observer-side constructions..

---


$$
P(\gamma \mid O) \;=\; \frac{1}{Z_O}\, e^{-C_O[\gamma]}
$$

where $C_O[\gamma]$ is the description cost of a history $\gamma$ that contains $O$. The theory is therefore *effectively one-parameter*: define the observer, count the rest. It does **not** claim that observers like us carry more measure than other possible observers. It claims only a conditional statement: *given* $O$, here is what the rest typically looks like.

## 2. Two senses of "random"

If there were a rule preferring order, we would have to ask why that small subset rather than the vast typical rest. With no such rule:

- **Process randomness**: no law generates the outcome. **[argument]** This follows directly from the absence of any rule.
- **Outcome randomness**: the realized structure is algorithmically incompressible. **This does not follow.** Typical strings of the unconstrained ensemble are incompressible, but they contain no observers. Conditioning on "contains an observer" selects a thin, highly compressible slice. Order is not preferred by a rule; it is the only place the question can be asked.

Strictly, "random" already presupposes a measure, and a measure is structure. A better word for the base is *unconstrained*; randomness is what that looks like from inside.

### Why "most probable" needs care

A probability statement needs a measure, and a uniform measure over an unbounded base is not normalizable. Moreover, "uniform over outputs" and "uniform over programs" are different measures. The second gives the Solomonoff weight

$$
M(x) \;=\; \sum_{p\,:\,U(p)=x*} 2^{-|p|}, \qquad |K_U(x) - K_V(x)| \le c_{UV},
$$

with the choice of universal machine $U$ mattering only up to a constant (invariance theorem). Short descriptions are not *favored*; they *constrain few bits and leave the rest free*, so they cover more of the space. Order is a volume effect, not a preference. Probability is not a property of the base. It is observer-conditioned: $P(\gamma \mid O)$.

## 3. Randomness as compression residue

In a static, timeless picture nothing is sampled, so randomness cannot be a process. Write the full raster as a description $\psi$ plus a residual $r$:

$$
x \;=\; (\psi,\, r), \qquad K(x) \;\le\; K(\psi) + K(r \mid \psi) + O(1).
$$

If $r$ had any compressible structure, $K(r\mid\psi) < |r| - c$, then a shorter description than $\psi$ would exist and $\psi$ would not be the best codec. Optimality therefore forces

$$
K(r \mid \psi) \;\approx\; |r|,
$$

that is, the residual is maximally incompressible given $\psi$. **[argument]** Irreducible indeterminacy and the absence of hidden variables are not extra postulates; they are the statement that the description cannot be shortened further. This is what a real lack of rule predicts. The wavefunction is the observer, and Born sampling renders the part of the raster that $\psi$ does not predict.

Consequences:

- The residual should pass every randomness test *relative to* $\psi$; any detectable correlation beyond what $\psi$ encodes would falsify the picture. **[test]**
- Bell correlations are not a problem: the codec is global and does not factorize into local pieces.
- Nothing "chooses" among the walks of the equivalence class. Per-frame randomness is the class's internal multiplicity seen one frame at a time.

## 4. Qualia, reasoning, and the ladder

Qualia and logical reasoning are **not tools the observer uses** to select good worlds, and there is no free will implied. The base has no selection system, and once $\psi$ exists the story is already complete. They are structural features of the walks that carry them; what we call "using" them is what it feels like to be on a most compressible walk.

Counting argument for why a heuristic layer exists: an $n$-bit string admits $2^n$ arrangements, and only a vanishing fraction of the ways of splitting it into code and data describe Turing machines. The observer/observable split and the mathematics/non-mathematics split are generically *different* splits, so almost every configuration containing an observer mixes mathematical and non-mathematical content. An algorithm-only observer can exploit only a thin slice of its own structure. A heuristic compressor covers the rest, which motivates the ordering qualia $\to$ Turing. **[argument, informal]**

The measure that matters is description length of the observer's single string under *all* readings, not the observer's own compressing ability. A structure that models its surroundings has shared structure with them, which lowers the total description (a good-regulator style argument). **[conjecture]**

**Open point:** if description length is defined only through a universal Turing machine, the measure sees the structural footprint of a heuristic but not the "felt" part. The alternative is length defined up to *interpretive gauge equivalence* across all readings of the string, which needs an invariance theorem analogous to Solomonoff's. Which of the two is intended must be decided.

## 5. Readings of the observer's own structure

The world is a structure of the observer. Everything usually called "outside" is a way she interprets information in her own string:

| Interpretation | Definition |
|---|---|
| **Present** | the arrangement currently occupied |
| **Past** | arrangements recorded in memory as the world traversed so far |
| **Future** | arrangements with no memory record that can be algorithmically predicted from the past |
| **Reality** | interpretations that map back onto the observer's structure in future frames (she predicted correctly using "laws of physics") |
| **Dreaming** | interpretations that map back onto no forthcoming frame |
| **Other observers** | interpretations yielding structures approximately identical to the observer |

"Reality" thereby becomes an accounting category: the reading with the highest compression gain. It is graded, which is what an effective theory is. The past/future asymmetry corresponds to *stored* versus *derived*; the stored material is what the prediction did not cover, which links the arrow of time to the residual $r$ of §3. **[conjecture, test]** Check for an asymmetry in compressibility of past versus future readings in the Ehrenfest testbeds.

## 6. Shared structure and objectivity

The overlap between observers is **shared structure**. In algorithmic terms:

$$
I(x:y) \;=\; K(x) + K(y) - K(x,y) \quad (\text{up to } O(\log) \text{ terms}),
$$

so a joint description is shorter by exactly what is held in common. Measure comes from shared structure; nothing else (no coordination or maintenance cost) is involved. The software-library analogy is only an intuition pump.

"Approximately identical" needs a metric, and the normalized information distance supplies one from description length alone:

$$
\mathrm{NID}(x,y) \;=\; \frac{\max\{K(x\mid y),\,K(y\mid x)\}}{\max\{K(x),\,K(y)\}}.
$$

Consequences:

- **Mathematics is universal** because all reasoning reuses the same common building blocks; the invariance theorem makes competing "mathematics" differ only in surface syntax.
- A **hierarchy of sharing**: logic and arithmetic, then geometry, then physical law, then local details; disagreement concentrates at the periphery.
- **Solipsism is suppressed, not forbidden**: an observer sharing nothing with any reading carries the least weight.
- Objectivity corresponds to invariants of the readings (compare diffeomorphism invariance). **[conjecture]**

## 7. Geometry, self, and body

Geometry is the reading that splits the observer's information into

- **self**: information that co-moves with her across frames (identity), and
- **outside**: information that does not (the universe, other observers).

Instantiation in a static structure means only the arrangements the walk visits and how they are read. The self/outside boundary has no fixed place; it sits where co-movement is strongest, so it is determined by compression. **[conjecture]** In this picture:

- The **body** is the most probable observer walk, seen geometrically.
- The **brain** is what memory and reasoning look like when interpreted geometrically.
- "Legs bend" because the walks that carry weight avoid structure that would let information dissolve.

**[test]** Define the self operationally as the set of bits whose arrangement stays correlated across the walk, and check whether the split minimizing description length matches the geometric one.

## 8. Survival as a probability gradient

An abrupt event (a gunshot, an explosion) has a slowly decaying spectrum. For a step edge the Fourier coefficients fall like

$$
|\hat f(k)| \;\sim\; \frac{1}{k},
$$

whereas a smooth transition of width $w$ needs modes only up to $k \lesssim 1/w$, and an analytic profile has an exponentially decaying tail, $|\hat f(k)| \sim e^{-w k}$. With a spectral cost $C \sim N_{\text{modes}}(\varepsilon)$, the weight of crossing a sharp edge is suppressed roughly as

$$
\mathrm{weight} \;\sim\; e^{-C}, \qquad C \;\text{growing as } w \to 0 .
$$

**[conjecture]** She does not "die because the brain stops thinking"; the walk can no longer continue as a compressible path, because dissolving into noise is extremely expensive. This is not a force. It is a probability gradient, the same kind of object as gravity, seen at a different scale: fear, reflexes and body plan are the geometry of moving along heavy walks. Slow loss of modes lowers the compression gain smoothly, so the measure predicts that observers mostly end gradually (senescence) rather than abruptly, and that structures cheaply continuing the observer's description (such as offspring sharing most of her structure) are low-cost readings.

**Caveat (keep explicit):** these are statements about relative weights within the class of walks containing her. A static structure has no "after" that she passes through, so nothing here licenses quantum-immortality-style conclusions.

## 9. Tests and next steps

1. **Sharpness scaling** in the Gaussian blob walks: measure the weight of crossing a localized high-mode region against edge width $w$ and mode count. One-parameter scan.
2. **Aging versus bullet**: add a mode-dropout process and compare gradual versus abrupt exits.
3. **Residual randomness**: verify that the Born residual is incompressible relative to $\psi$.
4. **Past/future asymmetry** of compressibility in the Ehrenfest testbeds.
5. **Self split**: compare the compression-optimal self/outside split with the co-movement definition.
6. **Observer-definition universality**: vary $O$ and check which results survive; whatever survives is a prediction, and what does not is an artifact of the chosen definition.

## 10. Open problems

- Length measured through Turing readings only, or across all readings of the string (§4).
- The observer conditioning must pick out the ordered subset *non-circularly*: "observer" cannot presuppose the structure being derived.
- Whether the Born rule follows from the class multiplicity counting or is still assumed at the rendering step.
- Whether any physical-layer choices (particle content, gauge group) are contingent "standards" or forced by compression.
- A consistency condition for overlapping observers' predicted frames, as a possible source of the intersubjective content of GR.