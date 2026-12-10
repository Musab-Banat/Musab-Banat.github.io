---
layout: project
type: project
image: images/bsd-higher-rank-cover.svg
title: "Higher-Rank BSD Formalization in Lean 4"
permalink: projects/bsd-higher-rank-lean4/
date: 2026-12-10
labels:
  - Lean 4
  - PARI/GP
  - Birch–Swinnerton-Dyer
  - Number Theory
summary: "Machine-checked 15-module Lean 4 formalization (49 theorems, zero sorry) and 72-curve PARI/GP census investigating elliptic curves up to analytic rank 5."
---

An end-to-end formal verification and computational number-theory suite investigating the Birch and Swinnerton-Dyer (BSD) Conjecture across analytic ranks $2 \le r \le 5$.

### Key Architectural Contributions

1. **General-Rank Iwasawa Pinch & Logical Independence:** Proves [`general_rank_pinch_forces_semisimple`](https://github.com/Musab-Banat/bsd-higher-rank-lean4) (forcing semisimplicity at $T=0$ whenever algebraic corank and characteristic order meet at $r$) and constructs an explicit no-go witness (`no_go_iwasawa_alone_cannot_close_bridge_II`) separating rank-2 Mordell–Weil growth from $\Sha[p^\infty]_{\mathrm{div}}$ ghost models under cyclotomic cohomology alone.
2. **1D Strict-Selmer Collapse & Reciprocity Bridge:** Formalizes `single_strict_motivic_class_closes_bsd_rank2` and `bdp_castella_stark_chain_closes_bsd_rank2`, reducing rank-2 closure to a single non-zero rational class in $\ker(\log_{E,p})$, and certifies the $\bmod\,125$ projective triangle on `389a1`.
3. **Symplectic Cassels–Tate Pfaffians & Sturm Visibility:** Eliminates external parity assumptions via exact integer $3\times 3$ and $4\times 4$ alternating determinants (`skew3x3_det_eq_zero`, `skew4x4_det_eq_pfaffian_sq`), kernel-certified Cremona–Mazur congruences (`571a1` $\equiv$ `571b1` mod $2$, `681b1` $\equiv$ `681c1` mod $3$), and minimal rank-2 $\#\Sha[2]=4$ certificates (`194040co6`, `194766c4`, `226005g3`).
4. **Universal $O(r^3)$ Matrix-Bezout Certificates up to Rank 5:** Proves `matrix_bezout_implies_all_divisible` ($U\cdot M = I_r + p\cdot Q$) avoiding $O(r!)$ determinant blowup, kernel-certifying 23 benchmark curves including minimal Rank-4 `234446a1` and minimal Rank-5 `19047851a1`, alongside a 72-curve `PARI/GP` sweep confirming $100\%$ exterior-power independence and non-zero Schneider regulators.

### Links & Reproducibility

- **Repository & Release `v1.0.0`:** [github.com/Musab-Banat/bsd-higher-rank-lean4](https://github.com/Musab-Banat/bsd-higher-rank-lean4)
- **Verification:** `bash verify_all.sh` rebuilds all 15 Lean 4 modules (`v4.36.0`, 49 headline theorems, zero `sorry`), executes all PARI/GP (`2.15.4`) and Python sweeps, and compiles the 5-page LaTeX monograph.
