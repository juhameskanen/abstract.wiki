# Properties of Bitstrings

## 1. Setup

Consider a bitstring of $n$ bits. It is all there is: there is no external reader, interpreter, or reference machine. There are

$$
2^n
$$

distinct strings. A bitstring carries no meaning of its own. Meaning enters only through an interpretation, and because nothing outside the string can supply one, any interpretation must be a relation between substructures of the same string.

Motivation. Take a simulation of a human (Alice) running on a computer, and optimise it until the last bit of code is gone, leaving pure data: the execution trace. If consciousness vanished at some code/data ratio, that ratio would have to be defined, and nothing in the computation depends on it. So the trace itself is Alice. The only "machine" is the reader that emerges inside the string, Alice herself, who experiences the trace as a walk through configurations, that is, as time and space.

## 2. The one unobservable relabelling: complement

Without an external reader, the symbols $0$ and $1$ are distinguishable only relative to each other. Flipping every bit therefore changes nothing intrinsic:

$$
s \sim \bar{s}.
$$

This is a global $\mathbb{Z}_2$ redundancy of the description. Consequences:

- For $n \ge 1$ a string is never equal to its own complement, so descriptions come in pairs and there are $2^{n-1}$ complement classes.
- An observer definition must be complement-closed (or be applied to the class $\{s, \bar{s}\}$). A fixed pattern such as 0110 is not itself complement-invariant, since its complement 1001 is a different pattern.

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
- any other predicate on the string.

Observer-ness belongs to the definition, and the rest follows once the definition is given. An observer is not required to be conscious. All statements about observers are conditional on $O$.

## 5. Observers and programs are equivalence classes

A single observer or program is not a single bit pattern. Two separate sources of multiplicity make it a class:

1. Redundancy of the description. The global complement of section 2, and the many strings that realise the same walk with different padding, dead code, encoding, or split point.
2. Coarse-graining. All strings that agree on the observer's defining bits are indistinguishable from the inside.

Any weighting over strings must sum over the whole class.

## 6. Mathematics as a subset of the readings

A Turing machine implements an axiomatic system, and every Turing machine can be described by a bitstring. Mathematics therefore corresponds to a subset of the possible readings of a bitstring: those that implement a formal system (axioms, inference rules, a proof checker).

- Counting. The number $2^n$ counts strings. The number of readings is larger, since it also counts the ways of specifying the reader (split points, machine models, encodings). "Mathematics is a small subset" is a claim about readings, not about strings.
- The criterion matters. Under a very broad definition almost every program enumerates some set of strings and so defines a trivial formal system. Under a narrow one (consistent, non-trivial, expressive enough for arithmetic), the fraction is expected to be small. This is an expectation, not a result.
- Halting is not the criterion. A theorem-enumerating machine typically never halts.
- Finite $n$. For a fixed finite $n$ every such question is decidable in principle, by exhaustion, and intractable in practice. Chaitin-type statements ($\Omega$, "a system of complexity $k$ determines about $k$ bits") concern unbounded program length and are not used here.

## 7. Output: the probability of existence

Given an observer definition $O$, let $N(O)$ be the number of strings that realise $O$, that is, the size of its equivalence class. The probability of existence of $O$ is

$$
P(O) = \frac{N(O)}{2^n}.
$$

Compression. Suppose a realisation of $O$ fixes $k$ bits. These can be the whole of $O$ as raw data, or a decoder plus compressed data (like raw raster versus MPEG). The remaining $n-k$ bits are free, so that realisation contributes

$$
2^{n-k} \times (\text{number of admissible placements})
$$

strings. A shorter fixed part gives a larger class, so compressed realisations dominate by counting alone. The decoder lives inside the string, so its cost is part of $k$ and no reference machine enters.

Overlaps. Different realisations of the same $O$ overlap as sets of strings. $N(O)$ is the size of their union, which lies between the largest single term and the sum of all terms. Using the dominant term is an approximation.

The walk. The history $O$ experiences is part of its structure, and the most probable walk is its dominant realisation, the one with the smallest $k$. The ordering of configurations is part of that realisation, so no separate ordering input is needed. Single-bit-flip (Ehrenfest) steps are one possible ordering, and the page does not assume they are exhaustive.

All observers. Every predicate $O$ has a $P(O)$, and none is privileged. Which observers are conscious and intelligent, and whether a human-like observer is the most probable among them, is not established here.

Assumptions

- Uniform counting over the $2^n$ strings.
- $O$ is an input: it is the only choice the construction takes.
- Realisations are compared through their fixed bits $k$, with overlaps handled as described above.

Summary

| Property | Statement |
| :--- | :--- |
| Length | $n$ bits |
| Configurations | $2^n$ strings, no external reader |
| Position permutations | $n!$ reorderings of bit positions (reading-order convention) |
| Configuration permutations | $(2^n)!$ reorderings of the set of configurations (reversible transition rules) |
| Transition functions | $(2^n)^{2^n}$ maps on configuration space, including irreversible ones |
| Symmetry | Global complement, so descriptions come in pairs ($2^{n-1}$ classes) |
| Position order | Retained as information, not quotiented out |
| Splits | Choice of mask; code/data and observer/observable use the same machinery |
| Observer | Any predicate on the string (complement-closed); not required to be conscious |
| Programs and observers | Equivalence classes (redundancy of description plus coarse-graining) |
| Mathematics | The subset of readings implementing formal systems |
| Output | $P(O) = N(O)/2^n$; compressed realisations dominate by counting |


---

[&uarr; Up](Home) | [&larr; Previous](Substrate-Independence) | [Next &rarr;](Self-Interpretive-Information-Principle)

*© 2024 The Abstract Universe Project. All rights reserved.*

