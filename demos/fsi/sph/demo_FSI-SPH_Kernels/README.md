# demo_FSI-SPH_Kernels

This program **[demo_FSI-SPH_Kernels.cpp](./demo_FSI-SPH_Kernels.cpp)** checks four smoothing kernels used in Smoothed Particle Hydrodynamics (SPH): quadratic, cubic spline, quintic spline and Wendland. In SPH, a field and its derivatives are approximated by weighted sums over neighbouring particles, so the kernel $W(r,h)$ directly affects accuracy and stability.

With smoothing length $h=1$, the program samples each kernel and its gradient at $N=501$ points on $[0,3h]$, covering the widest (quintic) support. Gradients are evaluated along the x-axis, giving the radial derivative $\partial W/\partial r$. If Chrono's postprocessing module is enabled, Gnuplot scripts compare the kernel shapes and slopes.

The main numerical test is the normalisation condition:

$$
\int_{\mathbb{R}^3} W(\lVert \mathbf{x} \rVert , h) dV = 1
$$

Exploiting radial symmetry, the code integrates over one octant using a uniform Riemann sum with spacing $\Delta=3h/500$, then multiplies by eight. This requires about 126 million points per kernel, in a serial triple loop.

One limitation: nodes on the octant's symmetry planes receive full weight. This introduces an $O(\Delta)$ positive bias, expected to be about 1%. Midpoint sampling or trapezoidal weights would reduce the error to second order or better. A one-dimensional radial integral of $4\pi r^2W(r)$ would be far cheaper.


<img src="./fig_1.svg" width="100%">

