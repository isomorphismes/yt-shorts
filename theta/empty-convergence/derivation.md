# Why the unregularized theta integral converges nowhere

## Source and verification boundary

This episode follows Richard E. Borcherds, lecture 8,
[“Modular forms: Theta functions”](https://www.youtube.com/watch?v=9xQd9Ab8iNg):
[12:41–15:18](https://www.youtube.com/watch?v=9xQd9Ab8iNg&t=761s) supplies
the endpoint question; [15:18–17:57](https://www.youtube.com/watch?v=9xQd9Ab8iNg&t=918s)
supplies the subsequent endpoint-subtraction discussion.

The source-grounded [notes at the episode's base commit](https://github.com/isomorphismes/yt-shorts/blob/4c4bd909e234a98378a67066a64f8e30b71fae07/theta/notes.md)
were inspected, including their corrected distinction between the full theta
sum and its zero-mode-subtracted integral. The equations below were derived
independently from the theta series and its inversion identity.

The lecture's board and audio were **not freshly inspected** during this
implementation. The YouTube page loaded, but playback remained on its title
thumbnail and the transcript request returned HTTP 429; the separate transcript
service required an API key. Consequently the passage timings and description
of the lecturer's argument are inherited from the pinned notes. The detailed
regularization formula below is the editor's explicit derivation, not a claim
about a newly verified transcription of the board.

## Definitions and the original integral

For real `x > 0`, write

$$
\Theta(x)=\theta(ix)=\sum_{n\in\mathbb Z}e^{-\pi n^2x}
 =1+2\sum_{n=1}^{\infty}e^{-\pi n^2x},\qquad
\Theta(x)=x^{-1/2}\Theta(1/x).
$$

The `1` is the `n = 0` term. Let `s` be complex and put
`sigma = Re(s)`. The formal expression examined by this Short is

$$
I(s)=\frac12\int_0^\infty\Theta(x)x^{s/2-1}\,dx.
$$

Here powers of positive `x` use its real logarithm. Ordinary improper
convergence requires the two integrals split at `x = 1` to converge
separately. No coupled cutoff or principal-value prescription is being used.

At infinity the series gives

$$
\Theta(x)=1+O(e^{-\pi x}),\qquad
\Theta(x)x^{s/2-1}\sim x^{s/2-1}.
$$

Thus the infinity end converges exactly when `sigma < 0`.
At zero the inversion identity gives

$$
\Theta(x)=x^{-1/2}\bigl(1+O(e^{-\pi/x})\bigr),\qquad
\Theta(x)x^{s/2-1}\sim x^{(s-3)/2}.
$$

Thus the zero end converges exactly when `sigma > 1`.
The errors in these two power-law comparisons are integrable at the
corresponding endpoint for every fixed `s`.

| Endpoint | Leading integrand, apart from the constant half | Convergence condition |
| --- | --- | --- |
| `x → ∞` | `x^(s/2 − 1)` | `Re(s) < 0` |
| `x → 0` | `x^((s − 3)/2)` | `Re(s) > 1` |

Both inequalities are strict. At `s = 0` the infinity integral has a
logarithmic divergence, as does the zero integral at `s = 1`.
Adding a nonzero imaginary part on either boundary does not rescue ordinary
convergence: the leading primitive contains `R^(i Im(s)/2)` or
`epsilon^(i Im(s)/2)`, respectively, which has no limit. Equivalently,
substitution `u = log(x)` leaves a constant-amplitude oscillation over an
unbounded interval. Therefore conditional convergence does not add either
boundary line.

Since `(-∞, 0) ∩ (1, ∞)` is empty, `I(s)` has **no convergence region**.

## Removing the zero mode changes the integral

The different expression

$$
J(s)=\frac12\int_0^\infty\bigl(\Theta(x)-1\bigr)x^{s/2-1}\,dx
$$

has exponential decay at infinity for every `s`. At zero it still has leading
behavior `x^(-1/2)`, so its ordinary convergence domain is exactly
`Re(s) > 1`. In that half-plane, absolute convergence permits termwise
integration and pairing of `n` with `−n`:

$$
\int_0^\infty e^{-\pi n^2x}x^{s/2-1}\,dx
 =\pi^{-s/2}\Gamma(s/2)|n|^{-s}\quad(n\ne0;\ \Re(s)>0),
$$

$$
J(s)=\pi^{-s/2}\Gamma(s/2)\sum_{n=1}^\infty n^{-s}
 =\pi^{-s/2}\Gamma(s/2)\zeta(s)=\zeta^*(s),\qquad \Re(s)>1.
$$

The absolute value matters for negative indices. The paired factor of two
cancels the initial half. This identity does not assign an ordinary value to
the divergent full-theta integral `I(s)`.

## Endpoint regularization and continuation

Split at `1`, subtract the corresponding asymptote at each end, and continue
the removed power integrals separately. This defines

$$
\begin{aligned}
R(s)={}&\frac12\int_0^1\bigl(\Theta(x)-x^{-1/2}\bigr)x^{s/2-1}\,dx\\
 &+\frac12\int_1^\infty\bigl(\Theta(x)-1\bigr)x^{s/2-1}\,dx
 +\frac1{s-1}-\frac1s.
\end{aligned}
$$

Both remainder integrals are entire functions of `s`: their exponential
decay dominates every power, uniformly on compact sets of `s`. The rational
terms come from

$$
\frac12\int_0^1x^{(s-3)/2}\,dx=\frac1{s-1}\quad(\Re(s)>1),
\qquad
\frac12\int_1^\infty x^{s/2-1}\,dx=-\frac1s\quad(\Re(s)<0),
$$

followed by meromorphic continuation of each term. Their original domains
have no overlap; this step is a regularization prescription.
It gives simple poles at `s = 0` and `s = 1`, with residues `−1` and `+1`.

For `Re(s) > 1`, the identity
`(1/2) ∫₀¹ x^(s/2−1) dx = 1/s` proves `R(s) = J(s)`.
Thus `R` agrees with the convergent zero-mode-subtracted integral on an open
half-plane and is the meromorphic continuation of the completed zeta
function. The nowhere-convergent `I` itself supplies no analytic germ to
continue. The convergent remainders should not be described as making `I`
an ordinary convergent integral, nor do they remove the two poles of `R`.

Using inversion in the first remainder gives the equivalent symmetric form

$$
R(s)=-\frac1s-\frac1{1-s}
 +\frac12\int_1^\infty\bigl(\Theta(x)-1\bigr)
 \left(x^{s/2-1}+x^{(1-s)/2-1}\right)\,dx,
$$

which also displays `R(s) = R(1−s)`.

## What the picture measures

The curve in this Short is **`Theta(x)` itself on log-log axes**. Its two
asymptotes have slopes `0` and `−1/2` in those coordinates. The picture is
not an area plot of the Mellin integrand, and screen area is not an integral.
The convergence calculation uses the weighted powers written above.

If a later animation shows integrals against `u = log(x)`, its integrand must
include the Jacobian: `dx = x du`, so it becomes
`(1/2) Theta(exp(u)) exp(s u/2)`. Omitting that factor would change the
thresholds. The horizontal convergence bands represent `Re(s)` and must have
open ends at `0` and `1`, with no shared shaded interval.
