# demo_MBS_link_bushing

This program **[demo_MBS_link_bushing.cpp](./demo_MBS_link_bushing.cpp)** simulates a moving plate connected to a fixed ground body through a compliant bushing. The plate starts with prescribed linear and angular velocities and is subject to gravity and an 8 kN downward force applied off-centre.

The user selects one of five models: generic $6 \times 6$ stiffness and damping matrices, diagonal translational and rotational compliance, a plastic bushing with yield, a link-based formulation, or the generic model without stiffness and damping about the Y axis. The generic model uses diagonal values of $10^5$ for stiffness and $10^3$ for damping, with an initial neutral displacement and force.

Time integration uses linearised implicit Euler with a fixed step $h = 10^{-4}$ s. Each step solves one linearised system, schematically

$$
(M + hR + h^2K)\,\Delta v = h\,(f - hKv)
$$

where $M$, $R$ and $K$ are the mass, damping and stiffness matrices. This suits stiff forces but introduces numerical damping and is only first-order accurate.

MINRES solves the system with diagonal preconditioning, warm starting, at most 200 iterations and a $10^{-10}$ tolerance. According to the source comments, the link-based bushing contributes no stiffness matrices, so it is effectively integrated explicitly and is unsuitable for very stiff problems.

The loop advances one step per rendered frame, so playback speed depends on frame rate. No results are recorded or validated.

<img src="./fig_1.svg" width="100%">
