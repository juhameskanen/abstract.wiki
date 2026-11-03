## General Relativity

**Lorentzian metric**

Spacetime with signature -,+,+,+.  GR doesn't derive the signature. It's an input, inherited from special relativity and experiment (Maxwell's equations, Michelson-Morley, and so on). 

- A Lorentzian metric has light cones, so it defines causality: which events can influence which, and a distinction between time and space.
- The field equations become hyperbolic. They have a well-posed initial value problem and finite propagation speed. Give data on a spatial slice and the future is determined.
- A Euclidean metric would give elliptic equations. There is no "evolution," no causal structure, and boundary conditions determine everything at once. It's a different kind of theory, closer to statics.

Euclidean GR is still very useful as a calculational tool: See Wick rotation, the Gibbons-Hawking path integral, black hole thermodynamics, and the Hartle-Hawking no-boundary proposal. 


**Bianchi identity**

Needed to make the Einstein tensor divergence-free. 


**Divergence-free**

Measures how much of something is flowing out of (or into) a tiny region around a point, so zero divergence means nothing is being created or destroyed there.

Picture water flowing. The divergence of the velocity field is positive at a source (a tap spraying water out), negative at a sink (a drain), and zero where water just passes through. For an incompressible fluid, ∇·v = 0 everywhere: whatever flows into a region flows out again.


**Conservation laws**

Divergence-free equations express conservation. Charge conservation is written ∂ρ/∂t + ∇·J = 0, meaning that charge density can only change in a region if current flows across its boundary. Charge doesn't appear from nowhere.

For a tensor like T_μν, the divergence is the covariant derivative contracted on one index, ∇^μ T_μν = 0. The covariant derivative is the version of the ordinary derivative that works on a curved spacetime. In flat spacetime this reduces to ∂^μ T_μν = 0, which contains two statements:

- The ν = 0 component says energy is conserved: energy density changes only through energy flux.
- The ν = i components say momentum is conserved the same way.

In curved spacetime it's subtler. Energy-momentum of matter alone can be exchanged with the gravitational field, so ∇^μ T_μν = 0 is a local statement that doesn't always add up to a global conserved total energy.

The equation G_μν = 8πG T_μν says the two sides must be the same kind of object. Since T_μν is divergence-free (matter obeys local energy-momentum conservation), the left side must be divergence-free too. The Einstein tensor G_μν has this property automatically, as a geometric identity (the contracted Bianchi identity), true for *any* metric. That is why one can't just pick a random curvature combination.
