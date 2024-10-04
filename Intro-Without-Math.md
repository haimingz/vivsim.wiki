This page provides a brief overview of the simulation methods, namely the **lattice Boltzmann method (LBM)** and its incorporation with the **immersed boundary method (IBM)**. This introduction is given in plain language and does not include any mathematical equations. Let's dive in!

## Lattice Boltzmann Method

The LBM is numerical method for fluid dynamics based on the Boltzmann equation. It is a _mesoscopic_ solver in the sense that it tracks the _distribution_ of fluid particles. In contrast, particle-based methods (e.g. smoothed particle hydrodynamics) directly simulate the dynamics of _microscopic_ fluid molecules and Navier-Stokes equation solvers simulate the evolution of _macroscopic_ fluid properties (e.g. velocity and pressure).  

<p align="center">
    <img src ="figures/scales.png" width=500/>
</p>

Although the Boltzmann equation and Navier-Stokes equation work on different scales, it has been proven that LBM is equivalently a second-order accurate solver for the weakly-compressed Navier-Stokes equation.

### Discretization of space and velocity

In LBM, the physical space is discretized into a uniform 2D/3D lattice. And the fluid particles are assumed to live only on these lattice nodes.

The velocity of the particles is also discretized, to guarantee that, in each time step, the particles can only move to one of the neighboring nodes or stay still. For example, in the D2Q9 model, only nine discrete velocities are allowed. 

The most common lattice models are D2Q9, D3Q19, and D3Q27 where "Dd" and "Qq" represent "d" dimensions and "q" discrete velocities, respectively. 

| D2Q9 Model                                   | D3Q19 Model                                   | D3Q27  Model                                  |
|----------------------------------------------|-----------------------------------------------|-----------------------------------------------|
| <img src ="figures/LBM_D2Q9.png" width=200/> | <img src ="figures/LBM_D3Q19.png" width=200/> | <img src ="figures/LBM_D3Q27.png" width=200/> |

### Calculation process

The basic LBM consists of two main steps in a loop, i.e., streaming and collision.
- In the _steaming_ step, the particles move along to the next lattice node according to their velocity directions. Special treatments are needed for particles crossing boundaries.
- In the _collision_ step, the particles arriving at the same lattice node collide to each other, changing their velocity distribution. In this step, we will re-evaluate the distribution of fluid particle at all lattice nodes.   


<p align="center">
    <img src ="figures/streaming_collision.drawio.svg" width=500/>
</p>
In each time step, we will also need to evaluate the macroscopic properties of the fluid (density and velocity) based on the updated particle distribution. 


## Immersed Boundary Lattice Boltzmann Method

The IBM is a technique used to simulate the fluid-solid interaction. The core idea is to approximate a fluid-solid boundary by a set of marker points that affect the fluid only via a force field, mimicking the presence of the solid body. IBM can be incorporated with both LBM and mesh-based methods like finite volume method (FVM). Here we focus on the incorporation of IBM and LBM. 

In IB-LBM, the boundary of the solid object is represented by an independent set of Lagrangian markers that move freely in the fluid. 
<p align="center">
    <img src ="figures/IBM.png" width=300/>
</p>



Then, in each time step, we need to calculate the distribution of the added force and apply that to the fluid particles. If the object is moveable/deformable, we also need to update the kinetics of the markers according to the calculated force.


## References

- Krüger, Timm, Halim Kusumaatmaja, Alexandr Kuzmin, Orest Shardt, Goncalo Silva, and Erlend Magnus Viggen. The Lattice Boltzmann Method: Principles and Practice. Graduate Texts in Physics. Cham: Springer International Publishing, 2017. https://doi.org/10.1007/978-3-319-44649-3.
