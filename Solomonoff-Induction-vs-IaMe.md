# $IaM^e$ vs. Solomonoff Induction

Mathematically, $IaM^e$ can be viewed as a physics-ready analogue of Solomonoff Induction, where discrete program length is replaced by a continuous, observer-relative complexity functional. While the overall structure is similar, the differences are critical and give $IaM^e$ its predictive power for physics.

## Formal Mapping

In Solomonoff Induction, the probability of a string $x$ is given by:

$$
P(x) = \sum_{p:U(p)=x^*} 2^{-l(p)}
$$

If we restrict to the shortest program, this simplifies to $P(x) \approx 2^{-K(x)}$, where $K(x)$ is the Kolmogorov complexity of $x$.

In $IaM^e$, we write:

$$
\mathbb{P}(\gamma \mid O) = \frac{1}{Z_O} , \exp\big(-\lambda , \mathcal{C}_O[\gamma]\big)
$$

Here we have replaced discrete program length with a **computable complexity functional** $\mathcal{C}_O[\gamma]$ that depends on the observer $O$, and the sum over histories is replaced by a **partition function** $Z_O$, connecting directly to statistical mechanics.

## Key Differences

### 1. Observer Conditioning ($\Gamma_O$)

Solomonoff Induction is usually passive: it predicts the next bit of a sequence. In $IaM^e$, we filter the universe for histories $\gamma \in \Gamma_O$ that sustain a given observer. This is **combinatorial selection**, not predictive inference. Typical observers are those with the largest number of descriptions, which are also the most compressible.

### 2. Partition Function $Z_O$

The normalization constant:

$$
Z_O = \sum_{\gamma \in \Gamma_O} \exp(-\lambda , \mathcal{C}_O[\gamma])
$$

contains all the thermodynamic information of the ensemble of observer-compatible histories. Physically, $\ln Z_O$ is analogous to free energy, and ensemble averages over $Z_O$ determine the emergent laws of physics seen by the observer.

### 3. Complexity Measure $\mathcal{C}_O$

Kolmogorov complexity is discrete, uncomputable, and highly sensitive: one bit change can completely alter the output. In $IaM^e$, $\mathcal{C}_O$ is defined over a **countable basis of wavefunction components**, but the resulting measure is continuous in amplitudes and phases. This makes the framework robust: small variations in the informational substrate do not destroy observer identity or typicality.

### 4. Wavefunction as Compression

While Solomonoff programs are executed on an abstract machine, in $IaM^e$ all structure emerges from information itself. The complex-valued wavefunction provides a smooth, minimal representation of histories that maintains causal continuity. QM and GR are then understood as **compressed forms of information**: the physics we observe is a manifestation of the most efficient encoding that sustains observers.

## Summary

* $IaM^e$ is the physics-ready analogue of Solomonoff Induction.
* Observer conditioning turns passive prediction into combinatorial selection.
* Continuous, observer-relative complexity replaces discrete program length.
* Wavefunction compression ensures smoothness and robustness, explaining the emergence of quantum and relativistic laws.

This formal mapping highlights how $IaM^e$ preserves the predictive power of algorithmic induction while making it directly applicable to the structure of observed physical reality.
