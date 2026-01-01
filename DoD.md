## Definition of Done (DoD)

This document defines the criteria under which work in this repository is considered **complete, reviewable, and suitable for promotion** between stages (journal → wiki → paper).

“Done” does **not** mean “true” or “final.”  
It means **audit-ready**: a competent, skeptical reader can independently evaluate the work without relying on private context or informal explanation.


## 1. Global Principles

1. **Explicitness**  
   All claims, assumptions, and definitions are stated explicitly.

2. **Reproducibility**  
   A reader can, in principle, reconstruct the reasoning, simulation, or result.

3. **Bounded Scope**  
   The domain of validity and known limitations are stated.

4. **Non-Speculation**  
   Speculative content is either removed or clearly quarantined and labeled.

5. **Traceability**  
   Claims can be traced to definitions, lemmas, simulations, or prior work.


## 2. Universal Completion Checklist

1. Are all claims stated clearly and unambiguously?
2. Are all assumptions explicitly listed?
3. Are all technical terms and symbols defined?
4. Are all nontrivial inferences justified or cited?
5. Is the scope of applicability stated?
6. Are limitations or failure modes acknowledged?
7. Could a critical reader reproduce or audit this without asking questions?
8. Would I defend this content *in writing* to a hostile reviewer?


## 3. Wiki Page

Wiki page represents the **current best understanding** of the project.

### Required
- Stable definitions and notation
- Clear separation of:
  - assumptions
  - derived results
  - supporting simulations
- No chronological narrative
- No abandoned or speculative ideas
- Links to:
  - journal entries
  - papers
  - canonical simulations

### Explicitly Required Sections
- **Statement of Claims**
- **Assumptions**
- **Results / Derivations**
- **Limitations**
- **Related Work (minimal but precise)**

### Prohibited Content
- Raw derivations
- Half-tested ideas
- Personal notes or uncertainty notations
- “Future work” beyond clearly stated open problems

### Done When
- The page could be read standalone by a domain expert
- Every claim is defensible as “what is currently believed to be true”
- Removing the author does not reduce interpretability


## 4. Simulations 

Simulations are **evidence**, not proof.

### Required
- Clear statement of what the simulation demonstrates (and does not)
- Mapping between abstract theory and implementation
- Parameters and initial conditions
- Entropy / metric definitions used
- Determinism or randomness control (seeded where applicable)
- Reproducible execution instructions

### Required Disclosures
- Numerical limitations
- Resolution or discretization artifacts
- Known failure modes

### Done When
- A reader can reproduce the qualitative result
- The simulation’s evidentiary role is narrowly stated
- No theoretical claim depends solely on simulation output


## 5. Papers 

Papers are externally exposed artifacts.

### Required
- Formal structure (abstract, introduction, results, discussion, conclusion, supplementary material )
- Clear distinction between:
  - theorem
  - lemma
  - empirical observation
  - interpretation
- Explicit mapping to simulations (if used)
- Conservative tone; no rhetorical inflation
- Falsifiability statements

### Mandatory Section
- **Limitations and Open Problems**

### Done When
- The paper can be sent to peer review without caveats
- No claim relies on material not present or cited
- The contribution can be summarized in one precise paragraph


## 6. Promotion Rules

Work may be promoted only if:

- **Journal → Wiki**
  - Claims have stabilized
  - Definitions are fixed
  - Dead ends are removed

- **Wiki → Paper**
  - Results are defensible under hostile review
  - Supporting evidence is complete
  - Scope and limits are explicit

Promotion is **irreversible** without explicit revision.


## 7. Final Standard

An artifact is done when its weakest point is *visible*, not hidden.

If a flaw exists, it must be stated.  
If a gap exists, it must be marked.  
If an assumption exists, it must be named.


---

[⬆ Up](#) | [⬅ Previous](Philosophical-Grounding) | [Next ➡](#)

*© 2025 The The Abstract Universe Project. All rights reserved.*