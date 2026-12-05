# Why the Born Rule

## 1. The problem

In standard quantum mechanics the probability of an outcome is the squared modulus of its amplitude,

$$p_k = |\psi_k|^2 = a_k^2 + b_k^2, \qquad \psi_k = a_k + i b_k$$

Textbooks postulate this \[born1926\]. Several programmes try to derive it from weaker premises. We summarise the three best known, compare what each must assume, and then show why the squared modulus is the natural weight in the present framework.

## 2. Three standard derivations

### Gleason

Gleason's theorem \[gleason1957\] is a mathematical result. Let $\mu$ assign to each projector $P$ on a Hilbert space of dimension $\ge 3$ a number in $[0,1]$ such that $\sum_k \mu(P_k)=1$ for every complete orthogonal set $\{P_k\}$. Then $\mu(P)=\mathrm{Tr}(\rho P)$ for some density operator $\rho$; for a pure state this is $|\langle\psi|\phi\rangle|^2$.

The substantive premise is *non-contextuality*: the weight of $P$ does not depend on which other projectors complete it to a basis. The Kochen--Specker theorem \[kochen1967\] shows this fails for deterministic hidden values, so it is reasonable only for probabilities. The theorem fails in dimension 2; extensions to generalised measurements \[busch2003,caves2004\] remove the dimension restriction at the price of non-contextuality over POVMs.

### Deutsch--Wallace

Deutsch \[deutsch1999\] and Wallace \[wallace2010,wallace2012\] treat the problem as one of rational decision in an Everettian setting. An agent betting on measurement outcomes must satisfy ordinary axioms of preference (transitivity, additivity of value) plus physical principles such as *measurement neutrality* (value depends on the state and payoffs, not on the physical implementation) and *branching indifference* (the agent does not care how many branches realise an outcome, only about its amplitude). Equal-amplitude cases then receive equal value, fine-graining extends this to unequal amplitudes, and $|\psi|^2$ weights follow.

Non-contextuality enters through the equivalence principles. Critics \[barnum2000\] argue that "value depends only on the state" already presupposes that probabilities are a function of the state.

### Zurek

Zurek's envariance argument \[zurek2003,zurek2005\] considers an entangled system--environment state $\sum_k a_k |s_k\rangle|e_k\rangle$. A unitary acting on $S$ alone (e.g. swapping two Schmidt states) can be undone by a unitary on $E$ alone, restoring the global state. Since nothing done to $E$ can change the state of $S$, the swap cannot have changed the probabilities of $S$. Hence outcomes with equal-magnitude coefficients are equiprobable. Unequal coefficients are fine-grained with ancillas into equal ones, and counting gives $p_k=|a_k|^2$.

Non-contextuality appears as the premise that the probabilities of $S$ depend only on the Schmidt coefficients. Critics \[schlosshauer2005\] argue that this assumes probabilities are already well defined and state-determined.

### Comparison

| | Gleason | Deutsch--Wallace | Zurek |
| :--- | :--- | :--- | :--- |
| **Type** | Mathematical theorem | Decision theory | Symmetry (envariance) |
| **Input** | Measure on projectors, additive on bases | Rationality axioms, branching indifference | Entanglement, locality of $E$ actions |
| **Where non-contextuality enters** | Assumed outright | Equivalence principles | Premise that $S$ depends only on Schmidt coefficients |
| **Main criticism** | Non-contextuality; fails for $\dim=2$ | Circularity \[barnum2000\] | Presupposes probability \[schlosshauer2005\] |
| **Common pattern** | A symmetry or invariance principle is postulated, then fine-graining reduces the problem to counting. | | |

All three postulate the symmetry that makes counting legitimate. The aim here is to obtain that symmetry from the ontology.

## 3. The present framework

### Axioms

We do not claim to assume nothing, since "assume nothing" is itself an assumption and fails by self-reference. Two assumptions are made.

* **A1:** An observer exists and is capable of reasoning. This is not a free choice: denying it is performatively self-defeating, since there would be no one to deny anything. The observer is a structure of high complexity.
* **A2:** A complete theory of everything exists, so no structure is assumed as fundamental, not even information.

Together these hold only if the base is structureless and everything, including information and mathematics, is emergent.

### Ontology and measure

**Ontology.** Start with an unbounded, structureless "anything". The minimal emergent operation is a *split*, yielding two "anythings" (unaries). Repeated splits give a hierarchy of unary structure, from which binary distinctions, information and full mathematics arise. Nothing runs and nothing is generated in time: structure is a matter of how the base is read. Bits do not fix their own interpretation ("11" is 3 only relative to a decoding).

**Measure.** All possible structures are equal. The weight of an observer-structure is the number of ways the base can be arranged to decode it, that is, the size of its equivalence class. Since the observer is the decoder, no external reference machine is assumed, which is what distinguishes this from the universal prior \[solomonoff1964\]. Structures in which the decoder can eliminate redundancy by compression have the shortest descriptions and the largest classes, so they dominate the measure (compare \[schmidhuber1997,tegmark1998\]). An observer therefore finds herself in a smooth, compressible structure.

### The wavefunction as a spectral codec

Compression of a structure into a code plus data is a change of representation. The wavefunction is identified with the transform-domain code that a compressing decoder converges on, in the way a JPEG stores coefficients in a basis where the signal is sparse. The compression lies in the representation and the laws (short local Hamiltonians, low-entropy structure), not in the raw amplitude count, and not every state is sparse in some basis.

That the code is complex is observed: real-valued quantum theory has been experimentally ruled out \[renou2021\]. Complex amplitudes are also the economical case in reconstruction programmes, where they satisfy local tomography \[wootters1990,hardy2001,chiribella2011\], and the choice of number field is fixed by informational axioms \[masanes2011\]. For this framework that observation is a target: the measure, once worked out, must favour the complex codec, or the framework is refuted by existing data.

## 4. Why the square

The squared modulus is not obtained from a single argument. It comes from a chain of three steps, and the status of each differs.

**Step (i): the codec needs Hilbert-space geometry.** A compressing decoder must be able to truncate, merge and re-express coefficients in another basis with a known loss. This requires a norm that is preserved under change of basis. Among $p$-norms, the 2-norm is the only one preserved by non-trivial continuous reversible linear maps \[aaronson2004\]; those maps are orthonormal (unitary in the complex case). For $p\neq 2$ only permutations remain. If the minimal-description codec is forced to be of this kind, the structure of a Hilbert space (inner product, orthonormal bases, projectors) is obtained. *This step is not yet derived from the measure; see Section 5.*

**Step (ii): non-contextual weights are $\mathrm{Tr}(\rho P)$.** Given Hilbert-space structure of dimension $\ge 3$, Gleason's theorem \[gleason1957\] states that any weight $\mu$ on projectors with $\sum_k \mu(P_k)=1$ over every orthonormal basis has the form $\mu(P)=\mathrm{Tr}(\rho P)$. The theorem does not construct the inner product and does not turn amplitudes into probabilities by itself: the quadratic form is a property of the space on which it acts.

The premise it needs is non-contextuality, i.e. the weight of $P$ must not depend on the basis completing it. Here the present ontology is argued to help: it contains no privileged structure, so the equivalence relation between decodings should make no reference to a basis. We regard this as a claim to be established, namely that the equivalence relation is basis-free, not as a result already obtained. In dimension 2 the theorem fails, and one must appeal to its extensions to generalised measurements \[busch2003,caves2004\], which require non-contextuality over POVMs.

**Step (iii): the squared norm.** For a pure state $\psi$ and a projector onto $\phi$, step (ii) gives $\mu=|\langle\phi|\psi\rangle|^2$, and for a complex amplitude $|z|^2=a^2+b^2$. Pythagoras (Parseval in the spectral setting) explains why squared lengths add over orthogonal components, and hence why only squares can sum to one. This is a consistency check inside the 2-norm geometry, not an independent derivation: it presupposes step (i).

**Summary.**

$$\text{norm-preserving codec (open)} \;\Rightarrow\; \text{Hilbert space} \;\xrightarrow{\text{non-contextuality}}\; \text{Gleason} \;\Rightarrow\; p_k=|\psi_k|^2$$

The ontology is argued to supply the middle premise. The first arrow is the main unproven step.

### Fine-graining: two conventions

Wallace and Zurek both fine-grain unequal amplitudes into equal ones and then count. Two conventions are involved, and they must be kept apart.

* **Leaf counting (this framework).** The weight of a structure is the number $N$ of equivalent leaves in the split hierarchy. Splitting a branch into $n$ sub-branches, each equivalent to an unsplit leaf, *increases* its weight by a factor of $n$, and the probability of an outcome is $N_k/\sum_j N_j$. Amplitudes do not appear.
* **Amplitude-preserving splitting (Zurek).** A term of amplitude $a_k$ is divided into $n$ sub-branches of amplitude $a_k/\sqrt{n}$ each, so that $n\,|a_k/\sqrt{n}|^2=|a_k|^2$: the total weight of the branch is *conserved*. Equal sub-branches are equiprobable and counting gives $p_k=|a_k|^2$.

The two agree exactly when $|a_k|^2\propto N_k$, that is, when the amplitude stored by the codec has magnitude $\sqrt{N_k}$ up to a common normalisation. This is the bridge between the measure over structures and the quantum amplitude, and it is not yet established here. One suggestive observation (conjectural): a branch represented as the sum of $N$ orthonormal leaf states with unit coefficients has squared norm $N$, so leaf counts are naturally squared lengths in the 2-norm. Whether the codec actually represents a branch this way follows from step (i) and is part of the open problem below.

## 5. Open problems

The argument is a programme, not yet a derivation. The steps remain in order of importance.

1. **The codec is norm-preserving and complex (centrepiece).** Show that the minimal-description decoder is forced to be linear, 2-norm-preserving and complex, i.e. that such codecs dominate the measure. Both the Hilbert-space structure of step (i) and the leaf-count bridge of Section 4 depend on this. The observed complex wavefunction, with real-valued quantum theory experimentally excluded \[renou2021\], is the target the derivation must hit; failing to hit it would falsify the framework.
2. **Basis-free equivalence.** Show that the equivalence relation on decodings makes no reference to a basis, which supplies the non-contextuality premise of Gleason's theorem.
3. **Leaf counts to amplitudes.** Show that $|a_k|^2\propto N_k$, i.e. that the compressed code of a leaf count has magnitude $\sqrt{N_k}$, so that the square is not an extra input.
4. **Normalisation.** "All structures are equal" has no uniform measure over an infinite set. Compression must regularise, as in Solomonoff-type priors \[solomonoff1964\], and the cut-off or ordering must be specified.
5. **The phase.** Locate the step in the split hierarchy at which two real components become one complex amplitude.