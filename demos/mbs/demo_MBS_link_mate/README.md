# demo_MBS_link_mate


This program **[demo_MBS_link_mate.cpp](./demo_MBS_link_mate.cpp)** shows why the constraint tangent stiffness matrix $K_c$ of `ChLinkMateGeneric` joints matters in static and eigenvalue analysis. It offers two multibody test cases: a single pendulum and an anchor chain of rigid links suspended between two walls.

**Statics.** Full assembly is followed by nonlinear static analysis, using the Pardiso MKL sparse direct solver. For the chain, the computed equilibrium is exported alongside the analytical catenary

$$
z(x) = a\cosh\left(\frac{x - x_0}{a}\right) + z_0, \qquad a = \frac{T_0}{\mu g}
$$

where $T_0$ is the mean horizontal reaction and $\mu$ the mass per unit length.

**Modal analysis.** The linearised constrained system is cast as a generalised eigenproblem $Av = \lambda Ev$:

$$
A = 
\begin{bmatrix} 
0 & I & 0 \\ 
-K & -R & -C_q^T \\ 
-C_q & 0 & 0 
\end{bmatrix}, 
\qquad 
E = 
\begin{bmatrix} 
I & 0 & 0 \\ 
0 & M & 0 \\ 
0 & 0 & 0 
\end{bmatrix}
$$

It is solved densely with Eigen's QZ-based solver. Infinite or very large eigenvalues are discarded, and the rest are sorted by imaginary part. The pendulum's theoretical frequency, $\sqrt{g/L}$, is printed for comparison.

**Dynamics.** The chain is integrated with the implicit HHT scheme ($\alpha = -0.2$, $\Delta t = 0.01$ s, 100 s), updating the Jacobian every iteration. Loads along $+x$, $+y$ and $-z$ act for 5 s, then free vibration follows. The equilibrium state is restored between runs.

<img src="./fig_1.svg" width="100%">

