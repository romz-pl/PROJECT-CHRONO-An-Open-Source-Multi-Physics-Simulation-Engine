# demo_MBS_conveyor

This Project Chrono demo **[demo_MBS_conveyor.cpp](./demo_MBS_conveyor.cpp)** simulates rigid debris falling onto a conveyor belt, visualised with Irrlicht.

**Dynamics.** `ChSystemNSC` uses non-smooth contact dynamics: impacts and Coulomb friction are treated as complementarity constraints rather than stiff penalty springs. The system advances with a fixed step $\Delta t = 5$ ms under gravity. No solver or time integrator is selected, so Chrono's defaults apply.

**Collision detection.** Bullet handles contacts between spheres, boxes, cylinders, fences and belt, using a 2 mm envelope and margin. Materials specify friction and, for spheres, restitution.

**Conveyor.** `ChConveyor` is a fixed body that imposes a tangential surface velocity on contacting particles. A slider adjusts the speed from 0 to 2 m/s.

**Particle injection.** The expected number of particles per step is $r\Delta t$, where $r$ is the flow rate. The integer part is emitted, plus one more with probability equal to the fractional remainder. Positions are randomised; the mix is 30% spheres, 40% boxes and 30% cylinders. Box dimensions also vary.

**Cost control.** Only the newest 300 particles are retained. `ChRealtimeStepTimer` throttles execution towards real time but does not adapt the step.

**Caveats.** Pausing stops emission, not dynamics. The flow slider initially shows 150, although the actual rate is 100 particles/s.

<img src="./fig_1.svg" width="100%">
