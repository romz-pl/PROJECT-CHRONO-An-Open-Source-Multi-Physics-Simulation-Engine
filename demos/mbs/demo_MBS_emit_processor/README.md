# demo_MBS_emit_processor

This Project Chrono program **[demo_MBS_emit_processor.cpp](./demo_MBS_emit_processor.cpp)** simulates a stream of rigid boxes falling under gravity onto a fixed floor. It uses `ChSystemNSC`, a non-smooth contact formulation in which impacts and friction are treated as complementarity constraints rather than stiff penalty forces. Bullet performs collision detection.

Time advances with a fixed step $\Delta t = 0.02$ s. At each step, the constraint problem is solved iteratively by Projected Successive Over-Relaxation (PSOR), capped at 40 iterations. This limits cost, but dense contact piles may retain residual error or interpenetration.

The particle population changes dynamically. An emitter creates 20 boxes per second from a horizontal rectangular outlet, drawing on a reservoir of 200, so emission lasts about 10 s. Box dimensions are randomised using Zhang and uniform distributions, orientations are random, density is 1000 kg/m³, and initial speed is zero. Gyroscopic torques are disabled to improve integration stability, at some cost in rotational accuracy.

A remover deletes bodies outside a prescribed box, bounding the computational domain. A processor counts particles crossing a horizontal rectangle, providing a cumulative flux measurement from which mass flow could be derived with additional code.

Irrlicht rendering occurs every step, so wall-clock speed need not match simulated time. No random seed is set explicitly, and no convergence or time-step sensitivity study is performed.

<img src="./fig_1.svg" width="100%">

