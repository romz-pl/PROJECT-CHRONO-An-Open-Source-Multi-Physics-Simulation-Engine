# demo_FEA_cosimulate_load

This Project Chrono demo **[demo_FEA_cosimulate_load.cpp](./demo_FEA_cosimulate_load.cpp)** couples structural dynamics with an external force solver, simulated here by a local function.

Two wheels are modelled: a deformable tyre, discretised with linear corotational tetrahedra from an Abaqus mesh, and a 200 kg rigid body carrying a surface triangle mesh. The elastic material has $E = 3$ MPa, $\nu = 0.4$, $\rho = 1000$ kg/m³ and stiffness-proportional Rayleigh damping $\beta = 0.004$.

Time integration uses linearised implicit Euler with $\Delta t = 5$ ms. Linear systems are solved by MINRES with diagonal preconditioning, warm starting, at most 40 iterations and a tolerance of $10^{-10}$. The iteration cap may stop the solver before that tolerance is reached.

After each step, surface positions and velocities are exported. For every vertex below the plane $y = 0$, a penalty spring-damper force is computed:

$$
F_y = \max\left(0,\; -k\,y - c\,\dot{y}\right), \quad k = 10^4\ \text{N/m}, \quad c = 20\ \text{N s/m}
$$

These forces act during the next step. The coupling is therefore staggered and explicit, without subiterations. Although the structural integrator is implicit, the lagged contact forces can restrict the stable time step, particularly for stiff penalties or light nodes.

Gravity is included. Although an SMC system and contact material are declared, the ground interaction comes entirely from the external penalty model.

<img src="./fig_1.svg" width="100%">

