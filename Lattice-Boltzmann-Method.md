# Lattice Boltzmann Method

## Lattice Models

A lattice model discretizes the physical and velocity space. The physical space is discretized into a uniform lattice with spacing $\Delta x$. The fluid particles live only on these lattice nodes. The particle velocities $\boldsymbol{\xi}$ are discretized into $\boldsymbol{c}_i$ in such a way that, in each time step $\Delta{t}$, a particle moves by $\boldsymbol{c}_i\Delta{t}$ and land onto one of the neighboring nodes (or stay still).

The most common lattice models are D2Q9, D3Q19, and D3Q27 where "Dd" and "Qq" represent "d" dimensions and "q" lattice velocities, respectively, as shown below.

| ![D2Q9](figures/LBM_D2Q9.png) | ![D3Q19](figures/LBM_D3Q19.png) | ![D3Q27](figures/LBM_D3Q27.png) |
| ----------------------------- | ------------------------------- | ------------------------------- |
| D2Q9                          | D3Q19                           | D3Q27                           |

Currently, `vivsim` only supports the D2Q9 model. 