# demo_FEA_ffrf_ladder

This Project Chrono program **[demo_FEA_ffrf_ladder.cpp](./demo_FEA_ffrf_ladder.cpp)** simulates a 6 m × 0.9 m steel C-channel ladder frame under gravity, as one front corner is slowly lifted.

**Discretisation.** Two rails and four cross members are modelled with Euler beam finite elements. Shear-centre offsets and warping are neglected, which may limit torsional accuracy for open C-sections.

**Model reduction.** The mesh is reduced using a floating frame of reference formulation (FFRF). The basis retains four boundary nodes, eight fixed-interface modes and additional gravity shapes, preserving static response to distributed self-weight. Mean-axis conditions separate rigid-body motion from elastic deformation.

**Supports.** Four vertical linear springs (367–429 kN/m) provide position-dependent forces with an analytical stiffness Jacobian. Three scalar constraints suppress horizontal translation and yaw.

**Solution.** The right-front spring anchor rises to 30 mm in 12 increments. Including the initial state, 13 nonlinear static equilibria are solved, using up to 40 iterations each and a sparse QR linear solver. Inertial transients and damping effects are therefore excluded.

**Post-processing.** Each step reports frame twist (the difference between front and rear roll angles) and the four spring loads. Full-mesh displacements are recovered from reduced coordinates outside the solve. At the initial and final states, midspan rail forces and moments are also printed, showing how lifting redistributes internal loads.

<img src="./fig_1.svg" width="100%">

