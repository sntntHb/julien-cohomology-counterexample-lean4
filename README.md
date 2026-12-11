# Disproof of Antoine Julien's Complexity–Cohomology Problem in All Dimensions $d \ge 2$ (`arXiv:1604.06280`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4740](https://img.shields.io/badge/unsolved--science-PR%20%234740-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4740)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990769.svg)](https://doi.org/10.5281/zenodo.24990769)
[![Verify Lean 4](https://github.com/sntntHb/julien-cohomology-counterexample-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/julien-cohomology-counterexample-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) negative resolution of **Problem 2.5.1** (Antoine Julien's Complexity–Cohomology Problem) in *Open Problems and Conjectures related to the Theory of Mathematical Quasicrystals* (`arXiv:1604.06280`, `ARXM-30189`).

## Main Result

Problem 2.5.1 asks whether every aperiodic, repetitive FLC tiling of $\mathbb{R}^d$ with patch complexity $p(n) = O(n^d)$ must have finite-rank rational Čech cohomology $\mathrm{rk}(H^{\ast}(\Omega, \mathbb{Q})) < \infty$ (known to hold for $d = 1$ by Julien 2010).

**Theorem (Answer: NO for every dimension $d \ge 2$):**
We construct an explicit totally aperiodic, repetitive $\mathbb{Z}^2$-tiling $T(x, y) = (Y(y), T_0(x, y))$ coupling a 1D hierarchical minimal subshift $Y$ to a slowly growing vertical-to-horizontal period-coupling lattice $T_0$ and prove:
1. **Total aperiodicity** (`hull_totally_aperiodic`) and **repetitivity** (`tiling_repetitive`).
2. **Optimal quadratic complexity** (`quadratic_complexity_ge_R1`, `quadratic_complexity_all`): $p_T(n) \le 8n^2$ for all $n \ge R_1$ and $p_T(n) = O(n^2)$ for all $n \ge 1$.
3. **Infinite-rank rational cohomology** (`cohomology_infinite_rank`): explicit locally constant indicators $(h_j)_{j \ge 2} \subset C_{\mathrm{lc}}(X, \mathbb{Q})$ are $\mathbb{Q}$-linearly independent in $H^2(\mathbb{Z}^2, C_{\mathrm{lc}}(X, \mathbb{Q})) \cong H^2(\Omega_T, \mathbb{Q})$, proved via 2D coboundary telescoping and strict diagonal dominance ($71/75$ vs. $< 1/75$).
4. **All $d \ge 2$:** $T \times S^{d-2}$ (with any 1D Sturmian tiling $S$) has complexity $O(n^d)$ and infinite-rank rational cohomology by Künneth.

*Scope note:* Completely disjoint from Section 2.4 (canonical cut-and-project patch frequencies, open PR `#3182`).

## Files

- [`JulienCounterexample.lean`](JulienCounterexample.lean) — 4,194-line standalone pure Lean 4 (`Init`-only) formalization (master theorem `JulienCounterexample.julien_problem_2_5_1_disproved` audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (parameter hierarchy, block recursion, exact rational `blockCount` matrices, local divisibility detector, 2D telescoping, and Lean hygiene).
- [`REPORT.md`](REPORT.md) — complete mathematical proof and verification summary.

## Verification

```bash
lean JulienCounterexample.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
