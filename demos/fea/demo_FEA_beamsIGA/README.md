# demo_FEA_beamsIGA

This program **[demo_FEA_beamsIGA.cpp](./demo_FEA_beamsIGA.cpp)** demonstrates nonlinear finite element analysis of 3D beams using isogeometric analysis (IGA). B-spline basis functions discretise Cosserat rods, which capture bending, torsion, stretching and shear. A menu selects one of four cases:

1. **Cantilever:** a linear static solve with 64 cubic spans under a tip load. The relative error in tip deflection is computed against the analytical Timoshenko solution.
2. **Curved beam:** a cubic B-spline rod carrying a rigid box, integrated dynamically under gravity.
3. **Cyclic plasticity:** a sinusoidal linear motor drives the beam tip. Isotropic yield limits and kinematic hardening produce history-dependent behaviour; strain, stress, stiffness and motor force are logged.
4. **Jeffcott rotor:** a hollow steel shaft with 20 linear spans and a mid-span flywheel offset by 0.05 m. A static solve precedes time stepping at 2 ms while the motor ramps from 0 to 48, then 72 rad/s, exciting unbalance response.

Although MINRES is configured, the defined `USE_MKL` macro replaces it with the direct Pardiso MKL solver. The HHT settings apply only if an HHT integrator is active; its selection is commented out, so the default time stepper is used.

A low-level element construction example, `MakeAndRunDemo0`, is defined but never called.

<img src="./fig_1.svg" width="100%">
