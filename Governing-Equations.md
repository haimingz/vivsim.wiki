

### Distribution function

The key variable in LBM is the distribution function $f(\boldsymbol{x},\boldsymbol{\xi},t)$, which represents the density of particle mass with velocity $\boldsymbol{\xi}=(\xi_x,\xi_y,\xi_z)$ at position $\boldsymbol{x}=(x, y,z)$ and time $t$. 

The distribution function $f$ is connected to the macroscopic variables from its moments in the velocity space. For instance, the macroscopic mass density $\rho$ can be found as

$$
\rho(\boldsymbol{x},t) =
\int f(\boldsymbol{x},\boldsymbol{\xi},t) \mathrm{d}^3 \boldsymbol{\xi}
$$

where $\mathrm{d}^3 \boldsymbol{\xi} = \mathrm{d}\xi_x\mathrm{d}\xi_y\mathrm{d}\xi_z$. Similarly, the momentum density can be found as

$$
\rho(\boldsymbol{x},t)\boldsymbol{u}(\boldsymbol{x},t) =
\int \boldsymbol{\xi}f(\boldsymbol{x},\boldsymbol{\xi},t) \mathrm{d}^3\boldsymbol{\xi}
$$

where $\boldsymbol{u}$ is the macroscopic fluid velocity.

### Boltzmann equation

The total derivative (also known as the material derivative) of the distribution is

$$
\begin{aligned}
\dfrac{\mathrm{d}f}{\mathrm{d}t} &=
\dfrac{\partial{f}}{\partial{t}} +
\dfrac{\partial{f}}{\partial{\boldsymbol{x}}}\dfrac{\mathrm{d}\boldsymbol{x}}{\mathrm{d}t} +
\dfrac{\partial{f}}{\partial{\boldsymbol{\xi}}}\dfrac{\mathrm{d}\boldsymbol{\xi}}{\mathrm{d}t} \\ \\
&=\dfrac{\partial{f}}{\partial{t}}
    + \boldsymbol{\xi} \cdot \dfrac{\partial{f}}{\partial{\boldsymbol{x}}}
    + \frac{F}{\rho} \cdot \dfrac{\partial{f}}{\partial{\boldsymbol{\xi}}}
\end{aligned}
$$

where $F$ is the external force affecting the velocity, and $\rho$ is the density of the fluid. Using the common notation $\Omega(f) = \mathrm{d}f/\mathrm{d}t$, we get the _Boltzmann Equation_:

$$
\dfrac{\partial{f}}{\partial{t}}
    + \boldsymbol{\xi} \cdot \dfrac{\partial{f}}{\partial{\boldsymbol{x}}}
    + \frac{F}{\rho} \cdot \dfrac{\partial{f}}{\partial{\boldsymbol{\xi}}}
= \Omega(f)
$$

or

$$
\dfrac{\partial{f}}{\partial{t}}
    + \boldsymbol{\xi} \cdot \nabla_{\boldsymbol{x}}f
    + \frac{F}{\rho} \cdot \nabla_{\boldsymbol{\xi}}f = \Omega(f)
$$

where the first two terms represent the advection, the third term represents external forces affecting the particles, and the term on the right-hand-side is a source term representing the local redistribution due to internal collisions. Therefore, $\Omega(f)$ is called the collision operator.


### Lattice Boltzmann Equation 

The particle distribution function $f(\boldsymbol{x},\boldsymbol{\xi},t)$ is discretized into $f_i(\boldsymbol{x},t)$ which represents the density of particles with discrete velocity $\boldsymbol{c}_i$. The velocity-discretized distribution function can also be related to macroscopic properties by similar equations:

$$
\rho = \sum_i f_i
$$

$$
\rho \boldsymbol{u} = \sum_i \boldsymbol{c}_i f_i
$$

The Boltzmann equation can be discretized into the _Lattice Boltzmann Equation_:

$$
\dfrac{\partial{f_i}}{\partial{t}}
    + \boldsymbol{c_i} \cdot \dfrac{\partial{f_i}}{\partial{\boldsymbol{x}}}
= \Omega_i + F_i
$$

where the right-hand-side terms are the collision operator and external force term.

The collision step

$$
\begin{aligned}
    f_i^\star(\boldsymbol{x}, t)
    &=f_i(\boldsymbol{x}, t) + (\Omega_i + F_i)\Delta{t}
\end{aligned}
$$

The streaming step

$$
f_i(\boldsymbol{x} + \boldsymbol{c}_i\Delta t, t + \Delta t)=
f_i^\star(\boldsymbol{x}, t)
$$
