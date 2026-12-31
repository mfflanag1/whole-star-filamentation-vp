# A Conditional Exit-or-Filamentation Alternative for Spherical Perturbations of Isotropic Polytropes

Standalone preprint archive and interval-arithmetic diagnostics for:

> **Max Flanagan**, *A conditional exit-or-filamentation alternative for spherical perturbations of isotropic polytropes* (December 2026).

## Summary

We study small spherically symmetric $C^1$ perturbations of compact isotropic Lane–Emden polytropes $f_* = a_*(e_c - E_*)_+^k$ ($k \in \{3/2, 2\}$ and a geometric neighborhood of $k = 2$, no external central point mass) for the 3D attractive gravitational Vlasov–Poisson system.

Assuming one spectral hypothesis `(R)` that the manuscript does not prove (no nonzero purely imaginary eigenvalue of the spherical linearized operator) — while the required 1D Lane–Emden profile inequalities are verified by interval arithmetic in `diagnostics/profile_arb.py`, `index2.py`, and `index150.py` — **Theorem 1** proves an exit-or-filamentation dichotomy: every small nonstationary datum in the covered classes either leaves a prescribed compact phase box $\mathcal B$ in finite time or satisfies
$$\|\nabla_{x,v} f(t)\|_\infty \ge c'\, d^{\nu/2}\sqrt{t} \qquad (t \ge C' d^{-\nu})$$
for all sufficiently large times, where $d^2 = \mathscr E(f_0) - \mathscr E(b) > 0$ measures energy excess above the nearby equimeasurable equilibrium $b$ (with exponents $\nu/2 = 23/20$ at $k = 2$ and $41/36$ at $k = 3/2$).

- At **$k = 2$**: covers all nonstationary equal-mass perturbations on any fixed compact regular occupied patch (arbitrary orbital means).
- At **both $k = 2$ and $k = 3/2$**: covers all small spherical $C^1$ canonical deformations $f_0 = f_* \circ \Phi^{-1}$ of the entire star with no patch, mean, or relative-size restriction (Section 7), plus raw and turn-separated patch classes (and $\delta^4 \le d$ on arbitrary patches at $k = 3/2$).
- **Explicit Scope:** Does not prove confinement to $\mathcal B$, does not prove `(R)`, and leaves convergence of the gravitational field open.
- **Status of `(R)`:** a companion draft gives a computer-assisted proof for $k = 3/2$ and $k = 2$ ([*Radial exclusion in two compact Lane–Emden stars*, Theorem 1.1](https://github.com/mfflanag1/all-degree-mode-stability-vp/blob/main/packages/radial_embedded_exclusion/paper/main.pdf)). It has not been refereed, and the manuscript does not rely on it.

## Contents

- `manuscript/whole_star_filamentation_manuscript.pdf` & `.tex` — Standalone LaTeX manuscript.
- `referee-guide/REFEREE_GUIDE.pdf` & `.tex` — Concise Referee Roadmap & Top 5 Technical Checkpoints.
- `diagnostics/profile_arb.py`, `index2.py`, `index150.py`, `numerical.py` — 1D Lane–Emden profile interval checks (tested with `python-flint 0.9.0`, run with `python3 -B`) and floating-point sanity script.

## Running the Interval Diagnostics

```sh
cd diagnostics
python3 -B profile_arb.py
python3 -B index2.py && python3 -B index150.py
python3 -B numerical.py
```

## Disclosure

The proofs and diagnostic scripts were developed extensively with AI systems (Claude, Codex, and Gemini) and cross-checked across three model families. No human mathematician has refereed them yet.
