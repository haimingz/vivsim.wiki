## Multi-direct forcing immersed boundary method

The multi-direct forcing method is adopted in this study to calculate the forcing term. In each time step, we first calculate the uncorrected fluid velocity by

$$
\boldsymbol{u} = \sum_{i} f_i \boldsymbol{c}_i.
$$

Then, the algorithm iteratively corrects the fluid velocity field to satisfy the no-slip boundary condition. In the $m$-th iteration, the calculation is performed as follows:

Step 1: Interpolate the Eulerian fluid velocity to the Lagrangian boundary by

$$
\boldsymbol{u}_b^{(m)} = \sum_{\boldsymbol{x}} \boldsymbol{u}^{(m)} \delta\left(\boldsymbol{x} - \boldsymbol{r}_j^{(m)}\right)\Delta{x}^2.
$$

where $\delta = \phi(x)\phi(y)/\Delta{x}^2$ is the kernel function in 2D with $\phi(x)$ being the 1D delta function. For example, a range-3 delta function is given by

$$
\phi(x) =
\begin{cases}
\frac{1}{3}\left(1+\sqrt{1-3x^2}\right) & 0 \leq |x| \leq \frac{1}{2}\Delta{x} \\
\frac{1}{6}\left(5-3|x|-\sqrt{-3(1-|x|)^2+6|x|}\right) & \frac{1}{2}\Delta{x} \leq |x| \leq \frac{3}{2}\Delta{x} \\
0 & |x| \geq \frac{3}{2}\Delta{x}
\end{cases}.
$$

Step 2: Calculate the correction force by

$$
\boldsymbol{F}_b^{(m)} = \frac{2\rho}{\Delta{t}}[\dot{\boldsymbol{r}}^{(m)} - \boldsymbol{u}_b^{(m)}].
$$

where $\dot{\boldsymbol{r}}$ is the velocity of the solid boundary.

Step 3: Spread the correction force to the Eulerian fluid nodes by

$$
\boldsymbol{F}^{(m)} = \sum_{j} \boldsymbol{F}_b^{(m)} \delta\left(\boldsymbol{x} - \boldsymbol{r}^{(m)}_j\right)\Delta{x}^2.
$$

Step 4: Calculate the corrected fluid velocity by

$$
\boldsymbol{u}^{(m+1)} = \boldsymbol{u}^{(m)} + \frac{\boldsymbol{F}^{(m)}\Delta{t}}{2\rho}.
$$

Step 5: Repeat steps 2-4 until the correction force is sufficiently small or the maximum iteration number is reached. 

The final correction force is given by

$$
\boldsymbol{F} = \sum_m \boldsymbol{F}^{(m)}.
$$

The hydrodynamic force exerted on the solid is calculated by

$$
\boldsymbol{F}' = -\sum_j\sum_m \boldsymbol{F}_b^{(m)}(\boldsymbol{r}_j) \Delta{s}
$$

where $\Delta{s}$ is the arc length of the Lagrangian boundary segment.
 
It should be noted that this hydrodynamic force includes the forces from both external and internal fluid. Therefore, additional treatment is needed to exclude the effect of internal fluid. 