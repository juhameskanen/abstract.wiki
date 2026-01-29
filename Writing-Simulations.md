# Simulation Fidelity Guidelines

## Overview

This page defines standards and constraints for writing simulations that are faithful to the informational framework underlying the theory. It exists because brute-force simulation of all informational configurations is computationally intractable even for small systems. Every practical implementation must introduce approximations. The goal is not to eliminate approximations, but to make them explicit, controlled, and theory-preserving.

A simulation is considered *faithful* if its constraints arise from computational limits rather than from hidden ontological assumptions that contradict the theory’s axioms.

This document specifies:

- the combinatorial problem,
- unavoidable limits,
- acceptable classes of approximation,
- forbidden shortcuts,
- and best practices for validation.



## The Combinatorial Barrier

Let a system contain **n bits** of information.

- The number of possible informational states is:  
  **2ⁿ**
- The number of ways to order or traverse these states is:  
  **(2ⁿ)!**

This growth is super-exponential. Even for modest n, exhaustive enumeration is impossible.

### Implication

No simulation can:

- enumerate all configurations,
- explore all orderings,
- or represent the full state space explicitly.

Any implementation that claims completeness is mathematically incorrect.

Therefore, every simulation must:

1. sample,
2. compress,
3. constrain,
4. or structurally generate the state space.

These are not optional optimizations — they are structural necessities.



## Core Fidelity Principle

**A simulation must preserve informational neutrality.**

This means:

> The simulator must not privilege a configuration unless the privilege is explicitly encoded in the model’s rules.

Bias introduced by convenience, performance shortcuts, or data structures can create artificial physics.

A faithful simulation:

- restricts exploration,
- but does not redefine the ontology.



## Acceptable Approximation Classes

The following approximation strategies are allowed, provided they are documented.

### 1. Symmetry Reduction

If two configurations are informationally equivalent under a defined symmetry group, they may be treated as one class.

Examples:

- permutation symmetry,
- rotational equivalence,
- relabeling invariance.

Requirement:

The equivalence relation must be explicitly defined and justified.

Hidden symmetry assumptions are not allowed.



### 2. Entropy-Bounded Sampling

Instead of exploring all configurations, the simulation may:

- sample configurations within an entropy band,
- or follow a monotonic entropy trajectory.

This is valid because the theory permits ordering by entropy without requiring enumeration of all permutations.

Constraint:

The entropy metric must be intrinsic to the informational structure, not imposed externally.



### 3. Procedural State Generation

A simulation may generate states algorithmically rather than storing them explicitly.

This includes:

- rule-based evolution,
- graph rewriting systems,
- constraint solvers,
- cellular automata,
- generative grammars.

The generator must:

- be deterministic or explicitly stochastic,
- operate only on information-local rules.

Global hidden controllers are forbidden.



### 4. Statistical Representations

Macroscopic observables may be represented statistically if:

- microstate rules are preserved in principle,
- the statistical layer is a compression, not a replacement.

This is equivalent to coarse-graining, not ontological substitution.



## Forbidden Approximations

The following shortcuts break fidelity.

### Hidden Preferred Frames

Any structure that:

- introduces a privileged coordinate system,
- embeds absolute time outside the model,
- or injects external ordering,

creates artificial structure not derived from the information itself.



### Hard-Coded Outcomes

Results must emerge from rules.

A simulation that:

- injects expected results,
- clamps variables to match theory,
- or forces convergence,

is not a simulation — it is a visualization.



### External Semantics

No variable may carry meaning not encoded in its informational role.

Example:

A bitstring representing “particle” vs “field” as labels is invalid unless the distinction emerges from internal structure.

Semantics must arise from configuration, not annotation.



## Implementation Requirements

Every simulation must ship with:

### 1. Assumption Log

A machine-readable file listing:

- approximations used,
- symmetry reductions,
- entropy constraints,
- sampling strategies.

If an assumption is not logged, it is considered a bug.



### 2. Reproducibility Mode

The simulation must support deterministic replay via:

- seed locking,
- fixed rule order,
- explicit randomness sources.

Faithfulness requires auditability.



### 3. Scaling Disclosure

Documentation must specify:

- maximum explored state size,
- compression ratios,
- sampling density.

Users must know what portion of state space is actually explored.



## Validation Strategies

Faithfulness cannot be proven, but it can be stress-tested.

Recommended tests:

### Invariance Tests

Results should not change under:

- relabeling of indices,
- permutation of equivalent states,
- rotation of representation.

If results change, hidden structure exists.


### Entropy Trajectory Tests

Verify that:

- entropy measures behave consistently,
- ordering is not an artifact of implementation.

Unexpected entropy collapse or explosion indicates bias.



### Subsystem Isolation

A subsystem should evolve identically whether:

- simulated alone,
- or embedded in a larger simulation.

Cross-scale interference reveals hidden coupling.



## Practical Guidance

Perfect fidelity is impossible.

The objective is:

> controlled approximation with transparent bias.

A simulation is acceptable if:

- its limits are explicit,
- its shortcuts are structural,
- and its emergent behavior is traceable to rules.

The worst failure mode is not inaccuracy — it is hidden assumptions masquerading as physics.



## Summary

Because (2ⁿ)! grows faster than any feasible computation:

- exhaustive simulation is impossible,
- approximation is mandatory,
- but ontology must remain untouched.

A faithful simulator:

- compresses without inventing,
- restricts without redefining,
- and samples without privileging.

Anything else is a model of the programmer, not a model of the $IaMe$ informational universe.
