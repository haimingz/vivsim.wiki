

## Boltzmann Equation

The key variable in Boltzmann equation is the distribution function $f(\boldsymbol{x},\boldsymbol{\xi},t)$, which represents the density of particle mass with velocity $\boldsymbol{\xi}=(\xi_x,\xi_y,\xi_z)$ at position $\boldsymbol{x}=(x, y,z)$ and time $t$. 

The total derivative of the distribution function, by definition, can be expressed as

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

where $F$ is the external force affecting the velocity, and $\rho$ is the density of the fluid. Using the common notation $\Omega(f) = \mathrm{d}f/\mathrm{d}t$ for internal effects (i.e. collisions), we get the _Boltzmann Equation_:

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

where the first two terms represent the advection, the third term represents external forces affecting the particles, and the term on the right-hand-side is a source term representing the local redistribution due to internal collisions. 


## Lattice Boltzmann Equation 

LBM discretize the Boltzmann equation into the _Lattice Boltzmann Equation_:

$$\tag{1}
\dfrac{\partial{f_i}}{\partial{t}}
    + \boldsymbol{c_i} \cdot \dfrac{\partial{f_i}}{\partial{\boldsymbol{x}}}
= \Omega_i + S_i
$$

where the particle distribution function $f(\boldsymbol{x},\boldsymbol{\xi},t)$ is discretized into $f_i(\boldsymbol{x},t)$, representing the density of particles with discrete velocity $\boldsymbol{c}_i$. For D2Q9, the velocity set is 

<p align="center">
    <img src ="figures/velocity_d2q9.drawio.svg" width=400/>
</p>


The right-hand-side terms of eq (1) are the collision operator and external force term.

The collision step can be expressed as

$$
\begin{aligned}
    f_i^\star(\boldsymbol{x}, t)
    &=f_i(\boldsymbol{x}, t) + (\Omega_i + S_i)\Delta{t}
\end{aligned}
$$

The streaming step can be expressed as

$$
f_i(\boldsymbol{x} + \boldsymbol{c}_i\Delta t, t + \Delta t)=
f_i^\star(\boldsymbol{x}, t)
$$

## Lattice Units

LB simulations are mostly performed in “lattice units” where all physical parameters are represented by dimensionless numbers. It is very common and recommended to set $\Delta{x}=1$, $\Delta{t}=1$, and $\rho_0=1$ in the lattice units.

## Collision Operators

### Equilibrium distribution

When the fluid has been left alone for sufficiently long, we may assume that the distribution function $f$ will reach an equilibrium distribution $f^\mathrm{eq}$. The expression of the collision operators are deeply related to the equilibrium distribution.

The deviation of the particle velocity from the flow velocity is defined as the _relative velocity_ or _thermal velocity_ as $\boldsymbol{v}$:

$$
\boldsymbol{v}(\boldsymbol{x},t)=
\boldsymbol{\xi}(\boldsymbol{x},t)-
\boldsymbol{u}(\boldsymbol{x},t)
$$

In equilibrium state, the relative velocity distribution should be

$$
f^\mathrm{eq}(\boldsymbol{v})=
\frac {\rho}{(2\pi RT)^{d/2}}
\exp\left(
   \frac{ -\boldsymbol{v}^{2}}{2RT}
\right)
$$

where $R=k_B/m$ is the gas constant given by the Boltzmann constant $k_B$ and the mass of the particle $m$ , $T$ is the temperature, and $d$ is the the number of spatial dimensions. This equilibrium distribution is a special Gaussian distribution known as the _Maxwell-Boltzmann velocity distribution_.


The corresponding Maxwell-Boltzmann speed distribution is

$$
f^\mathrm{eq}(|\boldsymbol{v}|)=
4\pi|\boldsymbol{v}|^2
\frac{\rho}{(2\pi RT)^{d/2}}
\exp\left(
   \frac{ -|\boldsymbol{v}|^2}{2RT}
\right)
$$
<!-- 
The most probable particle speed is

$$
v_p = \sqrt{2RT}
$$

The mean square speed, which corresponds to the speed of a particle with average kinetic energy, can be found as

$$
v_\mathrm{rms} = \sqrt{3RT}
$$

The speed of sound in the fluid is

$$
c = \sqrt{\gamma{RT}}
$$

where $\gamma$ is the adiabatic index that depends on the type of the fluid molecule. -->



Denote $c_s=\sqrt{RT}$ as the _lattice speed of sound_. The Mach number is defined as $\mathrm{Ma} = u/c_s=u/\sqrt{RT}$. Thus, for $\mathrm{Ma}\ll 1$, we can take the taylor series expansion of the Maxwell-Boltzmann velocity distribution and neglect the terms with orders higher than $\mathcal{O}(\mathrm{Ma}^2)$. It gives

$$
f^\mathrm{eq}=
{\frac {\rho}{\left(2\pi c_s^2\right)^{d/2}}}\exp\left(\frac{\boldsymbol{\xi}^{2}}{-2c_s^2}\right)
 \left[
    1 + \dfrac{\boldsymbol{u}\cdot \boldsymbol{\xi}}{c_s^2}
    + \frac{(\boldsymbol{u}\cdot \boldsymbol{\xi})^2}{2c_s^4}
    - \frac{\boldsymbol{u}\cdot\boldsymbol{u}}{2c_s^2}
\right]
$$

### Discretized equilibrium distribution

Now replace $\boldsymbol{\xi}$ with $\boldsymbol{c_i}$，we will arrive at

$$
f_i^\mathrm{eq}=\rho{w_i}
 \left[
    1 + \dfrac{\boldsymbol{u}\cdot \boldsymbol{c_i}}{c_s^2}
    + \frac{(\boldsymbol{u}\cdot \boldsymbol{c_i})^2}{2c_s^4}
    - \frac{\boldsymbol{u}\cdot\boldsymbol{u}}{2c_s^2}
\right]
$$

where $w_i$ are weighting coefficients associated with the discrete velocity. For low Ma conditions, it can further simply to

$$
f_i^\mathrm{eq}(\boldsymbol{x}, t)= w_i \rho + w_i \rho_0 \left[
    \dfrac{\boldsymbol{u}\cdot \boldsymbol{c}_i}{c_s^2}
    + \frac{(\boldsymbol{u}\cdot \boldsymbol{c}_i)^2}{2c_s^4}
    - \frac{\boldsymbol{u}\cdot\boldsymbol{u}}{2c_s^2}
\right]
$$

where $\rho_0$ is the rest state density. 


The weights for D2Q9 lattice model are:

$$
\begin{cases}
    w_0=4/9 \\
    w_1=w_2=w_3=w_4=1/9 \\
    w_5=w_6=w_7=w_8=1/36
\end{cases}
$$

And the expression of $f^\mathrm{eq}$ reads explicitly (in common lattice units) as

$$
\begin{aligned}
    &f_0^\mathrm{eq}= \frac{4\rho}{9}\left[1-1.5u_x^2-1.5u_y^2 \right]\\
    &f_1^\mathrm{eq}= \frac{\rho}{9} \left[1+3u_x+3u_x^2-1.5u_y^2 \right]\\
    &f_2^\mathrm{eq}= \frac{\rho}{9} \left[1+3u_y+3u_y^2-1.5u_x^2 \right]\\
    &f_3^\mathrm{eq}= \frac{\rho}{9} \left[1-3u_x+3u_x^2-1.5u_y^2 \right]\\
    &f_4^\mathrm{eq}= \frac{\rho}{9} \left[1-3u_y+3u_y^2-1.5u_x^2 \right]\\
    &f_5^\mathrm{eq}= \frac{\rho}{36}\left[1+3(u_x+u_y)+3(u_x^2+u_y^2)+9u_xu_y \right]\\
    &f_6^\mathrm{eq}= \frac{\rho}{36}\left[1-3(u_x-u_y)+3(u_x^2+u_y^2)-9u_xu_y \right]\\
    &f_7^\mathrm{eq}= \frac{\rho}{36}\left[1-3(u_x+u_y)+3(u_x^2+u_y^2)+9u_xu_y \right]\\
    &f_8^\mathrm{eq}= \frac{\rho}{36}\left[1+3(u_x-u_y)+3(u_x^2+u_y^2)-9u_xu_y \right]\\
\end{aligned}
$$

### Collision operators

#### Single relaxation time model 

The most basic collision model is the _Single Relaxation Time (SRT)_ model, or _BGK model_.

The collision term can nevertheless be seen as a rate of variation, corresponding to a relaxation towards the equilibrium distribution. Thus, a reasonable approximation of this collision factor can be established:

$$
\Omega_\mathrm{BGK}(f) = -\frac{1}{\tau} (f-f^\mathrm{eq})
$$

where time constant $\tau$ is the relaxation time, which determines the speed of this equilibration. 

The relaxation time $\tau$ is related to the kinematic shear viscosity $\nu$ as

$$
\nu = c_s^2(\tau-\frac{1}{2}), \qquad \tau=\frac{1}{2} + \frac{\nu}{c_s^2}
$$

For D2Q9, $c_s=\frac{1}{\sqrt{3}}\frac{\Delta{x}}{\Delta{t}}$.

#### Multiple relaxation time model 


The multiple relaxation time (MRT) model is more stable than the SRT model. It is given by
$$
\Omega_i = -\boldsymbol{M}^{-1} \boldsymbol{S} \boldsymbol{M} (f - f^{eq})
$$
where $\boldsymbol{M}$ is the transformation matrix from the discrete velocity space to the moment space, and $\boldsymbol{S}$ is the relaxation rates matrix controls how the distribution relaxes to the equilibrium distribution.

Normally, the transformation matrix is given by

$$
		\boldsymbol{M} = \begin{bmatrix}
		1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
		-4 & -1 & -1 & -1 & -1 & 2 & 2 & 2 & 2 \\
		4 & -2 & -2 & -2 & -2 & 1 & 1 & 1 & 1 \\
		0 & 1 & 0 & -1 & 0 & 1 & -1 & -1 & 1 \\
		0 & -2 & 0 & 2 & 0 & 1 & -1 & -1 & 1 \\
		0 & 0 & 1 & 0 & -1 & 1 & 1 & -1 & -1 \\
		0 & 0 & -2 & 0 & 2 & 1 & 1 & -1 & -1 \\
		0 & 1 & -1 & 1 & -1 & 0 & 0 & 0 & 0 \\
		0 & 0 & 0 & 0 & 0 & 1 & -1 & 1 & -1
	\end{bmatrix}.
$$

The relaxation rates matrix $\boldsymbol{S}$ is determined as $\boldsymbol{S} = \mathrm{diag}(1,1.4,1.4,1,1.2,1,1.2, \Delta{t}/\tau,\Delta{t}/\tau)$.

## Force term

The force term

$$
S_i(\boldsymbol{x}, t) = \left(1-\frac{\Delta{t}}{2{\tau}}\right)F_i(\boldsymbol{x}, t)
$$

where 

$$
F_i = w_i\left[
    \frac{\boldsymbol{c}_{i}-\boldsymbol{u}}{c_s^2}+
    \frac{(\boldsymbol{c}_{i}\cdot\boldsymbol{u})\boldsymbol{c}_{i}}{c_s^4}
\right]\cdot\boldsymbol{F}
$$

in which $\boldsymbol{F}(\boldsymbol{x})$ is the force field.

For D2Q9 and in common lattice units,

$$
\begin{aligned}
    &F_0=F_x (-3u_x) + F_y (-3 u_y) \\
    &F_1=F_x (6u_x + 3) + F_y (3 u_y) \\
    &F_2=F_y (6u_y + 3) + F_x (3 u_x) \\
    &F_3=F_x (6u_x - 3) + F_y (-3 u_y) \\
    &F_4=F_y (6u_y - 3) + F_x (-3 u_x) \\
    &F_5=F_x (6u_x + 9 u_y + 3) + F_y (9 u_x + 6 u_y + 3) \\
    &F_6=F_x (6u_x - 9 u_y - 3) + F_y (-9 u_x + 6 u_y + 3) \\
    &F_7=F_x (6u_x + 9 u_y - 3) + F_y (9 u_x + 6 u_y - 3) \\
    &F_8=F_x (6u_x - 9 u_y + 3) + F_y (-9 u_x + 6 u_y - 3) \\
\end{aligned}
$$

## Mesoscopic and macroscopic properties

The distribution function $f$ determines the macroscopic fluid properties (but not the other way around). For instance, in the force-free Boltzmann equation, the macroscopic mass density $\rho$ can be found as

$$
\rho(\boldsymbol{x},t) =
\int f(\boldsymbol{x},\boldsymbol{\xi},t) \mathrm{d}^3 \boldsymbol{\xi}
$$

and the momentum density can be found as

$$
\rho(\boldsymbol{x},t)\boldsymbol{u}(\boldsymbol{x},t) =
\int \boldsymbol{\xi}f(\boldsymbol{x},\boldsymbol{\xi},t) \mathrm{d}^3\boldsymbol{\xi}
$$

where $\boldsymbol{u}$ is the macroscopic fluid velocity, $\mathrm{d}^3 \boldsymbol{\xi} = \mathrm{d}\xi_x\mathrm{d}\xi_y\mathrm{d}\xi_z$.

For the lattice Boltzmann equation, the velocity-discretized distribution function can also be related to macroscopic properties by similar equations:

$$
\rho = \sum_i f_i
$$

$$
\rho \boldsymbol{u} = \sum_i \boldsymbol{c}_i f_i
$$

Notice that the above expressions are valid for force-free conditions. When the system has external forces, the macroscopic velocity needs a force-related correction:

$$
\boldsymbol{u} =  \frac{1}{\rho}\sum_i f_i\boldsymbol{c_i} +  \frac{\boldsymbol{F}\Delta{t}}{2\rho}
$$
