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
summary: "Machine-checked 22-module Lean 4 formalization (96 theorems, zero sorry), exact Peano quadrature, arbitrary-rank p-adic regulator CAP, 50-curve optimal rank-2 CAP census, and 72-curve PARI/GP sweep up to analytic rank 5."
---

An end-to-end formal verification and computational number-theory suite investigating the Birch and Swinnerton-Dyer (BSD) Conjecture across analytic ranks $2 \le r \le 5$.

### Key Architectural Contributions

1. **General-Rank Iwasawa Pinch & Logical Independence:** Proves [`general_rank_pinch_forces_semisimple`](https://github.com/Musab-Banat/bsd-higher-rank-lean4) (forcing semisimplicity at $T=0$ whenever algebraic corank and characteristic order meet at $r$) and constructs an explicit no-go witness (`no_go_iwasawa_alone_cannot_close_bridge_II`) separating rank-2 Mordell–Weil growth from $\Sha[p^\infty]_{\mathrm{div}}$ ghost models under cyclotomic cohomology alone.
2. **1D Strict-Selmer Collapse & Reciprocity Bridge:** Formalizes `single_strict_motivic_class_closes_bsd_rank2` and `bdp_castella_stark_chain_closes_bsd_rank2`, reducing rank-2 closure to a single non-zero rational class in $\ker(\log_{E,p})$, and certifies the $\bmod\,125$ projective triangle on `389a1`.
3. **Symplectic Cassels–Tate Pfaffians & Sturm Visibility:** Eliminates external parity assumptions via exact integer $3\times 3$ and $4\times 4$ alternating determinants (`skew3x3_det_eq_zero`, `skew4x4_det_eq_pfaffian_sq`), kernel-certified Cremona–Mazur congruences (`571a1` $\equiv$ `571b1` mod $2$, `681b1` $\equiv$ `681c1` mod $3$), and minimal rank-2 $\#\Sha[2]=4$ certificates (`194040co6`, `194766c4`, `226005g3`).
4. **Universal $O(r^3)$ Matrix-Bezout Certificates up to Rank 5:** Proves `matrix_bezout_implies_all_divisible` ($U\cdot M = I_r + p\cdot Q$) avoiding $O(r!)$ determinant blowup, kernel-certifying 23 benchmark curves including minimal Rank-4 `234446a1` and minimal Rank-5 `19047851a1`, alongside a 72-curve `PARI/GP` sweep confirming $100\%$ exterior-power independence and non-zero Schneider regulators.
5. **Phase III Kernel-Certified Analytic CAP (`HeightPositivity`, Lavrik $L^{(r)} \neq 0$, MTT `q=625`):** Certifies arbitrary-rank Cholesky preconditioned Néron–Tate height positivity (`valid_height_cert_implies_pos_def`), constructive divisor/Lavrik functional-equation tail bounds (`divCount_sq_le_four_mul`, `valid_lavrik_cert_implies_nonzero`, up to `M=2800` on `19047851a1`) using balanced binary-tree integer sums, and raw modular-symbol Mazur–Tate–Teitelbaum Bridge-I verification mod $5^4=625$ on `389a1` (`certMTT_389a1_valid`).
6. **Phase IV Exact Quadrature, Arbitrary-Rank $p$-adic Regulator CAP & 50-Curve Census (`v3.0.0`):** Formalizes discrete Peano-kernel trapezoid error bounds (`peano_trapezoid_panel_identity`, `composite_trapezoid_refinement_bound`) and table-free 48-panel quadrature proving $L''(389\mathrm{a}1,1)/2! > 0.5$ (`cert389a1_direct_quadrature_positive`), arbitrary-rank scaled Matrix-Bezout $p$-adic regulator CAP (`valid_padic_reg_cert_implies_nonsingular`), and a kernel-verified 50-curve rank-2 CAP census (`389a1`–`1534b1`, 50/50 height/$\mathrm{Reg}_p$/Lavrik, 12/12 $p=5$ MTT `q=625`, and odd good-ordinary $\#\Sha[p^\infty] \in \{9,25\}$ excess witnesses in `AnalyticCAP50Census.lean`).

### Links & Reproducibility

- **Repository (`v3.0.0` tagged):** [github.com/Musab-Banat/bsd-higher-rank-lean4](https://github.com/Musab-Banat/bsd-higher-rank-lean4)
- **Verification:** `bash verify_all.sh` rebuilds all 22 Lean 4 modules (`v4.36.0`, 96 headline theorems, zero `sorry`), executes all PARI/GP (`2.15.4`) and Python sweeps, and compiles the 7-page LaTeX monograph.
