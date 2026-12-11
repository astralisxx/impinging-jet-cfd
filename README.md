# Helium jet impinging on water

*Sharp-interface, deforming-mesh CFD of a laminar helium jet that presses a dimple into a dish of water, run to 15 s in OpenFOAM and checked against a COMSOL reference model.*

Helium plasma jets are aimed at water to make plasma-activated liquids. Even without plasma,
the jet presses a dimple into the surface and drags the water into slow recirculation, which decides how far
dissolved species are carried. This study resolves that cold flow with a moving, sharp interface
and re-tests a 2019 COMSOL deforming-mesh model of the same set-up.

## Introduction

<p align="center">
  <img src="media/ij-intro.gif" alt="Helium and water speed as the jet starts, the dimple forms under the jet and the water circulation develops over 15 s" width="100%">
  <br><em>0.125 to 15 s: helium and water speed, the dimple with its moving mesh, and the axis height against the reference. Frames every 0.025 s to 2 s, then every 0.2 s. <a href="media/ij-intro.mp4">MP4, 1920 × 1080</a></em>
</p>

The jet leaves the tube at 13 m/s (mean), ramped up over 0.125-0.875 s, and presses the surface down by
about 2.5 mm. Gravity and surface tension both resist the dimple, since the capillary length (2.7 mm) is
about the dimple size. The flow is axisymmetric and laminar (tube Reynolds number 757).

<p align="center">
  <img src="media/ij-domain-bc.png" alt="Axisymmetric domain with the boundary condition written on each boundary" width="48%">
  <br><em>Boundary conditions; hatched parts are solid.</em>
</p>

<p align="center">
  <img src="media/ij-intro-full.gif" alt="The same 15 s history over the whole domain, up to the open outlets" width="100%">
  <br><em>The same history over the whole domain; outlets in green. <a href="media/ij-intro-full.mp4">MP4</a></em>
</p>

## What I did

- **Two-region solver.** Helium and water are separate meshes sharing the interface. A custom OpenFOAM v2606 solver
  couples them every time step; the water side tracks the free surface with surface tension on a finite-area mesh.
- **Verification gates:** capillary waves against theory (frequency within 0.21 %), jet stagnation pressure on a
  flat wall, and a static dimple under a prescribed pressure.
- **Stable free-surface mesh motion.** I found and removed three numerical modes of the moving mesh, which makes
  long coupled runs possible.
- **A 15 s run on a laptop** in about 15 hours: water sub-cycled against the gas (half the cost), two MPI ranks
  checked against serial, and a watchdog that rolls back automatically.
- **AI-agent workflow.** I planned the study and made the decisions. Claude agents wrote the solver, scripts and
  figures, and an OpenAI Codex agent reviewed each change.

<details>
<summary>Model equations</summary>

```
Each phase k (water l, helium g), on a mesh moving with velocity u_m:
  div(u_k) = 0
  d(u_k)/dt + div((u_k - u_m) u_k) = -grad(p_k)/rho_k + div(nu_k grad(u_k)) + g
Interface z = h(r, t):
  (u_l - u_m) . n = 0,   u_g = u_l
  normal stress jump = sigma*K,   tangential stress continuous
  K = h''/(1 + h'^2)^(3/2) + h'/(r*sqrt(1 + h'^2))
Slow zone:  Pe = |U_l|*L/D_m < 2000,   L = 1 mm,   D_m = 2e-9 m2/s   (|U_l| < 4 mm/s)
```

</details>

## Results

<p align="center">
  <img src="media/ij-dimple.png" alt="Axis height against time and the interface profile at 15 s, OpenFOAM and the COMSOL reference" width="100%">
  <br><em>(a) Surface height on the axis, inlet ramp enlarged. (b) Interface profile at 15 s.</em>
</p>

**The dimple matches the reference to about 1 % in depth**, and the profiles differ by 0.010 mm RMS. It forms
13-14 ms later, below the 17 ms resolution of the reference plot.

| At 15 s | OpenFOAM | Reference |
|---|---|---|
| Dimple depth | 2.48 mm | 2.51 mm |
| Displaced water weight / jet momentum flux | 1.04 | 1.01 |
| Water section in the slow zone | 16 % | 24 % |

<p align="center">
  <img src="media/ij-fields-15s.png" alt="Helium speed over the whole domain and water speed with the slow zone at 15 s" width="100%">
  <br><em>OpenFOAM at 15 s: (a) helium speed, (b) water speed with the slow zone (below 4 mm/s) dotted.</em>
</p>

**The gas flow agrees closely:** the helium vortex lies within 0.35 mm of the reference; speeds differ by 0.11 m/s
RMS against a 26 m/s jet.

**The water needs the full 15 s.** At 2 s only the upper recirculation cell exists; by 15 s both have formed, within
0.6 and 1.6 mm of the reference. The slow zone, where dissolved species barely move, shrinks from 73 % of the
water section at 2 s to 16-18 % after 9 s (reference: 24 %), and its shape still changes at 15 s.

**The jet loads the dimple with 1.16 times its momentum flux**, because the wall jet drags the sloping flank upward.

## Conclusions

- A sharp-interface OpenFOAM model reproduces the reference dimple to about 1 % in depth and holds it for 15 s.
- The dimple and gas flow settle soon after the ramp; the water takes most of the 15 s.
- The slow-zone size is the least certain result and the one that matters most for mass transfer.

## Limits

- **The reference is a simulation**, digitized from plots; no measurement yet.
- **Mesh dependence.** A finer mesh agrees within 4 µm in axis height up to 2 s; beyond 2 s one mesh was run.
- **Open outlets** let gas flow back in; their effect on the outer load was not tested.
- **Cold, laminar, axisymmetric:** no plasma, chemistry or 3-D instability.

## Source and copyright

This repository holds only this page, its figures and the animations; the solver, cases and scripts are private.

Copyright (c) 2026 Ahmet Berkay Şimşek. All rights reserved. The figures and the animations may not be reused
without permission.
