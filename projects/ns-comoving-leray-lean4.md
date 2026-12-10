---
layout: project
type: project
image: images/ns-comoving-leray-cover.svg
title: "3D Navier–Stokes Vortex-Relay & Lean 4 Suite"
permalink: projects/ns-comoving-leray-lean4/
date: 2026-12-02
labels:
  - Lean 4 + Mathlib4
  - Navier–Stokes PDE
  - Discrete Adjoints
  - Interval Arithmetic
summary: "20-stage open-space R^3 Leray–Navier–Stokes solver, exact discrete adjoints, SO(3) symmetry analysis, 133-bit interval diagnostics, and 35 sorry-free Lean 4 proofs."
---

A 20-stage (`Stages A–T`) computational, analytical, and formally verified framework studying discrete self-similar (DSS) vortex-relay structures for the unforced 3D incompressible Navier–Stokes equations ($\nu > 0$, $f \equiv 0$) on $\mathbb{T}^3$ and unbounded $\mathbb{R}^3$.

### Highlights & Formal Architecture

1. **Exact Renormalization & 3D Leray Catalyst–Payload Unlock:** Proves a sharp cascade dichotomy at $\lambda r = 1$ ($\mathrm{Re}_* = 1/\ln(\lambda r)$) and shows how $90^\circ$ triad-plane rotation (`orthogonal_plane_3d_leray_unlock`) breaks coplanar continuation deadlock with zero Leray pressure loss and exact $O(3)/SO(3)$ equivariance (`bridge90_so3_equivariance_and_poincare_dss_blowup`).
2. **Co-Moving Zoomed $\mathbb{R}^3$ Solver & Exact Discrete Adjoints:** Implements an open-space $\mathbb{R}^3$ solver in logarithmic time $\tau = -\ln(T_* - t)$ using $(2N)^3$ zero-padded Hockney–Eastwood Biot–Savart convolution (self-adjoint to $1.35\times 10^{-20}$), unitary grid-permutation $SO(3)$ symmetries, reverse-mode adjoints verified to $5.71\times 10^{-9}$, and transparent negative mesh-refinement diagnostics.
3. **133-Bit Interval & Banach CAP Templates (`Stages S–T`):** Compares four $SO(3)$ topologies (`I_3`, `Q_bridge90`, `Q_screw120`, `Q_spiral_D5`) and pairs `mpmath.iv` SVD bounds on the gauge-fixed Galerkin block with 35 machine-checked `Lean 4 + Mathlib4` theorems covering Banach Kantorovich contraction (`poincare_resolvent_kantorovich_certificate`) and infinite-dimensional Schur–Neumann splitting (`galerkin_viscous_tail_neumann_resolvent_bound`).

### Links & Citation

- **GitHub Repository:** [github.com/Musab-Banat/ns-comoving-leray-lean4](https://github.com/Musab-Banat/ns-comoving-leray-lean4)
- **Zenodo Release (`v4.1.2`):** [doi.org/10.5281/zenodo.25050648](https://doi.org/10.5281/zenodo.25050648)
- **Verification:** `bash verify_all.sh` rebuilds all 35 `Mathlib4` theorems (`0 sorry`) and verifies all Stage `A–T` JSON diagnostics.
