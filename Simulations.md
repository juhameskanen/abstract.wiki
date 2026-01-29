# Simulations

- [Observer Filtered Gibbs 1D](Observer-Filtered-Gibbs-1D)
- [Observer Filtered Gibss 2D](Observer-Filtered-Gibbs-2D)
- [Observer Filtered Born 2D](Observer-Filtered-Born-2D)



# Observer-Filtered Gibbs Simulation — Conceptual Overview


<table><tr valign="top"><td>
  <img src="https://raw.githubusercontent.com/juhameskanen/abstract/main/gallery/observer_gibbs_sim_1d.gif" width="400"/>
</td><td align="top">
<em>This is not a noise-filtering model.</em>
This minimal simulation demonstrates how smooth, law-like behavior can emerge from a combinatorially large space of microscopic histories without assuming any underlying deterministic signal, purely through observer conditioning and compression.
<p>
Simulations:
<ul>
<li> <a href="https://raw.githubusercontent.com/juhameskanen/abstract/main/papers/theory-of-everything/simulation/observer_gibbs.py">observer_gibbs_sim.py</a></li>
<li> <a href="https://raw.githubusercontent.com/juhameskanen/abstract/main/papers/theory-of-everything/simulation/observer_gibbs_2d.py">observer_gibbs_sim_2d.py</a></li>
</p>
</td></tr></table>

## What the Simulation Does (High-Level)

The simulation samples entire time histories of microstates from a large configuration space, assigning probabilities based on how compressible those histories are. An observer with limited resolution then projects these histories into coarse-grained trajectories.

The key result is that smooth macroscopic behavior emerges as the most probable observer-compatible description, even though the underlying micro-histories remain chaotic.


## Micro-Histories

A history is represented as a binary matrix:

```
history ∈ {0,1}^{T × k}
```

where:
- `T` is the number of time steps
- `k` is the number of bits per time slice

Each row represents the complete microscopic configuration at one instant.  
Initially, histories are pure noise.

There is **no assumed equation of motion** and **no forward-time evolution rule**.


## Complexity as Compression Cost

A complexity functional is defined as:

```
C[γ] = Σ_t Hamming(γ_t, γ_{t−1})
```

This measures how much the microstate changes from one time step to the next.

Interpretations:
- Temporal description length
- Minimum number of bit edits needed to encode the history
- Degree of temporal roughness

Low complexity histories are **highly compressible**.


## Gibbs Measure Over Histories

Histories are sampled using a Gibbs distribution:

```
P(γ) ∝ exp(−λ C[γ])
```

where:
- `λ` controls the strength of the compression bias

This is implemented via Metropolis–Hastings updates over *entire histories*, not over states evolving in time.

As λ increases:
- High-complexity (rough) histories are exponentially suppressed
- Smooth histories dominate the probability measure

This implements an **Occam / MDL prior** over spacetime histories.


## Definition of the Observer

In this simulation, an **observer is not a conscious agent or measuring device**.

An observer is formally defined as a **coarse-graining map**:

```
O : {0,1}^{T×k} → [0,1]^{T/Δt}
```

implemented by:
- Grouping time steps into non-overlapping windows
- Averaging over both time and bits within each window

The observer sees only:
- Bit density
- At coarse temporal resolution

The observer **forgets**:
- Individual bit identities
- Fine time structure
- Microstate correlations


## Observer-Induced Equivalence Classes

The observer induces equivalence classes over histories:

```
γ₁ ~ γ₂  ⇔  O(γ₁) = O(γ₂)
```

Many distinct micro-histories become observationally indistinguishable.

Crucially:
- Probability is assigned **before** observation
- Physical regularity emerges **after conditioning on the observer**

---

## Emergence of Smooth Trajectories

Two views of the same history are plotted:

### Micro View
- Bit density per time step
- Remains noisy and fluctuating
- No explicit dynamics imposed

### Observer View
- Coarse-grained averages
- Smooth, predictable trajectories
- Increasingly regular as λ increases

Smoothness is **not imposed** — it is **selected**.


## Why This Is NOT a Noise Filter

Averaging or low-pass filtering assumes:

1. A true underlying signal exists  
2. Noise is accidental  
3. Filtering is post-processing  
4. Probability is unchanged by observation  

This simulation assumes none of these.

Instead:
- There is **no privileged signal**
- Microscopic chaos is typical, not noise
- The observer **changes which histories are probable**
- Laws emerge from **selection**, not reconstruction



## Key Distinction

**Filtering** asks:

> Given a noisy signal, what is the best estimate of the true one?

**This simulation asks**:

> Given an observer and a compression bias, which histories overwhelmingly exist?


## Conceptual Summary

- Smooth macroscopic laws are not fundamental
- They arise as maximally compressible representatives of observer-defined equivalence classes
- Different observers induce different emergent regularities
- Dynamics are an inference artifact, not a primitive


## One-Line Takeaway

> In an observer-conditioned Gibbs ensemble, maximally compressible histories dominate, and when projected through coarse observers this dominance manifests as smooth, law-like behavior—without assuming any underlying signal or dynamics.
