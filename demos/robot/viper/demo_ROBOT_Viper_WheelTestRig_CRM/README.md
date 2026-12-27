# demo_ROBOT_Viper_WheelTestRig_CRM

This Project Chrono program **[demo_ROBOT_Viper_WheelTestRig_CRM.cpp](./demo_ROBOT_Viper_WheelTestRig_CRM.cpp)** simulates a single NASA Viper rover wheel on deformable soil in a virtual test rig, coupling multibody dynamics with continuum terrain mechanics.

The wheel and rig are handled by a `ChSystemNSC` (non-smooth, complementarity-based contact) with Bullet collision detection, a Barzilai–Borwein iterative solver and linearized implicit Euler integration, using a step of $\Delta t = 2 \times 10^{-4}$ s.

The soil uses Chrono’s Continuum Representation Model (CRM), discretised by Smoothed Particle Hydrodynamics (SPH) with 10 mm initial spacing. The $10 \times 1 \times 0.2$ m bed therefore implies roughly two million particles. Material parameters are density 1700 kg/m³, Young’s modulus 1 MPa, zero cohesion, grain diameter 5 mm and $\mu(I)$ rheology constants. Because static and limiting friction coefficients are both 0.8, friction is effectively rate-independent. An active domain around the spindle limits computation to the region near the wheel.

The wheel carries a 1000 N normal load. After a 1 s settling delay, translational speed (0.2 m/s) and angular speed (10 RPM) are prescribed, imposing controlled slip.

The loop runs for 10 simulated seconds (about 50,000 steps), records longitudinal slip, slip angle and camber, reports real-time factors, and optionally generates Gnuplot graphs. VSG visualisation is sampled at 100 frames per simulated second.


<img src="./fig_1.svg" width="100%">
