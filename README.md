# All-Time Whole-Star Filamentation in Self-Gravitating Polytropes

Standalone preprint archive and diagnostic scripts for:

> **Max Flanagan**, *All-time whole-star filamentation in self-gravitating polytropes* (December 2026).

## Summary

We study classical spherical perturbations of compact isotropic Lane–Emden polytropes $f_* = a_*(e_c - E_*)_+^k$ ($k \in \{3/2, 2\}$ and a geometric neighborhood of $k = 2$, no external central point mass) for the 3D attractive gravitational Vlasov–Poisson system.

Subject to radial spectral exclusion `(R)` and explicit 1D Lane–Emden profile inequalities (verified in `diagnostics/profile_arb.py` and `index2.py` / `index150.py`), **Theorem 1** proves an all-time exit-or-filamentation dichotomy: every nonstationary launch in the covered classes either leaves a prescribed compact phase box in finite time or satisfies
$$\|\nabla_{x,v} f(t)\|_\infty \ge c'\, d^{\nu/2}\sqrt{t} \qquad (t \ge C' d^{-\nu})$$
for all sufficiently large times, where $d^2 = \mathscr E(f_0) - \mathscr E(b) > 0$ measures energy excess above the nearby sorted equilibrium $b$ (with exponents $\nu/2 = 23/20$ at $k = 2$ and $41/36$ at $k = 3/2$).

- At **$k = 2$**: covers arbitrary orbital means on any fixed regular occupied patch.
- At **both $k = 2$ and $k = 3/2$**: covers all small spherical $C^1$ canonical deformations $f_0 = f_* \circ \Phi^{-1}$ of the entire star with no patch, mean, or relative-size restriction (Section 7), plus raw and turn-separated patch classes.
- **Explicit Scope:** Rules out uniformly bounded late phase gradients ($K(t) = 1 + \|\nabla_{x,v} f(t)\|_\infty$), while leaving global phase-box confinement and the asymptotic fate of the gravitational force (convergence vs. recurrence) open.

## Contents

- `manuscript/whole_star_filamentation_manuscript.pdf` & `.tex` — Standalone LaTeX manuscript (22 pp.).
- `referee-guide/REFEREE_GUIDE.pdf` & `.tex` — Concise Referee Roadmap & Top 5 Technical Checkpoints.
- `diagnostics/profile_arb.py`, `index2.py`, `index150.py`, `numerical.py` — 1D Lane–Emden profile interval checks and numerical sanity scripts.

## Disclosure

The proofs and diagnostic scripts were developed extensively with AI systems (Claude, Codex, and Gemini) and cross-checked across three model families. No human mathematician has refereed them yet.
