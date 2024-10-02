

## Equilibrium distribution function

The deviation of the particle velocity from the flow velocity is defined as the _relative velocity_ or _thermal velocity_ as $\boldsymbol{v}$:

$$
\boldsymbol{v}(\boldsymbol{x},t)=
\boldsymbol{\xi}(\boldsymbol{x},t)-
\boldsymbol{u}(\boldsymbol{x},t)
$$

When the fluid has been left alone for sufficiently long, we may assume that the distribution function $f$ will reach an equilibrium distribution $f^\mathrm{eq}$. Since collisions conserves mass, momentum, and energy, the $f^\mathrm{eq}$ should have the same moments of density and energy as $f$.

The equilibrium velocity distribution can be found to be

$$
f^\mathrm{eq}(\boldsymbol{v})=
\frac {\rho}{(2\pi RT)^{d/2}}
\exp\left(
   \frac{ -\boldsymbol{v}^{2}}{2RT}
\right)
$$

where $R=k_B/m$ is the gas constant given by the Boltzmann constant $k_B$ and the mass of the particle $m$ , $T$ is the temperature, and $d$ is the the number of spatial dimensions. This equilibrium distribution, which is a special Gaussian distribution, is known as the _Maxwell-Boltzmann velocity distribution_.


The corresponding Maxwell-Boltzmann speed distribution is

$$
f^\mathrm{eq}(|\boldsymbol{v}|)=
4\pi|\boldsymbol{v}|^2
\frac{\rho}{(2\pi RT)^{d/2}}
\exp\left(
   \frac{ -|\boldsymbol{v}|^2}{2RT}
\right)
$$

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

where $\gamma$ is the adiabatic index that depends on the type of the fluid molecule.


## Discretized equilibrium distribution

Denote $c_s=\sqrt{RT}$ as the _lattice speed of sound_ ($\neq$ the speed of sound $\sqrt{\gamma RT}$). The Mach number is defined as $\mathrm{Ma} = u/c_s=u/\sqrt{RT}$.

Thus, for $\mathrm{Ma}\ll 1$, we can take the taylor series expansion of the Maxwell-Boltzmann velocity distribution and neglect the terms with orders higher than $\mathcal{O}(\mathrm{Ma}^2)$. It gives

$$
f^\mathrm{eq}=
{\frac {\rho}{\left(2\pi c_s^2\right)^{d/2}}}\exp\left(\frac{\boldsymbol{\xi}^{2}}{-2c_s^2}\right)
 \left[
    1 + \dfrac{\boldsymbol{u}\cdot \boldsymbol{\xi}}{c_s^2}
    + \frac{(\boldsymbol{u}\cdot \boldsymbol{\xi})^2}{2c_s^4}
    - \frac{\boldsymbol{u}\cdot\boldsymbol{u}}{2c_s^2}
\right]
$$

Now replace $\boldsymbol{\xi}$ with $\boldsymbol{c_i}$，we will arrive at

$$
f_i^\mathrm{eq}=\rho{w_i}
 \left[
    1 + \dfrac{\boldsymbol{u}\cdot \boldsymbol{c_i}}{c_s^2}
    + \frac{(\boldsymbol{u}\cdot \boldsymbol{c_i})^2}{2c_s^4}
    - \frac{\boldsymbol{u}\cdot\boldsymbol{u}}{2c_s^2}
\right]
$$

where $w_i$ are weighting coefficients associated with the discrete velocity. The weights for D2Q9 lattice model are:

$$
\begin{cases}
    w_0=4/9 \\
    w_1=w_2=w_3=w_4=1/9 \\
    w_5=w_6=w_7=w_8=1/36
\end{cases}
$$

It can further simply to

$$
f_i^\mathrm{eq}(\boldsymbol{x}, t)= w_i \rho + w_i \rho_0 \left[
    \dfrac{\boldsymbol{u}\cdot \boldsymbol{c}_i}{c_s^2}
    + \frac{(\boldsymbol{u}\cdot \boldsymbol{c}_i)^2}{2c_s^4}
    - \frac{\boldsymbol{u}\cdot\boldsymbol{u}}{2c_s^2}
\right]
$$

where $\rho_0$ is the rest state density. This simplification is hold for low Ma conditions.

For D2Q9,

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
    &f_8^\mathrm{eq}= \frac{\rho}{26}\left[1+3(u_x-u_y)+3(u_x^2+u_y^2)-9u_xu_y \right]\\
\end{aligned}
$$

