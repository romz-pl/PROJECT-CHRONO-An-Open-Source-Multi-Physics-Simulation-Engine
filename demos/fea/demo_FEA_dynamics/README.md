# demo_FEA_dynamics


This C++ program **[demo_FEA_dynamics.cpp](./demo_FEA_dynamics.cpp)** uses Project Chrono to demonstrate transient finite element dynamics through five selectable tests: a single spring-damper, a single bar, a stiff damped spring for comparison with the bar, a four-node corotational tetrahedron, and a two-bar chain.

Each test builds a `ChSystemSMC` containing a mesh of nodes with three translational degrees of freedom. Node constraints to a fixed body impose the boundary conditions. Motion is excited by initial displacements, applied forces or both. Gravity is never explicitly disabled, so the library defaults apply.

Time integration is implicit. Tests 1 and 4 use linearised implicit Euler, which performs one linearised solve per step, while the others use iterative implicit Euler. Step sizes are $0.01$ s or $0.001$ s, over durations from $0.1$ to $2$ s.

Linear systems are solved by MINRES with a tolerance of $10^{-12}$ and 40 to 200 iterations. Tests 2 and 5 explicitly enable diagonal preconditioning.

Test 3 matches the bar of test 2: $k = EA/L = 20\,000$ N/m, nodal mass $0.1$ kg and damping $c = 200$ N s/m.

Note that implicit Euler introduces numerical damping, so amplitude decay in the undamped test 1 is a discretisation artefact. Results are printed as nodal positions, without automated error checks or convergence studies.


<img src="./fig_1.svg" width="100%">

