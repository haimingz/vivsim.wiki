

## Lattice Boltzmann Method

The lattice Boltzmann method (LBM) is based on the Boltzmann equation. It is a _mesoscopic_ solver in the sense that it simulates the _distribution_ of fluid particles, in contrast to particle methods (e.g. smoothed particle hydrodynamics) that directly simulate the dynamics of _microscopic_ fluid particles and Navier-Stokes equation solvers that simulate the evolution of _macroscopic_ fluid properties.  

### Discretization of space and velocity

In LBM, the physical space is discretized into a uniform 2D/3D lattice. And the fluid particles are assumed to live only on these lattice nodes.

The velocity of the particles is also discretized, to guarantee that, in each time step, the particles can only move to one of the neighboring nodes or stay still. For example, in the D2Q9 model, only nine discrete velocities are allowed. 

The most common lattice models are D2Q9, D3Q19, and D3Q27 where "Dd" and "Qq" represent "d" dimensions and "q" discrete velocities, respectively. 

| D2Q9 Model                    | D3Q19 Model                     | D3Q27  Model                    |
|-------------------------------|---------------------------------|---------------------------------|
| ![D2Q9](figures/LBM_D2Q9.png) | ![D3Q19](figures/LBM_D3Q19.png) | ![D3Q27](figures/LBM_D3Q27.png) |

### Calculation process

The basic LBM consists of two main steps in a loop, i.e., streaming and collision.
- In the _steaming_ step, the particles move along to the next lattice node according to their velocity directions. Special treatments are needed for particles crossing boundaries.
- In the _collision_ step, the particles arriving at the same lattice node collide to each other, changing their velocity distribution. In this step, we will re-evaluate the distribution of fluid particle at all lattice nodes.   


<p align="center">
    <img src ="figures/streaming_collision.drawio.svg" width=500/>
</p>
In each time step, we will also need to evaluate the macroscopic properties of the fluid (density and velocity) based on the updated particle distribution. 


## Immersed Boundary Lattice Boltzmann Method

The immersed boundary method (IBM) is a technique used to simulate the fluid-solid interaction. The core idea is to add a force term to the fluid near the fluid-solid surface, mimicking the presence of the solid body in the fluid.


IBM can be incorporated with both LBM and mesh-based methods like finite volume method (FVM). Here we focus on the incorporation of IBM and LBM. In IBM, the boundary of the solid object is represented by an independent set of Lagrangian markers that move freely in the fluid. Then, calculate the distribution of the added force and apply that to the fluid particles. If the object is moveable/deformable, we also need to update the kinetics of the markers according to the calculated force.

<p align="center">
    <img src ="figures/IBM.png" width=300/>
</p>



