## Abstract

In standard cosmology, the **Hubble constant ($H_0$)** describes how fast the physical distance between two objects stretches due to the expansion of metric space.

Let's introduce **Relational Hubble Constant ($H(t)$ Relational)** to measures the rate at which **new spatial tokens are injected into the background fabric pool relative to how many tokens are already active.**


### 1. Conceptual Framework: Metric vs. Network

* **Plain Hubble Constant:** Treats space as a continuous geometric fabric (a smooth manifold). When the universe expands, space isn't "moving out" into anything; rather, the coordinates themselves are stretching. Galaxies recede from each other because the metric ruler between them is expanding over time.
* **Relational Hubble Constant:** Space does not exist as a background container. Instead, spatial distance is an *emergent* property derived from the configuration of discrete, unconstrained information fragments (**Fabric Quanta / L0 tokens**). If there are more free tokens available to buffer between matter points, those matter points are calculated to be farther apart. Cosmic expansion is  the  emergence of new spatial vacuum elements.



### 2. The Math 

#### Plain Hubble Parameter

In standard Friedmann cosmology, the Hubble parameter is defined by the scale factor ($a$) of the universe:

$$
H(t) = \frac{\dot{a}(t)}{a(t)}
$$

Where $a(t)$ is the physical size scale, and $\dot{a}(t)$ is its time derivative (velocity of expansion). It relies on continuous differential calculus.

#### Relational Hubble Parameter

Python code's `compute_hubble` function:

```python
dact   = np.diff(act)       # Change in active L0 space tokens
dsteps = np.diff(steps)     # Change in real log cosmic time
H = (dact / dsteps) / act   # (ΔTokens / ΔTime) / Current_Tokens

```

Expressed as an equation:

$$
H_{\text{relational}}(t) = \frac{1}{N_{\text{L0}}(t)} \cdot \frac{\Delta N_{\text{L0}}}{\Delta t}
$$

Where $N_{\text{L0}}$ is the *discrete count* of active, unconstrained vacuum tokens. 
It measures the percentage growth of the network's nodal capacity per unit of time.



### 3. Structural Dynamics: The Information Brake

The most radical difference between the two is what drives changes in the expansion rate.

In standard physics, the expansion rate changes based on the balance of physical energy components: **Radiation** (which dilutes quickly), **Matter** (which dilutes more slowly), and **Dark Energy** (which stays constant, eventually causing accelerated expansion).

In our framework, the expansion profile is governed by a structural trade-off:

* **The Bound Matter Drain:** When the universe progresses into historical epochs where complex structures form—like Hadrons ($L1$), Atoms ($L2$), and Compounds ($L3$)—these entities must "withdraw" resolution from the background pool. They bind $L0$ tokens to sustain their internal informational configuration.
* **The Informational Brake:** When matter channels spike, they lock away tokens that would otherwise act as free space. This causes a sudden drop in $N_{\text{L0}}$, creating an immediate, calculable drag on $H(t)$ curve.

The metrics: $H(t)$ fluctuate dynamically not because of vacuum energy densities, but because information is moving back and forth between unextended vacuum states ($L0$) and localized structural matter phases ($L1$-$L3$).