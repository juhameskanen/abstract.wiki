## Ehrenfest process

**Setup.** At each discrete tick, pick one of $n$ bits uniformly and flip it. Let $m$ = number of 1-bits, $p=m/n$. In one tick, $E[\Delta m] = \frac{n-m}{n} - \frac{m}{n} = 1-2p$ (probability of hitting a 0-bit minus probability of hitting a 1-bit). In the continuum limit this gives:

$$
\frac{dm}{dt} = 1 - \frac{2m}{n} \quad\Longrightarrow\quad \frac{dp}{dt} = \frac{1-2p}{n}
$$

where $t$ here is tick count (bit-flip count — what you called "bit-flip time"). 
Solving with $p(0)=0$:

$$
p(t) = \frac{1}{2}\left(1-e^{-2t/n}\right)
$$

This is where the $n$-dependence lives. In flip-count time $t$, the relaxation timescale is $O(n)$ ticks —  system relaxes after about $n/2$ flips. 

Time (bit-flip space) can be rescaled by $n$ to get scale independent universal curve shape that does not depend $n$. 

$$
p(\tau) = \frac{1}{2}\left(1-e^{-2\tau}\right), \qquad \tau \in [0,\infty)
$$

This has no $n$ in it, meaning the curve is universal. And the entropy (Shannon, per-bit fraction of max):

$$
\frac{S(\tau)}{n} = H_2\big(p(\tau)\big), \qquad H_2(p) = -p\log_2 p - (1-p)\log_2(1-p)
$$

So the closed form:

$$
p(\tau) = \frac{1}{2}\left(1-e^{-2\tau}\right), \qquad \tau = \frac{\text{flip count}}{n}
$$

Turning this into a properly bounded $[0,1]$ time variable allows us to map it to any time scale. 
$\tau$ itself is unbounded ($\tau\in[0,\infty)$, asymptotic approach to equilibrium, never exactly reaching it at finite $\tau$). But there's a natural change of variable that *is* exactly bounded on $[0,1)$ without needing an arbitrary cutoff:

$$
x(\tau) = 1-e^{-2\tau} \in [0,1), \qquad \tau = -\tfrac{1}{2}\ln(1-x)
$$

Since $p=x/2$, the entropy becomes a clean function of $x$ directly:

$$
\boxed{\frac{S(x)}{n} = H_2\!\left(\frac{x}{2}\right)}, \qquad H_2(q) = -q\log_2 q-(1-q)\log_2(1-q)
$$

That's the universal curve, and it's what we plug physical time into once we know how $t_{phys}$ relates to $x$ (or to $\tau$).

## Emergence of patterns

<html><head></head><body><h1>Structure/Pattern Emergence Curves in the Ehrenfest Bit-Flip Model</h1>
<p><em>Builds on: <a>Universal Entropy Saturation Curve</a></em></p>
<h2>Setup</h2>
<p>For an n-bit string relaxing under the symmetric single-bit Ehrenfest
process (start all-zero, flip a uniformly random bit each tick), each
bit is independently 1 with probability:</p>
<pre><code>p(τ) = 0.5 * (1 - exp(-2τ)),   τ = flip_count / n
</code></pre>
<p>For a fixed bit-pattern of length L with <code>a</code> ones and <code>b</code> zeros
(<code>a + b = L</code>), the probability of that exact pattern occurring at a
random position is, in the independent-bit continuum limit:</p>
<pre><code>P(pattern | τ) = p(τ)^a * (1 - p(τ))^b
</code></pre>
<h2>Result 1 — Zero/one-start complementation symmetry (exact)</h2>
<p>Starting from all-ones gives <code>q(τ) = 1 - p(τ)</code>. Because the product
formula is symmetric under <code>p → 1-p</code> combined with bit-complementing
the pattern:</p>
<pre><code>P_zero-start(X | τ) = P_one-start(complement(X) | τ)      exactly, all τ
</code></pre>
<p>e.g. "001" from an all-zero start is identical to "110" from an all-ones start.</p>
<h2>Result 2 — Arrangement doesn't matter, only composition does</h2>
<p>Since the formula depends only on counts (<code>a</code>, <code>b</code>), not order, every
permutation of a given composition produces an identical curve at
every τ, not just asymptotically. E.g. "010", "001", "100" (a=1, b=2)
are one curve; "110", "101", "011" (a=2, b=1) are a different curve —
but all six converge to the same equilibrium value <code>(0.5)^L</code>, since
composition-dependence cancels exactly at <code>p=0.5</code>.</p>
<h2>Result 3 — There is no single universal shape; there are exactly three</h2>
<p>On the reachable domain <code>p in [0, 0.5]</code>, classified purely by the sign
of <code>a - b</code>:</p>

Composition | Shape | Closed form behavior
-- | -- | --
a > b | monotonic rise, no peak | peak would sit at p* = a/(a+b) > 0.5, unreachable
a = b | monotonic rise, flattens at boundary | peak exactly at p* = 0.5, the edge
a < b | rises, peaks, then declines to plateau | genuine interior hump ("lognormal-like")


<p>Only the <code>a &lt; b</code> case produces the hump shape. This corrects an
earlier working assumption that the hump was universal — it was only
ever tested on filters that happened to have more required-zero
positions than required-one positions.</p>
<h2>Result 4 — Peak location, amplitude, and decay rate (for the a &lt; b case)</h2>
<pre><code>p*   = a / (a+b)
tau* = -0.5 * ln(1 - 2*p*)
peak/plateau ratio = 2^( L * (1 - H2(p*)) )        [grows exponentially with L]
</code></pre>
<p>where <code>H2(q) = -q*log2(q) - (1-q)*log2(1-q)</code>.</p>
<p>Tail decay rate (large tau): pattern deviation from its plateau decays
as <code>exp(-2*tau)</code> for asymmetric patterns (<code>a != b</code>) — half the exponent
of entropy's own approach to its max (<code>exp(-4*tau)</code>), because entropy
sits at a flat maximum at p=1/2 (quadratic sensitivity) while a
generic pattern's count function does not (linear sensitivity).
Symmetric patterns (<code>a=b</code>) decay at the same rate as entropy,
<code>exp(-4*tau)</code>.</p>
<h2>Conclusion</h2>
<p>The model does not produce an arbitrary or unpredictable range of
curves. It produces exactly one of three classes, fully determined in
advance by a filter's own bit-composition (<code>a</code> vs <code>b</code>) — no simulation
required to know which shape a given filter will produce. Any apparent
"universal lognormal" result should be checked against this
classification before being treated as a general property of the
model.</p>
<h2>Verification</h2>
<p>See <code>ehrenfest_entropy.py</code> — <code>pattern_probability()</code> implements the
closed form above; <code>simulate_ehrenfest()</code> confirms it against direct
stochastic simulation.</p></body></html>

<img width="1350" height="825" alt="entropy_curve" src="https://github.com/user-attachments/assets/6bea0de3-eacc-48d8-9984-2b79797211c7" />
<img width="1350" height="825" alt="entropy_curve_1" src="https://github.com/user-attachments/assets/fee08ea2-20b9-4782-be77-e946f9ff4977" />
<img width="1350" height="825" alt="entropy_curve_01" src="https://github.com/user-attachments/assets/43122e1d-b845-45f5-95d8-0003381b8d12" />


