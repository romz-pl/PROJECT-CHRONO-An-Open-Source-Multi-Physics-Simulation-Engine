# demo_MCORE_force_network

This Project Chrono demo **[demo_MCORE_force_network.cpp](./demo_MCORE_force_network.cpp)** performs a discrete element simulation of a polydisperse granular bed compressed in an open box. It creates 2,560 spheres ($16 \times 16$ per layer, 10 layers), with radii uniformly distributed over 4–6 mm and density 2500 kg/m³. They start on a randomly perturbed grid (fixed seed) and settle under gravity beneath a lid of about 8.15 kg. The lid is constrained by a prismatic joint to move vertically, and its weight supplies the 2 kPa load.

Contacts use the smooth (penalty-based) SMC formulation, in which small overlaps generate forces. The normal response follows a Hertzian model, while the multi-step tangential model accumulates displacement history, capturing stick and Coulomb-limited sliding. Material parameters are Young's modulus 10 MPa, Poisson ratio 0.3, friction coefficient 0.5 and restitution coefficient 0.3.

`ChSystemMulticoreSMC` runs on eight threads. Collision detection uses a $20 \times 20 \times 20$ broadphase grid and a hybrid narrowphase. A fixed time step of $10^{-4}$ s covers 2 s of physical time, roughly 20,000 steps. The modest stiffness helps permit this step size; stiffer materials would generally require a smaller one.

Rendering occurs every 200 steps. The visualised force network can be coloured by normal force, Coulomb ratio or tangential displacement, exposing force chains and frictional mobilisation.

<img src="./fig_1.svg" width="100%">
