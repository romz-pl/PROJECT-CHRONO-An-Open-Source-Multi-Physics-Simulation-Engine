# demo_FEA_ffrf_substructuring

This program **[demo_FEA_ffrf_substructuring.cpp](./demo_FEA_ffrf_substructuring.cpp)** examines how accurately a chain of linear reduced-order bodies captures geometric stiffening. The test case is the buckling of a clamped 1 m steel column, compared with Euler's load $P_E = \pi^2 EI / (4L^2)$.

The column is discretised into 32 Euler beam elements and split into 1, 2, 4 or 8 floating-frame-of-reference bodies. Each piece is reduced independently, retaining both end nodes (including rotations) and four fixed-interface modes. Fixed links join adjacent pieces and clamp the base.

Buckling is estimated through nonlinear statics rather than eigenanalysis, because the reduced body's iteration matrix is a modified Newton matrix, not the full prestressed tangent. Under a small lateral force, $10^{-4} P_E$, the axial load $P$ is ramped from $0$ to $0.8 P_E$, with each solve starting from the previous equilibrium. Tip stiffness $k(P)$ is force divided by deflection. A least-squares cubic is fitted to $k(P)/k(0)$ using column-pivoted Householder QR, and Newton iteration finds its extrapolated zero.

A single body overestimates the critical load by about 22%, since its linear model omits bending-induced shortening. Splitting recovers this effect through relative frame rotations, with asymptotic error $\pi^2 / (48 N^2)$ for $N$ bodies.

Numerical safeguards include tight convergence tolerances and a sparse direct solver (Pardiso MKL or SparseLU). SparseQR was rejected because it left excessive constraint violations.

<img src="./fig_1.svg" width="100%">

