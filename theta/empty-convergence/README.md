# The theta integral with no convergence region

A 27-second vertical Short about the incompatible endpoint conditions in
Richard Borcherds's [lecture 8, 12:41–15:18](https://www.youtube.com/watch?v=9xQd9Ab8iNg&t=761s).

The full theta sum has a constant term at infinity and an inverse-square-root
asymptote at zero. Their Mellin convergence ranges point in opposite directions
and have no intersection. The final card distinguishes this original integral
from the zero-mode-subtracted integral and the endpoint-regularized value.

## Preview and source

- [Rendered review MP4](theta-empty-convergence-preview.mp4): 540×960, 15 fps,
  27 seconds, silent H.264/YUV420p.
- [Scene](scene.pi): fully typed Ithon, using the same SVG/FFmpeg rendering
  path, dark canvas, fonts, and Wegert HCL palette as the Gaussian-scaling Short.
- [Grease entrypoint](render).
- [Independent mathematical and pixel checks](verify.pi).
- [Derivation and source-verification boundary](derivation.md).
- [Local render and verification evidence](validation.tsv).

The existing `theta/mellin-scaling` source and footage are unchanged.

## Sequence

| Time | Picture and mathematical event |
| --- | --- |
| 0–3 s | Identify the original integral, retaining the constant `n = 0` term. Show the actual theta sum on explicitly labeled logarithmic axes. |
| 3–7 s | A point travels toward large `x`; the curve approaches the horizontal asymptote `1`. The infinity-end range shades strictly to the left of `Re(s) = 0`. |
| 7–11 s | A point travels toward small `x`; the curve follows `x^(-1/2)`. The zero-end range shades strictly to the right of `Re(s) = 1`. |
| 11–14 s | Put the two conditions above an aligned common-region axis. That third axis has no shaded interval. |
| 14–19 s | Hold the complete comparison and the conclusion that no value of `s` works. Both endpoints remain open. |
| 19–27 s | Compare the original integral, subtraction of `1`, and endpoint regularization. The longer final card leaves time to read the distinction. |

The curve is `Theta(x) = theta(ix)`, **not the Mellin integrand**. Screen area on
the logarithmic plot is not used as an integral. The weighted powers that
determine convergence are shown separately beside their corresponding ranges.

## Mathematical scope

With `sigma = Re(s)`, the original expression is

$$
I(s)=\frac12\int_0^\infty\theta(ix)x^{s/2-1}\,dx.
$$

| Endpoint | Theta asymptote | Leading weighted power | Ordinary convergence |
| --- | --- | --- | --- |
| Infinity | `1` | `x^(s/2−1)` | `sigma < 0` |
| Zero | `x^(-1/2)` | `x^((s−1)/2−1)` | `sigma > 1` |

The intersection is empty. A nonzero imaginary part does not restore
convergence on either boundary line. These are ordinary improper integrals
with separately convergent endpoints; there is no coupled-cutoff prescription.

Removing the zero mode gives the different, convergent identity

$$
J(s)=\frac12\int_0^\infty(\theta(ix)-1)x^{s/2-1}\,dx
=\pi^{-s/2}\Gamma(s/2)\zeta(s),\qquad \Re(s)>1.
$$

Endpoint regularization instead subtracts `x^(-1/2)` on `(0,1)` and `1` on
`(1,infinity)`. If `E(s)` denotes the sum of the resulting half-weighted
remainder integrals, then

$$
R(s)=E(s)+\frac1{s-1}-\frac1s.
$$

`E` is entire. `R` has simple poles at `0` and `1`, and agrees with `J` for
`Re(s)>1`. It continues the completed zeta function from that convergent
half-plane. The original `I` has no analytic germ to continue and remains
divergent. The [full derivation](derivation.md) gives the split integrals and
the residues, including the negative-index pairing used to identify `J`.

## Reproduce

Use the actual Grease/YSH executable and place checked Ithon and FFmpeg on
`PATH`. The renderer resolves its own directory, so the launch directory is
irrelevant. Replace `/absolute/yt-shorts` below with the verified checkout path.

Grease's development launcher exports a Python 2 module path. The render
entrypoint clears that inherited `PYTHONPATH` only for the Ithon child, so it
cannot shadow the checked host frontend's standard library. The workflow's
verifier invocation applies the same separation.

```text
ysh /absolute/yt-shorts/theta/empty-convergence/render --preview
```

Omit `--preview` for the 1080×1920, 30 fps encoding. That production-size
encoding has not been rendered or accepted by this change. The independent
pixel verifier deliberately targets the review encoding.

The renderer keeps the actual SVG frames in `media/frames-preview` and writes
the video to `media/theta-empty-convergence-preview.mp4`. `--frames DIRECTORY`
writes an SVG sequence without encoding; `--frame INDEX --output FILE.svg`
writes a selected frame. All use the same scene function.

```text
ithon /absolute/yt-shorts/theta/empty-convergence/verify.pi --frames /absolute/yt-shorts/theta/empty-convergence/media/frames-preview --video /absolute/yt-shorts/theta/empty-convergence/media/theta-empty-convergence-preview.mp4 --mutations
```

[The episode workflow](../../.github/workflows/theta-empty-convergence.yml)
runs the Grease render entrypoint and the checked-Ithon verifier on the exact
submitted source. It pins both runtimes and saves the generated review movie
and execution receipts. Its Grease bootstrap reuses the repository's existing
source-build path; its host shell only provisions that runtime.

## What the checks establish

The verifier never imports the scene's numerical or layout helpers. It checks
the generated geometry against an independent direct sum of 201 Gaussian
terms, including positive and negative indices. At the smallest plotted
`x = 0.01`, the omitted tail is far below floating-point rounding.

At representative introduction times `1, 5, 9, 12` seconds and throughout the
75-frame conclusion hold, it checks the actual curve and the expected
asymptotes/ranges. Each hold SVG has 241 independently checked curve points.
Every decoded hold frame has 73 curve measurements, plus checks of the shaded
and forbidden ranges, the unshaded common axis, and hollow endpoints.

The pixel checks allow for antialiasing and YUV420 chroma sampling. The curve's
position allowance is two review pixels; the SVG coordinate allowance is
0.11 source units. These are layout-specific tolerances, not a general video
or mathematical proof system.

Nine negative controls preserve the captions while changing what is drawn:
an early incorrect theta curve, an incorrect small-end theta scale, a flattened
small-end asymptote, a reversed infinity range, each shifted threshold, a
filled strict endpoint, a damaged interior hold frame, and a damaged range
throughout the hold. The suite requires each to fail for its intended reason.
A lossless re-encoding is the positive media control.

The last card's regularization distinction is supported by the accompanying
derivation; the pixel probes do not grade its prose or prove the entire
analytic-continuation argument. No comprehension or narration claim is made.

## Source attribution

The argument and timestamps follow the [corrected source notes at the base
commit](https://github.com/isomorphismes/yt-shorts/blob/4c4bd909e234a98378a67066a64f8e30b71fae07/theta/notes.md).
The mathematical derivation was independently checked. Fresh lecture-board
and audio inspection was blocked by playback/transcript access; that boundary
is recorded in [derivation.md](derivation.md). The scene is original authored
mathematics, not a recreation of footage from another app.

Palette provenance:
[Wegert coloring core at 6452974](https://github.com/isomorphisms/wegert/tree/6452974f7fdb63a933c849d068d10f2d87fbefe5).
Colors distinguish the curve and its endpoint conditions; they do not assign
different complex phases to a positive real function.
