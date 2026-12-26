# demo_PERI_implicit

This Project Chrono demo **[demo_PERI_implicit.cpp](./demo_PERI_implicit.cpp)** simulates a heavy sphere (radius 0.7 m, density 7000 kg/m³) striking a deformable, breakable block at 20.5 m/s under gravity.

The $3 \times 1.5 \times 3$ m block is discretised meshlessly using bond-based peridynamics. Nodes are spaced $h = 4/15$ m apart, with density 1000 kg/m³ and interaction horizon $\delta = 1.6h$. The material has bulk modulus 300 MPa, an implied Poisson ratio of 1/4 and Rayleigh stiffness damping $\beta = 0.001$.

Damage is stretch-based. Beyond 0.1, bonds fracture and act unilaterally. Beyond 0.3, they are removed and collision surfaces are generated. The adjacent code comments quote 0.001 and 0.003, contradicting the assigned values.

The implicit material formulation is intended to permit larger time steps than explicit peridynamics. The fixed step is $\Delta t = 2 \times 10^{-4}$ s. Contact uses Chrono's non-smooth (complementarity-based) framework with Bullet collision detection, friction coefficient 0.2 and 0.2 mm envelopes and margins.

The solver is projected successive over-relaxation (PSOR), capped at 10 iterations. This favours speed, but convergence may be poor for a stiff, highly coupled bond network, so results should be checked against iteration count, time step and resolution.

Irrlicht renders the simulation live, while data are exported to Blender every second step.


<img src="./fig_1.svg" width="100%">
