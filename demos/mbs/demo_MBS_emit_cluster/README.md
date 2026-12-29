# demo_MBS_emit_cluster

This Project Chrono program **[demo_MBS_emit_cluster.cpp](./demo_MBS_emit_cluster.cpp)** simulates a self-gravitating cluster of rigid bodies with contact and friction. It uses `ChSystemNSC`, a non-smooth, complementarity-based contact formulation, with Bullet collision detection and a PSOR iterative solver capped at 40 iterations.

The initial body is a sphere of radius 2.1. An emitter adds 200 random convex hulls (15 points each, density 1600), with sizes drawn from a Zhang distribution. Positions are sampled using a $50 \times 50 \times 50$ box, orientations are uniform, and linear and angular velocities have random directions and uniformly distributed magnitudes. At 2000 particles per second and $\Delta t = 0.01$, the reservoir empties after about ten steps.

Uniform gravity is disabled. Instead, each step computes pairwise Newtonian attraction:

$$
\mathbf{F} _ {ij} = G \frac{m_i m_j}{r_{ij}^2} \hat{\mathbf{r}}_{ij}
$$

The constant $G = 6.674 \times 10^{-3}$ is artificially large to accelerate clustering. Forces are reset, accumulated symmetrically, then held fixed during `DoStepDynamics`. This direct summation costs $O(N^2)$.

No gravitational softening is applied, so very small separations could produce large forces. Gyroscopic torques are disabled to improve stability, at some cost in rotational accuracy. The fixed time step advances once per rendered frame, so simulation speed depends on rendering performance.

<img src="./fig_1.svg" width="100%">

