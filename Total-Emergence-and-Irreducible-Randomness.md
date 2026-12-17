# Total Emergence and Irreducible Randomness

*Status: working notes. Each claim is tagged* **[argument]** *(follows from the framework's own counting), **[conjecture]** (plausible, not yet shown) or **[test]** (can be checked in a toy model).*

## 1. Setting

The base is unbounded and structureless: no fields, no spacetime, no law, not even a rule preferring nothing over something. Everything else is emergent, including *probability itself*.

The ladder of emergence used throughout:

$$
\text{base} \;\to\; \text{unary} \;\to\; \text{binary (bitstring)} \;\to\; \text{qualia (heuristic)} \;\to\; \text{Turing machine (reasoning)}
$$

The only axiom is **A1: the observer exists** ("I am"). Why this is *felt* is not explained and is not claimed to be; it sits outside the framework as the one input. Given an observer definition $O$, everything else is counting:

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