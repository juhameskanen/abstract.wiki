# Binary from a structureless self-similar base

Note, November 2026

## Setting

Let X be a set with no structure: the only structure is equality, so its symmetry group is Sym(X), the group of all bijections of X. A *description* of X is a family F of subsets of X. Its symmetry group is Aut(X,F) = {π ∈ Sym(X) : π(F) = F}. Two members of F are *indistinguishable* if some element of Aut(X,F) maps one to the other. An *intrinsic binary distinction* on a set of blocks is a partition of it into two nonempty classes, each invariant under Aut(X,F). Such a partition exists iff the blocks fall into at least two orbits.

Write A ≅ B for "there is a bijection from A to B".

## Axiom (self-similarity)

X is nonempty and X ≅ X ⊔ X. Every part of the base is of the same kind as the base.

Consequence: X is infinite, since for a finite nonempty set |X ⊔ X| = 2|X| ≠ |X|. Conversely, with the axiom of choice every infinite set satisfies the axiom. Nothing else about X, in particular its cardinality, is used below.

A *split* of X is a pair of disjoint sets A, B with A ∪ B = X, A ≅ X and B ≅ X. Splits exist: take a bijection X ⊔ X → X and let A, B be the images of the two copies.

## Proposition 1 (the split is not in the base)

Sym(X) acts transitively on ordered splits (A, B).

*Proof.* Given splits (A, B) and (A', B'), choose bijections f: A → A' and g: B → B'. They exist because all four sets are equinumerous with X. Then π = f ∪ g is a permutation of X with π(A) = A' and π(B) = B'. ∎

Hence no split is invariant under Sym(X). Choosing one is data supplied by the describer, not a feature of X. "Division by 2" is not an operation on X, only the existence of many equivalent splits.

## Proposition 2 (one split gives no bit)

Let F = {A, B} for a split. Then A and B are indistinguishable, so {A, B} has no intrinsic binary distinction.

*Proof.* Choose a bijection f: A → B and put π = f on A and f⁻¹ on B. Then π ∈ Aut(X,F) swaps A and B, so {A, B} is a single orbit. ∎

## Proposition 3 (a nested split gives a bit)

Split A further into A₁ ∪ A₂, with A₁ ≅ A₂ ≅ X, and let F = {A, B, A₁, A₂}. Then the blocks A₁, A₂, B form exactly two orbits under Aut(X,F), namely {A₁, A₂} and {B}.

*Proof.* Every π ∈ Aut(X,F) preserves inclusion among members of F. A is the only member that properly contains another member, so π(A) = A, hence π(B) = B, and π(A₁) ∈ {A₁, A₂}. Conversely, a bijection f: A₁ → A₂ gives the permutation that is f on A₁, f⁻¹ on A₂ and the identity elsewhere, which swaps A₁ and A₂ and lies in Aut(X,F). ∎

So A₁ differs from B intrinsically: A₁ is part of A and B is not. The two classes can even be named without labels, by their sizes (2 and 1). This is the first intrinsic binary distinction.

## Proposition 4 (strings are readings)

Let F come from finitely many such splits, and let T be the rooted tree whose nodes are the members of F together with X, ordered by inclusion. Then Aut(X,F) induces exactly the group Aut(T) of rooted-tree automorphisms on T. In particular, swapping the two children of any internal node is a symmetry.

*Proof.* A permutation preserving F preserves inclusion, so it induces a tree automorphism. Conversely, let τ ∈ Aut(T). Choose, for each leaf ℓ, a bijection ℓ → τ(ℓ), possible since all blocks are equinumerous with X. Their union π permutes X, and each node is the union of the leaves below it, so π induces τ. ∎

A *reading* is a choice of order on every sibling pair. It assigns each leaf its path word in {0,1}\*, with each symbol naming only which branch was taken. Two readings differ by sibling swaps, which are symmetries by the proposition, so no path word is invariant. The intrinsic content of a nested split is the isomorphism class of the unordered tree. With n leaves, these classes are counted by the Wedderburn–Etherington number, which is smaller than the Catalan number C\_{n−1} of planar trees. The surplus is exactly the sibling-order gauge.

## Remarks

1. **Nothing and everything.** The equation X ≅ X ⊔ X is solved by exactly two kinds of sets: ∅ and the infinite sets (κ = 2κ iff κ = 0 or κ is infinite). In both cases the number of parts is two, and that number belongs to the splitting operation, not to X. For ∅ the two parts coincide, so no distinction results. For infinite X they are distinct subsets, and the propositions apply.&#32;
2. **Scope.** Binary information is obtained as a reading of a tree. Numerals, arithmetic and computation from binary strings are standard and not repeated.