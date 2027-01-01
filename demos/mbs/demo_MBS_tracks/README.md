# demo_MBS_tracks

This Project Chrono demo **[demo_MBS_tracks.cpp](./demo_MBS_tracks.cpp)** simulates a simplified tracked vehicle driving among 50 falling or resting box obstacles. It is a constrained multibody problem with frictional contact.

The model uses `ChSystemNSC`, Chrono’s non-smooth contact formulation. Contacts are treated as complementarity constraints on impulses and velocities, not as stiff penalty springs. Bullet performs collision detection.

Each track is a closed chain of 26 rigid shoes linked by revolute joints. A chassis and four wheels complete the vehicle: two front wheels turn freely, while two rear motors impose rotational speeds of up to ±6 rad/s from GUI sliders.

Shoes use triangle-mesh collision geometry with a 10 mm envelope and 4 mm safe margin. Wheels use paired cylinders, avoiding costlier mesh contact. Collision families disable shoe-to-shoe contacts, leaving connectivity to the joints. Mass and inertia values are assigned explicitly to the vehicle parts.

Time integration advances with a fixed 0.03 s step. At every step, an iterative projected SOR (PSOR) solver, capped at 100 iterations, handles joint and contact constraints. The real-time timer paces execution to wall-clock time when computation is fast enough.

The settings favour interactivity over accuracy. The large step, closed constraint loops and limited iterations may cause joint drift, penetration or jitter, so quantitative use requires convergence studies.

<img src="./fig_1.svg" width="100%">

