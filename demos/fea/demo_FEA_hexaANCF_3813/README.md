# demo_FEA_hexaANCF_3813

This Project Chrono program **[demo_FEA_hexaANCF_3813.cpp](./demo_FEA_hexaANCF_3813.cpp)** simulates the transient deformation of a thin cantilevered plate under gravity using the finite element method.

The plate measures $1 \times 1 \times 0.05$ m and is discretised into $4 \times 4 \times 1$ eight-node ANCF brick elements (`ChElementHexaANCF_3813`), giving 50 nodes with three translational degrees of freedom each. All ten nodes on the face $x = 0$ are clamped, leaving 120 unconstrained degrees of freedom.

The material is linear isotropic, with density 500 kg/m³, Young’s modulus $2.1 \times 10^5$ Pa and Poisson’s ratio 0.3. This very soft material should produce large deflections. The Mooney–Rivlin option is disabled and Rayleigh damping is zero. Enhanced Assumed Strain (EAS) parameters, initially zero, are used to mitigate element locking. Gravity acts along negative $z$, normal to the plate.

Time integration uses the implicit Hilber–Hughes–Taylor (HHT) scheme with $\alpha = -0.2$, which introduces numerical damping of spurious high-frequency modes. The step size is 0.004 s, with up to 100 nonlinear iterations per step and an absolute tolerance of $10^{-3}$.

Linear systems are solved by diagonally preconditioned MINRES, limited to 1000 iterations with a tolerance of $10^{-10}$.

The simulation advances one step per rendered frame until the visualisation window closes. It performs no quantitative validation or result export.

<img src="./fig_1.svg" width="100%">

