# Properties of Bitstrings

## 1. Setup

Consider a bitstring of $n$ bits. It is all there is: there is no external reader, interpreter, or reference machine. The string can be arranged in

$$
2^n
$$

distinct ways. A bitstring carries no meaning of its own. Meaning enters only through an interpretation, and because nothing outside the string can supply one, any interpretation must be a relation between substructures of the same string.

## 2. The one unobservable relabelling: complement

Without an external reader, the symbols $0$ and $1$ are distinguishable only relative to each other. Flipping every bit therefore changes nothing intrinsic:

$$
s \;\sim\; \bar{s}.
$$

This is a global $\mathbb{Z}_2$ redundancy of the description (a gauge redundancy in the physicist's sense). Two consequences:

- For $n \ge 1$ a string is never equal to its own complement, so descriptions always come in pairs.
- An interpretation consisting of a string together with the reader encoded in it maps under complement to a pair that performs the same walk with the symbols renamed.

**Note on how far the symmetry goes.** Position order is *not* quotiented out. If every permutation of bit positions were also declared unobservable, two strings would be equivalent whenever they had the same Hamming weight (up to $k \leftrightarrow n-k$), and all structure, including compressibility, would disappear. Adjacency and ordering are information. How much symmetry to quotient by is a modelling choice, and the maximal quotient (the Hamming weight) is the Ehrenfest macrostate.

## 3. Splitting a bitstring

A *split* partitions the bit positions into two parts. Choosing a subset of positions (a mask) gives $2^n$ possible splits of a given string, and many more once the reading of each part is also specified. The same machinery covers two cases.

### 3.1 Code and data

One part is read as code and the other as data. The code acts on the data, producing a walk through state space. This is the structure of an ordinary computer, but nothing in the raw string privileges the particular split used by a given machine. The same bits admit many other code/data splits, and each is an equally intrinsic reading. All of them are inherent to the string. The "executable program" is only one reading among many.

### 3.2 Observer and observable

One part is designated the observer and the other the observable. 

## 4. Observer as a definition

An observer can be defined in any of the following ways, among others:

- a **bitmask**, a fixed pattern of bits that must be present;
- a **geometric shape** in a geometric space defined by some bitstring-to-geometry mapping;
- a **DNA-like structure**, a self-replicating pattern;
- any other **predicate** on the string.

Observer-ness is a property of the definition, and the rest follows once the definition is given. Different definitions $O$ give different, equally valid slices of the same substrate. All statements about observers are therefore conditional on $O$.

## 5. Observers and programs are equivalence classes

A single observer or program is not a single bit pattern. Two independent sources of multiplicity make it a class:

1. **Gauge redundancy of the description.** At minimum the global complement of section 2. The same walk is also realised by many strings differing in padding, dead code, encoding, or split point.
2. **Coarse-graining.** All strings that agree on the observer's defining bits are indistinguishable from the inside.

These two sources are logically separate and should not be conflated. Any weighting over strings must sum over the whole class. The factor of two from complement alone changes no ratio, but the larger multiplicity does.

## 6. Mathematics as a subset of the readings

A Turing machine is an implementation of an axiomatic system, and mathematics is (abstractly) an axiomatic system. Every Turing machine can be described by a bitstring. Therefore mathematics corresponds to a subset of the possible readings of a bitstring: those readings that implement a formal system, meaning axioms, inference rules, and a proof checker.

Three precisions:

- **Counting.** The number $2^n$ counts strings. The number of *readings* is larger, since it also counts the ways of specifying the reader (split points, machine models, encodings). The claim that mathematics is a small subset is a claim about readings, not about strings.
- **The criterion matters.** Under a very broad definition almost every program enumerates *some* set of strings and so defines a trivial formal system. Under a narrow one (consistent, non-trivial, expressive enough for arithmetic), the fraction is expected to be tiny. 
- **Halting is not the criterion.** The probability that a random program halts is Chaitin's constant $\Omega$, which is a specific uncomputable number strictly between 0 and 1 and depends on the reference machine. Halting is also not the same as being a formal system: a theorem-enumerating machine typically never halts. The subset of "working" or mathematical readings is not computable either, since deciding it would require solving the halting problem.

A formal system of complexity $n$ can determine only about $n$ bits of $\Omega$. Every mathematical reading is therefore bounded by its own complexity, with no external oracle to exceed it.

**Reference-machine independence.** By the invariance theorem, the choice of universal reference machine changes description lengths by at most an additive constant. The structure used here is therefore robust to the choice of reader, up to that constant.

## 7. Output: the probability of existence

Given an observer definition $O$, the quantity of interest is the probability of a walk $\gamma$ through configurations that contain $O$. The most probable such walk defines the probability of existence of $O$. The framework writes this as

$$
P(\gamma \mid O) \;=\; Z_O^{-1}\, e^{-C_O[\gamma]},
$$

where $C_O$ is a cost functional (a description-length measure) and $Z_O$ the normalisation.

**Status.** Two ingredients are inputs to this construction and remain to be specified on the pages that treat them:

- the **ordering** of configurations within a walk (for example, single-bit-flip Ehrenfest steps);
- the exact form of the **complexity measure** $C_O$.

## Summary

| Property | Statement |
|---|---|
| Configurations | $2^n$ strings, no external reader |
| Symmetry | Global complement, so descriptions come in pairs |
| Position order | Retained as information, not quotiented out |
| Splits | Choice of mask; code/data and observer/observable use the same machinery |
| Observer | Any definition (mask, geometric shape, DNA, predicate); not required to be conscious |
| Programs and observers | Equivalence classes (gauge redundancy plus coarse-graining) |
| Mathematics | The subset of readings implementing formal systems; not computable, bounded by its own complexity via $\Omega$ |
| Output | $P(\gamma \mid O)$ for the most probable walk containing $O$ |


---

[&uarr; Up](Home) | [&larr; Previous](Substrate-Independence) | [Next &rarr;](Self-Interpretive-Information-Principle)

*© 2024 The Abstract Universe Project. All rights reserved.*

