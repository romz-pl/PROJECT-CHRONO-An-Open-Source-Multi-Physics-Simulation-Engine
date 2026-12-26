# demo_ROBOT_Curiosity_Rigid

This Project Chrono demo **[demo_ROBOT_Curiosity_Rigid.cpp](./demo_ROBOT_Curiosity_Rigid.cpp)** simulates NASA's Curiosity rover driving over a three-step obstacle, exercising its rocker-bogie suspension through multibody dynamics with frictional contact.

The physical system is a `ChSystemNSC`, which uses a non-smooth contact formulation: impacts and friction are treated as complementarity constraints rather than penalty spring-damper forces. Gravity is $9.81\ \mathrm{m/s^2}$ along negative $z$. Bullet performs collision detection, with the default envelope and margin both set to 2.5 mm.

The terrain consists of a fixed ground box and three overlapping fixed boxes, whose tops lie at 0.1, 0.2 and 0.3 m. All share one default NSC contact material. The rover is initialised 0.2 m above the origin and actuated through a DC motor driver model.

Time advances with a fixed step of $\Delta t = 1$ ms. Each iteration updates the rover controls and then calls `DoStepDynamics`. The program selects no solver or integrator explicitly, so Chrono's defaults apply.

Rendering is decoupled from integration: frames are drawn at 60 per simulated second, roughly one every 17 steps. This prevents graphics cost from dominating the measured real-time factor.

The simulation has no fixed end time, convergence monitoring or data export; it runs until the visualisation window closes.

<img src="./fig_1.svg" width="100%">
