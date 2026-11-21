# Information Without an External Reader

Summary: 

- Start with multiplicity \(n\), without an alphabet, positions, or interpretation.
- An observer necessarily introduces an observer/observed distinction.
- Indistinguishable marks make the sizes of collections the only available distinguishing property.
- The containment relation between collections of different sizes produces a total order.
- The ordered collection allows \(n-1\) ways of grouping (gaps).
- Each gap can acquire one of two roles: boundary or non-boundary.
- Consequently, binary representations emerge as readings of unary multiplicity.

*Binary structure can emerge from unary multiplicity without introducing a second primitive symbol.*

*Order, observation and binarity as internal structure of unary multiplicity*

*Observation: relational property of the observer–observed interface.  When both sides have identical internal structure, the interface is null: nothing can be distinguished across their boundary.*


## Abstract

There is an observer and nothing outside it. Because there is no external reader to determine things like reading order, information as is must be semantically silent. We ask what remains, and show that three things usually supplied by a reader can be obtained from inside: an order, a notion of observation, and the step from unary to binary. 

## 1. Established: 

- **P1.** Observer living in time exists as a static, timeless set of information.  
- **P2.** In static, timeless universe, nothing exists beyond the observer. Whatever the observer observes as universe is part of the observer.
- **P3.** The observer is therefore split into a part that observes and a part that is observed. Observation is the difference between the two parts.
- **P4.** All readings of the information coexist. Weight is carried by shortness of description of the observer. 


## 2. Bare information

Without an external reader, a bitstring is not even a string. Its order, its alphabet, the distinction between code and data, or any other semantics are all properties of a reading. What survives removal of every reading is only **multiplicity**: n marks that cannot be told apart, with no positions and no symbols.

This is why the foundation is taken to be unary. A unary collection contributes the least possible: a number n. Everything else must come from the structure that P3 forces on it.

## 3. Order from containment

P3 says the observer is split into parts, so the **part–whole relation** is available from the start. It is the one relation the premises already contain: the observed is part of the observer, and the observing part is part of the whole.

Take a collection of n identical marks. A sub-collection is fixed entirely by its size k, because the marks cannot be distinguished. Sub-collections are related by containment: the sub-collection of size j is contained in the one of size k exactly when j ≤ k. This gives a chain

0 < 1 < 2 < … < n

and it is **total** because identical marks leave no other way to form sub-collections. So a reading order does not have to be supplied by a reader. It is the containment order on sub-collections, and a mark has no position of its own, only the size of the nested collection that contains it.

**Orientation.** A chain has two directions. The split P3 breaks the symmetry: the observer part is the origin and the chain grows outward by adding marks of the observed part. Direction is the direction from observer to observed.

**Test against a wrong alternative.** The totality of the order is forced by indistinguishability. If the marks were distinguishable, containment would give only a partial order (a lattice of subsets). Total order is therefore a special property of the unary case, and any richer substrate would have to derive order differently.

## 4. Observation and blindness

A split at size k gives parts of sizes k and n − k. For bare marks the only thing that can differ between the parts is size, so:

- observation is **null** when the sizes are equal, k = n − k (matching states, the blind camera);
- observation is **null** when either part is empty, k = 0 or k = n (nothing observes, or nothing is observed);
- otherwise observation is non-null.

This is a predicate only. A quantitative measure of observation, such as |k − (n − k)|, would be an added formula. It also fails at the degenerate splits, where it is maximal although observation is null, so it cannot be used as it stands. 

Note that the equal split is two non-empty sets whose difference is empty. The empty-versus-empty case is a different situation.

## 5. From unary to binary

The order of section 3 gives n − 1 interior **gaps**, one between each size j and j + 1. A single split is one boundary placed in one gap.

The emergent observer is free to read the collection with a boundary in any subset of the gaps. Each gap is then either a boundary or not, which is the same self/other distinction that P3 uses, applied to the gap. That distinction has exactly two values. A reading is therefore a choice of boundary or non-boundary at each of n − 1 gaps. There are 2^(n−1) such readings, which correspond one-to-one with bitstrings of length n − 1, and equally with the ways of writing n as an ordered sum of parts.

Three consequences follow.

1. **The bit is a role, not a symbol.** It records whether a gap is a boundary. No second mark is introduced, and the "delimiter" exists only in the reading, as with two's complement, where the bits do not say how they are to be taken.
2. **Symbols appear as part sizes.** A reading cuts the collection into parts of different sizes, and parts of different sizes are distinguishable. Observation between parts of unequal size is non-null, so the blindness rule of section 4 carries over to the parts of a reading.
3. **A bitstring is not a substrate.** It is a reading of a unary collection, which is the claim that binary is convenient and not fundamental.

## 6. What coexists

By P4 every reading coexists, most carry no structure. Some contain an observer as pure data. Some contain it as a combination of code and data, where the "clock" is part of the description. Time is an emergent feature of such readings. Observation occurs only in readings that contain an observer, and this is a selection effect, not a mechanism. Nothing outside defines the space of readings, because it is simply all of them.

