# demo_PERI_benchmark

This Project Chrono demo **[demo_PERI_benchmark.cpp](./demo_PERI_benchmark.cpp)** simulates deformable solids with bond-based peridynamics, a nonlocal particle method in which nodes interact through bonds within a finite horizon, typically $1.7\,\Delta x$. Fracture therefore arises through bond failure, without remeshing.

Six scenarios cover cantilever compression, torsion, pre-cracked bending and twisting, sphere impact (implicit and explicit materials), and peristaltic pumping in a tube. The compression and torsion tests can also run finite element references, using $12 \times 6 \times 6$ co-rotational hexahedra and the direct PARDISO solver.

Two peridynamic formulations appear. The explicit one (`ChMatterPeriBB`) evaluates bond forces directly and generally needs small time steps. The implicit one (`ChMatterPeriBBimplicit`) treats bonds as constraints, permitting larger steps and handling fractured bonds through complementarity (compression only). These are usually solved by projected successive over-relaxation (PSOR), with warm starting and, for implicit cases, diagonal preconditioning. Iteration limits range from 2 to 550, so accuracy differs considerably. In the torsion case, PARDISO subsequently replaces the configured PSOR solver.

Contact uses Bullet collision detection, and several cases export results for Blender.

As written, `main` runs only the peristaltic test: about 10,800 nodes, $\Delta t = 0.001$ ms, 3 ms duration and 20 PSOR iterations, with rollers squeezing the tube through contact.

<img src="./fig_1.svg" width="100%">
