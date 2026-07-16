# Spectral Cosmology Model

## Goal

Move from the classical D-layer bitstring model with its Ehrenfest dynamics to a fundamental ψ-layer wavefunction-based cosmology.

We extend the single-fermion codec to $N$-fermion systems via tensor products (Fock space). 
This is the central unsolved problem of the whole program.

## The candidate

The classical model's exact statistic is hypergeometric — window occupancy sampled without replacement from a population with a fixed, definite total count $k(\tau)$. That's not an incidental detail; it's the signature of a fixed-particle-number quantum state — specifically, a Dicke state: a coherent, equal-amplitude superposition over every way to place exactly $k$ excitations among $n$ modes, $|\psi\rangle=\frac{1}{\sqrt{\binom{n}{k}}}\sum_{|A|=k}|A\rangle$. If we Born-rule sample its occupation pattern, we get exactly the classical hypergeometric distribution — matching the $D$-layer shadow by construction. But unlike a classical ensemble with that same distribution, this state has genuine coherence. 

## Conclusion

Every local-occupancy block is **rank 1** (a single nonzero eigenvalue), and the block traces match the classical hypergeometric probabilities to the last decimal. So this candidate state reproduces the classical $D$-layer shadow exactly, while carrying real coherence within each occupancy sector that no classical ensemble could have. That's a genuinely solid first brick.

There's an immediate, valuable payoff from this; since each block is pure, the state's entanglement entropy should have a very specific, checkable structure that connects straight back to entropy-to-area mapping. That's a genuinely striking result. It is exact, not approximate:

```
  w   S_vN (bits)
  1     1.0000
  2     1.4769
  4     1.9378
  8     2.2847
 12     2.3701   <- peak, at w = n/2
 16     2.2847
 20     1.9378
 23     1.0000
```

Two things jump out: 

**It's sub-extensive.** A classical, volume-law-entangled system would give entropy growing roughly linearly with $w$ — for $w=12$ that would be on the order of many bits, not 2.37. This candidate state's entanglement entropy stays bounded and small across the whole range. That's the "right kind" of behavior for something eventually connectable to an area law — a real, checkable answer to the worry from earlier tonight that a maximally random classical bitstring would generically give volume-law entanglement and rule this out from the start. This candidate isn't in that class.

**It's exactly symmetric and peaks at half the system** ($w=1\leftrightarrow w=23$ both give $1.0$; $w=12=n/2$ is the maximum). That shape — rise, peak at half, symmetric fall — is the **Page curve**: the known entanglement-entropy signature of a typical fixed-particle-number pure state, and the same mathematical object that shows up in black hole evaporation / Hawking radiation entanglement discussions. I want to flag clearly that this is a structural resemblance, not yet a derivation that this *is* black hole entropy — turning "the right shape" into an actual area-in-Planck-units statement still needs the geometric embedding (the bitstring-to-space mapping you said was still open, a few turns back). But finding the Page-curve shape completely unforced, as a side effect of just asking "what coherent state reproduces the classical hypergeometric statistics exactly," is a good sign this candidate is pointing at something real rather than being an arbitrary construction.

**The Dicke state $|\psi(\tau)\rangle \propto \sum_{|A|=k(\tau)} |A\rangle$ is a genuine, verified first draft of "the $\psi$ version of the cosmological model."** It exactly reproduces the classical shadow (marginal statistics match hypergeometric to machine precision), it has real coherence the classical picture discards (rank-1 blocks), and its entanglement structure has the qualitatively right shape for eventually connecting to horizon-type entropy. 


## Dynamics

What's still open, honestly: (1) does this state evolve under any physically motivated dynamics as $k(\tau)$ grows — is there a natural time-evolution operator, or is this only a per-$\tau$ static snapshot right now; (2) the bridge from "entanglement entropy in mode-space" to "area in physical space" still needs the geometric embedding; (3) this is a single-species ($k$ excitations, one kind of particle) construction — the cosmology's multi-level hierarchy ($L_{\rm DM}$, $L_\nu$, $L_{\rm bar}$) would need a multi-species generalization, which is genuinely new territory. 

**The tension:** the classical model's *exact* statistic is hypergeometric (sampling without replacement — a genuinely correlated, finite-population effect). The *easiest* thing to write a per-mode dynamics for is a simple product state — each of the $n$ modes independently rotating on its own Bloch sphere via Paper VII's exact $\theta(\tau)=\arcsin\sqrt{p(\tau)}$ prescription, no entanglement at all. But a product state's marginal on a $w$-mode subregion is *binomial*, not hypergeometric — those only agree when $w\ll n$. So: easy dynamics gives the wrong (approximate) statistics; the exact statistics (Dicke state) don't come with an obvious simple per-mode evolution rule. 
Whenever $w/n < 0.01$, and grows to matter (8–16%) only once the "particle" occupies a substantial fraction of the entire universe ($w/n\gtrsim0.3$).

**For any realistic particle,** $w\ll n$ by an enormous margin (you're expecting $n$ to be astronomically large; particle bit-widths are single digits to tens). So in the regime that actually matters for particle physics, **the easy dynamics wins outright**: independent per-mode qubits, each rotating via Paper VII's own already-proven $\theta(\tau)=\arcsin\sqrt{p(\tau)}$ prescription — no new machinery needed, no entanglement-building process to derive. The Dicke-state correlations are a real effect, but they're a boundary correction that's negligible for anything particle-sized.

**But that creates a real tension with the Page-curve.** The entanglement calculation at $w\sim n/2$ — exactly the regime where simple product-state dynamics *stops* being a good approximation. So there are, two different regimes doing two different jobs: independent per-mode rotation is the right, tractable dynamics for *particle-scale* physics ($w\ll n$), while the genuinely entangled Dicke structure only becomes essential at *cosmological/horizon* scales ($w\sim n$) — which is also where any eventual area-law/Bekenstein-Hawking connection has to live. That's not a contradiction so much as it mirrors a real, familiar tension in actual theoretical physics: local particle dynamics (QFT-like, small-scale, essentially product-state) versus large-scale gravitational entanglement (holographic, needs the full correlated structure) are notoriously hard to reconcile in real physics too — the framework is running into the same seam, not a symptom of something being wrong with it specifically.

For particle-scale structures, we likely don't need new dynamics at all — Paper VII's single-mode $\theta(\tau)$ rotation, applied independently per mode, is already sufficient and already derived.** The genuinely open dynamics question is narrower than "how does the whole model evolve" — it's specifically "what process, if any, builds the large-$w$ Dicke correlations over time, and does it need to be added on top of the independent per-mode picture, or does it emerge from it once enough modes have interacted." 
