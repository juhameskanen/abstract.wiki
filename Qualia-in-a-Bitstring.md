# Observer as Bitstring Properties

Let $O$ be the observer mask and $M$ the mask of the bits that implement mathematics (a formal-system reading). 

These are independent splits of the same configuration. Unless one is nested inside the other, the observer contains both mathematical and non-mathematical bits: $O \cap M \neq \emptyset$ and $O \setminus M \neq \emptyset$. For an observer of non-trivial size and a mathematical fraction $f$ of the positions, the probability of avoiding $M$ entirely is of order $(1-f)^{|O|}$, which is negligible. A typical observer is therefore a mixture of mathematics and non-mathematics, so mathematics applies to it but does not exhaust it.


## Self-reference and the limits of internal reasoning

If there is no external mathematics, then the statement that $n$ bits can be arranged in $2^n$ ways must be an internal reading: a substructure of the string that carries $n$ (self-reference of the quine type, by Kleene's recursion theorem) and derives $2^n$ by arithmetic. No superset is required for this.

What such a substructure cannot do is also fixed by its own size $m$:

- It cannot establish that its reading is complete and closed ("nothing exists outside the string"). This is a primitive of the framework, not a theorem (compare Tarski's undefinability theorem and Gödel's second theorem).
- It cannot prove that the string is incompressible. The algorithmic information $K(s)$ is uncomputable, and a system of complexity $m$ cannot prove a lower bound $K(s) > m + c$ (Chaitin).
- It can model the whole string faithfully only if the string is compressible to about $m$ bits.

Because the string is finite, these are Gödel-Chaitin-type limits in their resource-bounded form, not the original incompleteness theorems for infinite systems.