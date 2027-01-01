# demo_MBS_suspension

This Project Chrono demo **[demo_MBS_suspension.cpp](./demo_MBS_suspension.cpp)** simulates a four-wheeled vehicle with independent suspension as a constrained multibody system. The chassis, four spindles and four wheels are rigid bodies moving under gravity over fixed ground scattered with loose obstacles.

Each spindle is located by five massless distance constraints (four suspension rods plus a steering or lateral rod), leaving essentially one suspension degree of freedom. This avoids small, light rod bodies, which would enlarge the system and could degrade solver convergence. Revolute joints carry the wheels, while translational spring-damper elements apply forces based on extension and extension rate.

`ChSystemNSC` uses non-smooth contact dynamics: contact and Coulomb friction are treated as complementarity-type constraints rather than penalty forces. Bullet performs collision detection, and a callback sets static friction to 0.7 for positive $x$ and 1.0 elsewhere.

The projected successive over-relaxation (PSOR) solver is capped at 20 iterations, favouring speed over tight constraint satisfaction. Time advances with a fixed 5 ms step, using Chrono's default linearised implicit Euler scheme since no other integrator is selected.

Rear-wheel torque follows a linear motor speed-torque curve and is updated explicitly from wheel speeds before each step. Interactive controls change steering geometry, throttle and spring-damper parameters during execution. A real-time timer paces the loop but cannot guarantee real-time performance.

<img src="./fig_1.svg" width="100%">

