# Conditions for an Infrared Einstein Sector from Spectral Geometry

This repository contains the source of the Cosmochrony Gravity paper.

The paper works on a supplied four-dimensional Riemannian metric. Reading that metric as the emergent metric of
the Cosmochrony programme is conditional on the spatial-limit hypothesis [H-L], the open lifting hypothesis
[H-lift], a supplied rank-four extension of the rank-three co-metric of Q5b, and a continuation to Lorentzian
signature that is not performed; no metric coefficient value is established.

The paper separates two distinct regularization statements:

- a physical proper-time cutoff produces power-sensitive local terms;
- zeta regularization controls the finite determinant and logarithmic scale dependence.

## Spectral input

For a four-dimensional minimal scalar Laplacian,

\[
\operatorname{Tr}(e^{-tA_g})
\sim
\frac{1}{(4\pi t)^2}
\int_M \mathrm d^4x\,\sqrt g\,
\left(a_0+t a_2+t^2a_4+\cdots\right),
\]

with

\[
a_0=1,
\qquad
a_2=\frac{R}{6},
\]

and

\[
a_4=\frac{1}{360}
\left(
12\nabla^2R+5R^2-2R_{\mu\nu}R^{\mu\nu}
+2R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}
\right).
\]

The factor \((4\pi t)^{-2}\) is outside the coefficient series and is not repeated
inside \(a_4\).

## Separation of schemes

With the proper-time cutoff \(\Lambda=\ell_{\mathrm{sp}}^{-1}\),

\[
S_{\Pi,\mathrm{loc}}^\Lambda
=-\frac{1}{2(4\pi)^2}
\int_M\mathrm d^4x\,\sqrt g
\left[
\frac{\Lambda^4}{2}a_0
+\Lambda^2a_2
+\log\!\left(\frac{\Lambda^2}{\mu^2}\right)a_4
\right].
\]

For \(S_\Pi=+\tfrac12\log\det' A_g\), one minimal scalar therefore contributes

\[
\Delta c_{\mathrm{EH}}^\Lambda
=-\frac{\Lambda^2}{12(4\pi)^2}.
\]

Zeta regularization gives instead

\[
\frac{\mathrm d S_\Pi^\zeta}{\mathrm d\log\mu}
=-\zeta_A(0),
\]

which is governed in four dimensions by the integrated \(a_4\) coefficient.
It does not produce an \(a_2\mu^2R\) term.

## Conditional Einstein sector

The renormalized metric variation may contain

\[
\delta S_\Pi^{\mathrm{ren}}
=\int_M\mathrm d^4x\,\sqrt g
\left[
c_{\mathrm{EH}}^{\mathrm{ren}}G_{\mu\nu}
+c_\Lambda^{\mathrm{ren}}g_{\mu\nu}
+\beta^{\mathrm{ren}}B_{\mu\nu}
+\cdots
\right]\delta g^{\mu\nu}.
\]

The observed coupling is defined by the matching condition

\[
c_{\mathrm{EH}}^{\mathrm{ren}}=\frac{1}{16\pi G_N}.
\]

The heat-kernel expansion determines the cutoff-sensitive contribution but not the
finite value or sign of this coefficient.
Additional operator content and a renormalization condition are required to obtain the
observed positive Newton constant.

For a non-zero matched Einstein coefficient, the local Einstein term dominates the four-derivative sector when

\[
RL_4^2\ll1,
\qquad
L_4^2=\left|\frac{\beta^{\mathrm{ren}}}{c_{\mathrm{EH}}^{\mathrm{ren}}}\right|.
\]

Under cutoff-dominated matching without cancellations,
\(L_4=O(\ell_{\mathrm{sp}})\) and \(G_N=O(\ell_{\mathrm{sp}}^2)\).
This is conditional scaling, not a numerical prediction.
The hierarchy is a power-counting statement: it gives no general bound on the non-local contributions.

## Born--Infeld completion

Under the separate coherence-extensivity hypothesis, the determinantal Born--Infeld density

\[
\sqrt{-\det(g_{\mu\nu}+\ell_{\mathrm{sp}}^2R_{\mu\nu})}-\sqrt{-g}
\]

is an admissible tensorial completion of a supplied Einstein infrared term, but the
admissibility conditions (C1)–(C5), which are hypotheses of the paper, do not select it uniquely: the admissible completers form the family
\(\Phi(X)=\exp\sum_i h(\lambda_i)\) with \(h\) constrained only at the origin and at the
saturation boundary, containing in particular
\(\Phi_a(X)=\sqrt{\det(I+X)}\,e^{a\,\mathrm{tr}(X^2)}\) for every real \(a\).
Among carriers linear in the curvature, of two-derivative order and with a spectrum that is not a multiple of the
identity, the infrared limit and the heat-kernel coefficient leave a trace parameter \(\alpha\neq1/d\) free:
\(Y_\alpha=\tfrac{t}{d}I+X_0/(1-\alpha d)\), with \(t=\mathrm{tr}\,X\) and \(X_0\) the traceless part of
\(X=\ell_{\mathrm{sp}}^2g^{-1}\mathrm{Ric}\).
All carriers give the same linear term; second-order data determine at most \(|1-\alpha d|\), leaving the pair
\(\{\alpha,2/d-\alpha\}\), and the carriers differ in their saturation boundary.
Among the completers \(\exp\sum_i h(\mu_i)\) built on these carriers, with \(\mu_i\) the eigenvalues of the
carrier and \(h\) obeying the constraints above, the saturation condition, applied as stated to the eigenvalues of
\(I+X\), selects \(\alpha=0\) (Theorem 1(o), which does not use [H-ext]); the non-uniqueness of the completion
lies in \(h\).
This classification does not determine the finite Einstein coefficient.
The completion is normalised by the prefactor \(\mathcal N=1/(8\pi G_N\ell_{\mathrm{sp}}^2)\), chosen so that its
linear term \(\mathcal N\,\tfrac12\ell_{\mathrm{sp}}^2\sqrt{-g}\,R\) reproduces the supplied Einstein term with the
matched coefficient \(c_{\mathrm{EH}}^{\mathrm{ren}}=1/(16\pi G_N)\); this is a normalisation, not a derivation of
\(G_N\).
(C1) expresses covariance and implies (C4); (C2), which excludes a constant term, together with the choice of \(\mathcal N\) normalises the linear term; (C3), the algebraic
saturation boundary, and (C5), coherence extensivity [H-ext], are assumptions. None of them is supplied by the
BornInfeld companion paper, whose capacity axiom bounds a discrete per-node rate and no continuum curvature, nor by
the Foundation paper or the ENI theorem.

## Interpretive status

Spectral geometry fixes the available local tensor structures and their cutoff
sensitivities.
It does not yet derive the positive finite gravitational coupling.
The remaining problem is to construct an independent matching principle from the
complete projected operator content.

The section on the projection structure cites the white paper (Appendix A.9, Theorem A.1 and Corollary A.1): for an
admissible projection in the white paper's sense (a smooth fibre-bundle map supporting a connection), injectivity
makes every fibre a single point, so that in the principal case the structure group and the holonomy group are
trivial and the fibre connection is flat. The paper does not establish that its projection satisfies these
hypotheses, and it draws no conclusion on the curvature of the effective geometry from the injective case or from
the non-injective case. Since version 3.8 it no longer states that fibre curvature sources the effective curvature:
the Einstein response computed here involves no fibre connection. The conditional Einstein–Yang–Mills coupling of a
gauge field on a supplied bundle, whose connection is not derived from the projection, is cited from Q13 as a separate,
dynamical mechanism.

The convergence of the admissibility weights, Hypothesis [H-w], remains open. The finite-\(q\) values
\(a_q(s)\,q^2\approx 2\) quoted in versions 2.3.1 to 3.4 and withdrawn in version 3.5 come from the simulation
code published with Q5a, and a rerun of that code with its committed parameter tables reproduces them (the
intermediate input files are not distributed). They do not bear on [H-w]: on pairs whose admissible basis has full
rank the modulation terms equal 2 exactly, because every entry of a fingerprint vector has the same modulus, while
the shift terms are only numerically close to 2 on average.

## Links

- [Programme website](https://cosmochrony.org/science/spectral-gravity/gravity/)
- [Zenodo concept DOI](https://doi.org/10.5281/zenodo.18818721)

## Citation

> J. Beau, *Conditions for an Infrared Einstein Sector from Spectral Geometry*,
> Zenodo, 2026.

## Acknowledgements

Portions of the development benefited from iterative interactions with large language
models used as analytical assistants.
All claims, interpretations, and final formulations remain the author's responsibility.
