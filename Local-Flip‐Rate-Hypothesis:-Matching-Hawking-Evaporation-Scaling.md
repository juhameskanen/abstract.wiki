# Local Flip-Rate Hypothesis: Matching Hawking Evaporation Scaling

*Builds on: [Universal Entropy Saturation Curve](./entropy-curve.md),
[Structure/Pattern Emergence Curves](./structure-emergence-curves.md)*

## Motivation

Under the naive assumption "one flip = one Planck tick, uniformly,"
the model's characteristic timescale for a black hole is:

```
T_model = n * t_P,   where n = S_BH (Bekenstein-Hawking entropy, in bits)
```

Since `n = S_BH ∝ R_s^2 ∝ M^2` (area law), this gives `T_model ∝ M^2`.

Real Hawking evaporation time scales as `M^3`:

```
t_evap = 5120 * pi * G^2 * M^3 / (hbar * c^4)
```

Checked numerically across solar-mass through the largest known
supermassive black holes, `T_model` disagreed with `t_evap` by 41 to
52 orders of magnitude, and — critically — the ratio `T_model/t_evap`
was **not constant across mass**: it scaled as `1/M`. This meant no
single conversion constant (no fixed "seconds per flip") could ever
fix the discrepancy — the mismatch was in the scaling *exponent*
(`M^2` vs `M^3`), not just the normalization.

## Hypothesis: flip rate is set by local temperature

"Each unit of mass has its own flipper" — tested in two forms:

1. **More parallel flippers for larger mass** (aggregate flip rate
   `∝ M`, i.e. faster overall progress for bigger objects). This
   gives `T_model ∝ n/M ∝ M^2/M = M`, which is a *worse* mismatch
   than the naive M^2 guess, not better.

2. **Flip rate set by the local thermal scale, i.e. `∝ T_H(M)`**,
   where `T_H(M) = hbar*c^3/(8*pi*G*M*k_B)` is the real Hawking
   temperature. Since `T_H ∝ 1/M`, this makes flip *duration*
   `∝ 1/T_H ∝ M` — bigger black holes have proportionally **slower**
   local flip-clocks, not faster ones. This is the version that works.

## Result

With duration-per-flip `= t_P * (T_Planck / T_H(M))`:

```
T_model(M) = n(M) * t_P * (T_Planck / T_H(M))
```

Since `n ∝ M^2` and `1/T_H ∝ M`, this gives `T_model ∝ M^3` —
matching Hawking's evaporation-time scaling exactly, for any mass.

**Numerical verification** (solar mass, Sgr A*, M87*, largest known
SMBH — a 10-order-of-magnitude range in M):

| Object | T_H (K) | T_model (yr) | t_evap (yr) | T_model / t_evap |
|---|---|---|---|---|
| Solar mass BH | 6.17e-08 | 5.94e+65 | 2.10e+67 | 0.02833 |
| Sgr A* | 1.43e-14 | 4.72e+85 | 1.67e+87 | 0.02833 |
| M87* | 9.49e-18 | 1.63e+95 | 5.76e+96 | 0.02833 |
| Largest known SMBH | 3.08e-18 | 4.75e+96 | 1.68e+98 | 0.02833 |

The ratio is **constant to the precision shown, across a 10-order-of-
magnitude mass range.** Not merely close — this is an exact algebraic
identity, not a numerical coincidence:

```
T_model / t_evap  =  pi / (160 * ln(2))  =  0.028327...
```

(Derived by substituting `n = pi*R_s^2/(l_P^2 * ln2)`,
`T_H = hbar*c^3/(8*pi*G*M*k_B)`, `T_Planck = sqrt(hbar*c^5/(G*k_B^2))`,
and Hawking's evaporation coefficient `5120*pi` directly into
`T_model/t_evap` and cancelling all mass-dependence algebraically.)

## Conclusion

- **Scaling is now exactly correct.** The `M^2` vs `M^3` exponent
  mismatch — which no constant could ever fix — is fully resolved by
  making flip rate a local quantity set by `T_H(M)`, rather than a
  single global constant.
- **What remains is a single, mass-independent normalization
  constant**, `160*ln(2)/pi ≈ 35.3`, not a structural error. This
  almost certainly traces back to the arbitrary choice of using
  `T_Planck` as the reference point for "duration = `t_P`" — a
  convention, not a physical claim — and should be revisited once a
  more principled reference scale is chosen.
- **Physical upshot:** flip rate is not uniform across the
  bitstring. It is a *local* quantity, set by the local thermal scale
  of that region. This is a materially different, and better-
  supported, model than "one global clock, one flip per tick
  everywhere," and should replace that assumption going forward.

## Open items

- Identify the correct physical reference scale that removes the
  `pi/(160*ln2)` factor, rather than treating it as a free constant.
- Check whether this same local-temperature flip-rate rule is
  consistent with the earlier entropy-derivative temperature result
  (`T = 1/(dS/dm)`, which diverges at saturation) — the two
  temperature-like quantities in play here (`T_H` from real GR/QFT,
  and the model's own internal `1/(dS/dm)`) have not yet been
  reconciled with each other.
- Test this hypothesis against a process *other* than evaporation
  (e.g. formation/collapse timescales) to check it isn't overfit to
  the one dataset it was derived against.

## Verification

Numerical check reproduced in `blackhole_info.py` /
`entropy_curve.py` (see repository) — computes `n`, `T_H`, `T_model`,
and `t_evap` for a list of black hole masses and confirms the
constant ratio above.


## Black Hole Masses
Bekenstein-Hawking gives $S_{BH} = A/4$ in Planck units, and for Schwarzschild $A=4\pi R^2$, so $S_{BH} = S_{bits} = \pi R^2/\ln 2$. 

Black-hole calibration</strong> (using $S_{BH}=A/4$, $A=4\pi R^2$, converted to bits):

Object | $n$ (bits)
-- | --
Solar-mass BH | $1.5\times10^{77}$
Sgr A* | $2.8\times10^{90}$
M87* | $6.4\times10^{96}$
Largest known SMBH | $6.1\times10^{97}$


The mapping: $R = \sqrt{n\ln2/\pi}$ (holographic: $R\propto\sqrt{n}$) — square-root, not linear, not exponential.

