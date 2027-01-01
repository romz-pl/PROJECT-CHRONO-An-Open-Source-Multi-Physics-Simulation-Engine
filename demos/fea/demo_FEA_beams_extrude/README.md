# demo_FEA_beams_extrude


This Project Chrono demo **[demo_FEA_beams_extrude.cpp](./demo_FEA_beams_extrude.cpp)** simulates a thin wire (10 mm diameter) being continuously extruded at 0.08 m/s into two counter-rotating lobed gears, coupling finite element analysis with multibody dynamics.

The wire is discretised with first-order isogeometric (IGA) Cosserat beam elements, 15 mm long, capturing large displacements and rotations, axial, shear, bending and torsional deformation. The section model combines linear elasticity, linear damping and lumped plasticity, with ramp functions defining the bending and torsional yield behaviour.

Contact uses the smooth (penalty) method: a Hooke spring-dashpot law with explicit normal and tangential stiffness (350), damping (25) and friction (0.2). Bullet performs collision detection, representing the beam as a cloud of spheres at its nodes, with radius 15% larger than the wire's. Since these spheres do not overlap along a straight element, small contact gaps remain.

The gears are rigid bodies driven by speed-controlled motor constraints at ±0.18 rad/s. Gravity acts on bodies but is disabled for the beam mesh.

Time integration uses a fixed 0.2 ms step, with Intel MKL PARDISO solving the sparse linear systems. Its sparsity pattern is locked for efficiency and explicitly refreshed whenever extrusion adds elements, changing the system's topology. Irrlicht renders every step, visualising bending moment $M_z$.

<img src="./fig_1.svg" width="100%">
