# demo_MBS_collision_trimesh

This Project Chrono demo **[demo_MBS_collision_trimesh.cpp](./demo_MBS_collision_trimesh.cpp)** simulates 15 identical rigid triangle meshes (track shoes by default, or boxes) falling under gravity along $-y$ onto a fixed floor.

Contact is modelled with the non-smooth contact (NSC) formulation, which treats contacts as complementarity constraints rather than penalty forces. The fixed time step is $\Delta t = 5 \times 10^{-3}$ s. A compile-time alternative, smooth contact (SMC), uses compliant contact forces and a much smaller step, $\Delta t = 10^{-4}$ s. The code sets no integrator or solver, so Chrono's defaults apply.

Bullet handles collision detection. For NSC, both the collision envelope and margin are 0.025 m. Each triangle mesh also has a 0.005 m sphere-swept radius, which helps make mesh-to-mesh contact robust.

After scaling the mesh and merging duplicate vertices, the program computes volume, centre of mass and inertia tensor from the surface geometry. It diagonalises the tensor to obtain principal moments and axes, scales mass and inertia by a density of 1000 kg/m³, and uses `ChBodyAuxRef` to keep the mesh reference frame separate from the centre-of-mass frame.

Bodies start in staggered layers with small random rotations, seeded for reproducible initial conditions. Notably, rotation is applied about $z$ twice and never about $y$.

The loop renders, advances one step and throttles to real time until the window closes.

<img src="./fig_1.svg" width="100%">

