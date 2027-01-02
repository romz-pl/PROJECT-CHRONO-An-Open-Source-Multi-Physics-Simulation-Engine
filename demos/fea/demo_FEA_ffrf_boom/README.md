# demo_FEA_ffrf_boom

This program **[demo_FEA_ffrf_boom.cpp](./demo_FEA_ffrf_boom.cpp)** simulates a free-floating spacecraft bus (4 kg) rotating an 8 m flexible boom through $\pi/2$, without gravity.

**Model.** The boom is meshed with 24 Euler beam elements, then reduced using a floating frame of reference formulation (FFRF), retaining 16 modes with end-node boundary degrees of freedom. Mean axes separate elastic deformation from rigid motion. Modal damping of 1% applies only to deformation.

**Excitation.** A rotational motor imposes a cycloidal angle profile:

$$
\theta(t)=\frac{\pi}{2}\left(u-\frac{\sin 2\pi u}{2\pi}\right),\quad u=\frac{t}{T_s}
$$

Velocity and acceleration vanish at both ends, limiting residual vibration. The slew lasts $T_s=6P$, where $P \approx 1.14$ s is the period of the first coupled elastic mode (hard-coded frequency). A $10P$ coast follows.

**Integration.** HHT with $\alpha=0$ (equivalent to the trapezoidal Newmark scheme) adds no numerical damping. The fixed step is $P/240$, totalling 3840 steps. Nonlinear iterations use tight tolerances and update the Jacobian every iteration. Linear systems are solved by PARDISO MKL if available, otherwise sparse QR.

**Initialisation and diagnostics.** Consistent initial accelerations and reactions are assembled first. Every $2P$, the program prints bus angle, relative tip deflection and total angular momentum about the system mass centre. Momentum should remain near zero, providing a useful accuracy check.

<img src="./fig_1.svg" width="100%">
