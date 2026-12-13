---
layout: project
type: project
image: images/ns-comoving-leray-cover.svg
title: "3D Navier–Stokes Vortex-Relay & Lean 4 Suite"
permalink: projects/ns-comoving-leray-lean4/
date: 2026-12-13
labels:
  - Lean 4 (Mathlib4 + Pure Kernel)
  - Navier–Stokes PDE
  - Dyadic Matrix-Bezout CAP
  - Interval Arithmetic
summary: "21-stage (A–U) open-space R^3 Leray–Navier–Stokes solver, Kronecker Matrix-Bezout Galerkin scaling (16–128 DOFs Lean-certified, 156 empirical), and 53 sorry-free Lean 4 proofs (35 Mathlib4 + 18 VerifiedCAP)."
---

A 21-stage (`Stages A–U`) computational, analytical, and formally verified framework studying discrete self-similar (DSS) vortex-relay structures for the unforced 3D incompressible Navier–Stokes equations ($\nu > 0$, $f \equiv 0$) on $\mathbb{T}^3$ and unbounded $\mathbb{R}^3$.

### Highlights & Formal Architecture

1. **Exact Renormalization & 3D Leray Catalyst–Payload Unlock:** Proves a sharp cascade dichotomy at $\lambda r = 1$ ($\mathrm{Re}_* = 1/\ln(\lambda r)$) and shows how $90^\circ$ triad-plane rotation (`orthogonal_plane_3d_leray_unlock`) breaks coplanar continuation deadlock with zero Leray pressure loss and exact $O(3)/SO(3)$ equivariance (`bridge90_so3_equivariance_and_poincare_dss_blowup`).
2. **Co-Moving Zoomed $\mathbb{R}^3$ Solver & Exact Discrete Adjoints:** Implements an open-space $\mathbb{R}^3$ solver in logarithmic time $\tau = -\ln(T_* - t)$ using $(2N)^3$ zero-padded Hockney–Eastwood Biot–Savart convolution (self-adjoint to $1.35\times 10^{-20}$), unitary grid-permutation $SO(3)$ symmetries, reverse-mode adjoints verified to $5.71\times 10^{-9}$, and transparent negative mesh-refinement diagnostics.
3. **133-Bit Interval & `VerifiedCAP` Multiscale Galerkin CAP (`Stages S–U`, `v5.0.0`):** Scales finite-block resolvent bounds across `16, 32, 60, 128, 156` gauge-fixed DOFs (`|k|_gal <= 2.50`), certifying `d ∈ {16, 60, 128}` inside pure `Lean 4.36.0` (**18 standalone `VerifiedCAP` theorems**, Kronecker polynomial packing up to `4992`-bit rows, `16`-DOF Cholesky sharpening `1.2679 vs 1.2651` SVD, and `2×2` Schur–Neumann honest gap audit) alongside **35 `Mathlib4` theorems** (`53` total, zero `sorry`), while empirical Weyl SVD reaches `156` DOFs and intermediate shells `2.50 < |k| < 42` plus the Kantorovich residual gap (`E_Leray = 0.4918 >> eta_cert`) remain openly documented.

### Links & Citation

- **GitHub Repository (`v5.0.0`):** [github.com/Musab-Banat/ns-comoving-leray-lean4](https://github.com/Musab-Banat/ns-comoving-leray-lean4)
- **Zenodo Release (`v4.1.2` archive):** [doi.org/10.5281/zenodo.25050648](https://doi.org/10.5281/zenodo.25050648)
- **Verification:** `bash ns_relay_lab/verify_all.sh` rebuilds `VerifiedCAP` (18 theorems via `lake build` + `lake exe verifiedcap`), audits all 53 theorem declarations (`0 sorry`), and verifies Stage `A–U` JSON and figure deliverables.
