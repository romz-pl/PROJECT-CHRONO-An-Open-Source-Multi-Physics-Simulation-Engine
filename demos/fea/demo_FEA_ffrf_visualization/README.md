# demo_FEA_ffrf_visualization

This Project Chrono program **[demo_FEA_ffrf_visualization.cpp](./demo_FEA_ffrf_visualization.cpp)** simulates two flexible bodies using the floating frame of reference formulation (FFRF): a moving frame carries the large rigid-body motion, while small elastic deformations are expanded in a reduced basis, $u \approx \Phi q$.

**Model reduction**

- The 2 m steel arm consists of 720 four-node tetrahedra, clamped at its root face and reduced using 12 modes.
- The 8 m boom comprises 24 Euler beam elements, with both end nodes (including rotations) as boundary nodes, and 8 modes.

Both models receive 2% modal damping.

**Dynamics and time integration**

The constrained equations form a differential-algebraic system. Motors impose cycloidal quarter turns in opposite directions (arm: 0.6 s; boom: 3 s), giving zero angular velocity and acceleration at both ends. Gravity is disabled, so deformation arises from the motion itself.

An acceleration-level assembly first computes consistent initial accelerations and reactions. Implicit HHT integration ($\alpha = -0.1$) then advances the system with a fixed 1 ms step, mildly damping high frequencies. Linear systems are solved by sparse LU factorisation.

**Output**

Ten time steps are computed per rendered frame. The visualisation shows quantities such as von Mises stress (tetrahedra) or bending moment (beams).

**Caveat**

Linear tetrahedra are overly stiff in bending, so this coarse arm mesh probably overestimates natural frequencies. A mesh convergence study is advisable.

<img src="./fig_1.svg" width="100%">

