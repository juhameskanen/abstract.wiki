# Emergence of the Schrödinger Equation

The Schrödinger equation is not an input. It is the shortest description of how the modes of the observer's wavefunction advance from frame to frame.

**What follows from what**

- The *structure* of the equation (linear, first order in time, norm-preserving, complex $\psi$) follows from the spectral codec alone (Sections 1 and 2).
- The *quadratic dispersion*, the de Broglie relation and Galilean covariance follow from four assumptions about observers (Sections 3 and 4).
- Still open: the potential $V$ from multi-observer cost, and the origin of the mass $m$ (Sections 5 and 6).

Units: $\hbar=1$. $m$ is the curvature of the dispersion relation, defined in Section 3.


## 0. Setting and assumptions

The observer's movie is a function $\Psi(x,t)$ on space $x\in\mathbb{R}^d$. The frame label $t$ is the emergent time: the ordering of the walk. Frame $t$ is $\psi_t=\Psi(\cdot,t)$.

**A1. Spectral codec.**

$$
\Psi(x,t)=\sum_{j=1}^{N} a_j\,e^{i(k_j\cdot x-\omega_j t)},
\qquad
\mathcal{C}_{\mathrm{spec}}(\Psi)=\sum_{j=1}^{N}c_j,
\qquad c_j\ge c_0>0 .
$$

Each term $(a_j,k_j,\omega_j)$ costs at least $c_0$ bits, so the description length is dominated by the number of terms.

**A2. Frame constraint.** Every frame is normalised, $\int|\psi_t|^2\,dx=1$ (Born sampling needs a fixed total probability), and $G(\psi_t)$ yields the observer (the disk).

**A3. Persistence.** The observer can stay put. A description exists in which the disk is at rest, and the wavenumber of rest is $k=0$.

**A4. Isotropy.** The codec has no preferred spatial direction.

**A5. Smoothness.** The frequency assigned to wavenumber $k$ is a smooth function near $k=0$.

**A6. Low-$k$ dominance.** High-$k$ modes are expensive, so the measure suppresses them exponentially. The typical walk is carried by $|k|\ll k_*$, where $k_*$ is the scale at which higher-order corrections become important.

A1 and A2 define the codec. A3 to A6 are properties of observer-containing structures.


## 1. Modes rotate: first-order, unitary evolution

Decompose a frame into spatial modes:

$$
\psi_t(x)=\sum_k \hat a_k(t)\,e^{ik\cdot x}.
$$

**Lemma 1.** In the shortest code, each spatial mode $k$ carries exactly one temporal term:

$$
\hat a_k(t)=a_k\,e^{-i\omega(k)t}.
$$

*Argument.* Any $\hat a_k(t)$ that is not a single exponential needs at least two terms at the same $k$, costing $\ge 2c_0$ instead of $c_0$. A deviation is allowed only where A2 forces it, and each extra term is suppressed by a factor $2^{-c_0}$ in the weight $W(O)$. The typical walk therefore uses one term per mode, and $\omega$ is a function of $k$.

Three consequences:

1. **Unitarity.** The norm is $\sum_k|a_k|^2e^{2\,\mathrm{Im}\,\omega(k)\,t}$. By A2 it is constant for arbitrary $a_k$, so $\mathrm{Im}\,\omega=0$. By Parseval, $\int|\psi_t|^2dx=\sum_k|a_k|^2$ is conserved.

2. **Complex $\psi$ is the cheap code.** A real field needs both signs of the exponent for every $k$, since
   $\cos(k\cdot x-\omega t)=\tfrac12\big(e^{i(k\cdot x-\omega t)}+e^{-i(k\cdot x-\omega t)}\big)$. That is twice the terms. A complex field needs one.

3. **The evolution equation.** Differentiating the mode sum gives

$$
i\,\partial_t\psi(x,t)=\sum_k\omega(k)\,a_k\,e^{i(k\cdot x-\omega(k)t)}=\hat\omega\,\psi,
\qquad
\hat\omega:=\omega(-i\nabla).
$$

This is linear, first order in $t$, and norm-preserving because $\omega$ is real. It has Schrödinger form with $\hat H=\hat\omega$. All that remains is the function $\omega(k)$.


## 2. A law of frequencies is a compression

Listing an independent frequency for each of $M$ modes costs about $M\,b_\omega$ bits, where $b_\omega$ is the precision per frequency. A law $\omega(k)=f(k;\theta)$ with few parameters replaces those $M$ numbers by $|\theta|$ parameters. The saving is about

$$
M\,b_\omega-|\theta|\,b_\theta .
$$

This is the "law (short $\psi$)" step of the weight. The frequency column is compressed by the shortest law compatible with A3 to A6.


## 3. Which law: the dispersion

**(a) Isotropy (A4).** $\omega(k)=\Omega(|k|)$.

**(b) Persistence (A3).** A packet built from modes near $\bar k$ moves with group velocity $\nabla_k\omega(\bar k)$. A disk at rest needs $\nabla_k\omega(0)=0$. A cone $\Omega=c|k|$ has $|\nabla\omega|=c$ for all $k\neq0$, so no packet can sit still. The cone is the massless branch, and it is excluded for observers that can stay put.

**(c) Smoothness (A5).** Expand around $k=0$. The linear term vanishes by (b), and isotropy fixes the Hessian:

$$
\partial_i\partial_j\omega(0)=\frac{\delta_{ij}}{m}
\quad\Longrightarrow\quad
\omega(k)=\omega_0+\frac{|k|^2}{2m}+O(|k|^4).
$$

This defines $m$: it is the curvature of the dispersion at rest.

**(d) Low-$k$ dominance (A6).** The neglected terms are of relative size $(k/k_*)^2$, and the measure suppresses the modes where they matter.

**(e) Global phase.** $\Psi\to e^{i\omega_0 t}\Psi$ changes neither $|\Psi|^2$ nor $G(D)$, so $\omega_0$ drops out.


## 4. Result

$$
\boxed{\,i\,\partial_t\psi=-\frac{1}{2m}\nabla^2\psi\,}
$$

Two byproducts that were not put in by hand:

- **de Broglie relation.** A packet around $\bar k$ has $v_g=\nabla\omega(\bar k)=\bar k/m$. The wavenumber is therefore the momentum, $p=m\,v_g=\bar k$.
- **Galilean covariance.** If $\psi(x,t)$ is a solution, so is
  $$\psi'(x,t)=e^{\,i\left(m\,v\cdot x-\frac12 m v^2t\right)}\,\psi(x-vt,\,t),$$
  as one checks by substitution: each mode $k\to k+mv$ and $\omega\to(k+mv)^2/2m$. A boost shifts every wavenumber by $mv$.


## 5. Interactions (open)

Suppose the cost landscape created by other observers' descriptions acts on a blob as a slowly varying phase rate $V(x)$, so that $\omega_0\to V(x)$. Then

$$
i\,\partial_t\psi=\Big(-\frac{1}{2m}\nabla^2+V(x)\Big)\psi,
\qquad
m\,\frac{d^2\langle x\rangle}{dt^2}=-\langle\nabla V\rangle .
$$

**Not derived here.** The open step is deriving $V$ from the overlap cost of two observers' descriptions. In the multi-observer simulations this shows up as gravity, interference and rebound, where interleaving two movies explodes the description length.


## 6. What is $m$? (conjecture)

In Section 3, $m$ is the single free parameter. The hypothesis is that it counts modes.

Define the inertia of a blob as the description-length cost $\Delta L(\delta v)$ of deflecting it by $\delta v$ at time $t_0$.

- **Mode-count conjecture.** If the code cannot share one velocity across modes, the deflection switches $M$ modes off and $M$ new modes on, each with extra temporal bandwidth. Then $\Delta L\propto M$, so $m\propto M$. Mass is a sum over modes, hence additive, and a bound pair is lighter than its parts by the compression it shares.
- **Heuristic for $\delta v^2$.** The information distance between the pre- and post-deflection frames is
  $$-\ln|\langle\psi|e^{\,i\,m\,\delta v\cdot x}|\psi\rangle|^2\approx m^2\,\delta v^{T}\,\Sigma\,\delta v,$$
  where $\Sigma$ is the position covariance of the blob. This is quadratic in $\delta v$, which is the kinetic-energy form.

**Objection.** If the shortest code can share a single velocity parameter across all modes, deflection costs $O(1)$ and $m$ does not scale with $M$.

**Test.** Deflect blobs with $M=1,2,4,8,\dots$ modes by different $\delta v$ and measure $\Delta L$. $\Delta L\propto M$ and $\Delta L\propto\delta v^2$ together would identify the dispersion curvature $m$ with inertial mass.


## 7. Relativistic remark

If the relativistic dispersion $\omega(k)=\sqrt{k^2+m^2}$ is derived (Paper VII), Section 1 gives $i\,\partial_t\psi=\sqrt{m^2-\nabla^2}\,\psi$. Its small-$k$ branch is

$$
\omega\approx m+\frac{k^2}{2m},
$$

which returns Section 4 after dropping the rest-energy phase.


## Status

| Step | Status |
|---|---|
| Linear, first order in $t$, unitary | Derived from A1 and A2 (Lemma 1) |
| Complex $\psi$ | Derived (cheaper than a real field) |
| Frequencies obey a law | Compression argument (bit counting) |
| Quadratic dispersion | Derived from A3 to A6 |
| de Broglie relation, Galilean covariance | Derived from the quadratic dispersion |
| Potential $V$ from multi-observer cost | Open |
| Value and origin of $m$ | Open (mode-count conjecture, testable) |