# demo_MBS_forklift


This program **[demo_MBS_forklift.cpp](./demo_MBS_forklift.cpp)** simulates a forklift as a constrained multibody system, using `ChSystemNSC`: non-smooth contact dynamics, where contact and friction are treated as complementarity constraints rather than penalty forces.

The forklift comprises seven rigid bodies (chassis, three wheels, steering spindle, arm and fork) with prescribed masses and diagonal inertia tensors. Seven links couple them: revolute joints, a prismatic guide, rotational angle and speed motors, and a linear actuator. The scene adds a fixed ground, six randomly placed boxes and a pallet whose inertia is computed from its mesh and density.

Bullet performs collision detection using primitive boxes and cylinders for most bodies, and a triangle mesh with a 1 mm sweeping radius for the pallet. Ground friction is 1.0.

Time integration uses a fixed 5 ms step under gravity along negative $y$. Constraints and contacts are solved iteratively with projected successive over-relaxation (PSOR), capped at 20 iterations. This favours speed over accuracy, so constraint drift or penetration may occur, particularly with large mass ratios or stacked contacts.

Keyboard input changes motor and actuator setpoints in discrete jumps. Position-level jumps, such as 0.3 rad in steering, can cause impulsive responses. A real-time timer throttles fast execution but cannot accelerate slow steps.

<img src="./fig_1.svg" width="100%">

