# demo_MBS_emitter

This program **[demo_MBS_emitter.cpp](./demo_MBS_emitter.cpp)** simulates randomly shaped boxes falling under gravity onto a fixed floor. It uses `ChSystemNSC`, Chrono’s non-smooth contact formulation, in which contact and friction are complementarity constraints rather than penalty forces. Bullet performs collision detection.

Time integration advances with a fixed step $\Delta t = 0.01$ s. The constraint problem is solved by projected successive over-relaxation (PSOR), capped at 40 iterations, which favours speed over tight convergence. Gyroscopic torques are disabled on emitted bodies to improve stability.

Particles are generated stochastically. Positions are sampled over a $3 \times 4.5$ rectangular outlet, orientations are uniformly random, and initial speed is zero. Box sizes follow a Zhang distribution (mean 0.5, minimum 0.2), aspect ratios are uniform, and density is 1000 kg/m³.

Emission is controlled by mass flow, 1000 kg/s, which supersedes the earlier setting of 20 particles per second. It is limited to 200 particles or 5000 kg, so the mass limit allows roughly five simulated seconds of emission.

Each loop iteration renders the scene, emits particles, then advances the dynamics. Contact count, and therefore computational cost, grows as boxes accumulate. No convergence monitoring, energy diagnostics or random-seed control appears, so the code is a qualitative demonstration rather than a validation study.

<img src="./fig_1.svg" width="100%">

