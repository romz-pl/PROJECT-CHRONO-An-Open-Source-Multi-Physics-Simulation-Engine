# demo_FEA_beams_static


This program **[demo_FEA_beams_static.cpp](./demo_FEA_beams_static.cpp)** performs geometrically nonlinear finite element analysis of cantilever beams, apparently reproducing the Princeton beam benchmark (suggested by the output filenames).

It builds 21 independent aluminium cantilevers, combining three tip loads (4.448, 8.896 and 13.345 N) with seven load angles from $0^\circ$ to $90^\circ$. Each beam is 0.508 m long, has a slender rectangular section (about 12.4 × 3.2 mm), and uses ten Euler-Bernoulli elements. Material properties are $E = 71.7$ GPa, $\nu = 0.31$ and $\rho = 2700$ kg/m³, without Rayleigh damping or gravity.

One end is clamped. At the other, the force $\mathbf{F} = (0, P\cos\theta, P\sin\theta)$ is applied, where $P$ is negative. Rotating the load, rather than the section, exercises coupled bending in both transverse directions, with torsion arising from large deflections.

Equilibrium is obtained using `DoStaticNonlinear(20, true)`, with Intel MKL PARDISO solving the sparse linearised systems. Chrono's beam elements use a corotational formulation, allowing large displacements and rotations with small local strains.

For each beam, the program records both transverse tip displacements and the section's twist angle in three data files, one per load.

Finally, an Irrlicht visualisation advances the system dynamically in 1 ms steps. This occurs after the results are written.

<img src="./fig_1.svg" width="100%">
