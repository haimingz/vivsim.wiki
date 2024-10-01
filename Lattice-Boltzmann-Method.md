# Lattice Boltzmann Method

## General Ideas: A brief introduction

In lattice Boltzmann method, the physical space is discretized into a uniform 2D/3D lattice. The fluid particles live on these lattice nodes and can only move to one of the neighboring nodes or stay still in one time step. Therefore, the velocity of the particles is also discretized. For example, in the D2Q9 model, there are only 9 discrete velocities. 

The most common lattice models are D2Q9, D3Q19, and D3Q27 where "Dd" and "Qq" represent "d" dimensions and "q" discrete velocities, respectively. Currently, this repo only implemented the D2Q9 model. 

| D2Q9 Model                    | D3Q19 Model                     | D3Q27  Model                    |
|-------------------------------|---------------------------------|---------------------------------|
| ![D2Q9](figures/LBM_D2Q9.png) | ![D3Q19](figures/LBM_D3Q19.png) | ![D3Q27](figures/LBM_D3Q27.png) |