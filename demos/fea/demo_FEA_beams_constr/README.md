# demo_FEA_beams_constr

This Project Chrono demo **[demo_FEA_beams_constr.cpp](./demo_FEA_beams_constr.cpp)** simulates the transient, geometrically nonlinear dynamics of a crank-driven beam mechanism, apparently designed to study lateral buckling.

**Discretisation.** The horizontal 1 m aluminium strip, clamped at one end, uses isogeometric Cosserat beam elements: cubic basis functions over 32 spans. Its thin rectangular section ($100 \times 10$ mm) makes it susceptible to out-of-plane instability. A vertical link and a crank each use three Euler beam elements with circular sections.

**Coupling.** Constraints join the components: a spherical joint (strip to link), a revolute joint (link to crank) and a rigid connection (crank beam to crank body). A motor prescribes the crank angle, following a smooth cosine ramp from $0$ to $-\pi$ over 0.4 s, then holding at $\pi$, the same orientation.

**Time integration.** The implicit HHT scheme advances the system with a fixed 1 ms step, as adaptive step control is disabled. HHT provides controllable numerical damping of high-frequency modes. Intel MKL PARDISO, a sparse direct solver, handles the linear systems arising from the stiff, constrained equations.

**Buckling trigger and output.** A 0.1 mm out-of-plane offset of the linkage introduces an imperfection that breaks symmetry. Gravity is disabled for the mesh. For the first 0.4 s, the program records the midspan lateral displacement and angular velocity about the global $x$-axis.

<img src="./fig_1.svg" width="100%">

