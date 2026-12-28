# demo_MBS_callbackNSC

This Project Chrono demo **[demo_MBS_callbackNSC.cpp](./demo_MBS_callbackNSC.cpp)** simulates two boxes sliding on a fixed floor using the non-smooth contact (NSC) formulation. Contacts are treated as complementarity constraints with Coulomb friction, rather than as stiff penalty springs.

Each box has mass 10 kg, principal inertias of 1 kg·m², and an initial velocity of 5 m/s along $x$. Gravity is $10\ \mathrm{m/s^2}$ downwards, and the fixed time step is 1 ms. Bullet performs collision detection with a 1 mm envelope. If the solver is iterative, it is limited to 100 iterations with zero tolerance, so it does not stop early on a convergence threshold. The very large penetration recovery speed ($10^8$ m/s) effectively removes the cap on constraint stabilisation velocity.

A contact-creation callback overrides the nominal friction coefficient of 0.6 according to the contact's $z$ position: 0.3 for $z>0$ and 0.8 otherwise. The otherwise identical boxes therefore decelerate differently. Assuming pure sliding, the stopping distance is

$$
d = \frac{v_0^2}{2\mu g}
$$

giving approximately 4.17 m for Box 2 and 1.56 m for Box 1.

After each step, a reporting callback prints contact positions, normals, forces, torques, penetration distance and effective radius. The program also prints each box's resultant contact force and torque at its centre of mass.

<img src="./fig_1.svg" width="100%">
