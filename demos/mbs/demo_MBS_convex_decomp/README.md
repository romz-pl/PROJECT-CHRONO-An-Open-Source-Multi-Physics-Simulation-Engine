# demo_MBS_convex_decomp

This demo **[demo_MBS_convex_decomp.cpp](./demo_MBS_convex_decomp.cpp)** compares three ways of approximating a triangle mesh (`support.obj`) with convex geometry. This is a common preprocessing step, because collision detection between convex shapes is faster and more robust than between concave meshes.

The program creates a `ChSystemNSC`, Chrono's non-smooth contact formulation based on complementarity constraints, sets gravity to zero and selects the Bullet collision system. Three bodies are placed side by side, each showing the original mesh overlaid with one approximation:

1. **Bullet convex hull:** a single hull enclosing all vertices. It is simple, but fills in cavities and holes.
2. **HACDv2:** hierarchical approximate convex decomposition, which clusters the surface subject to a concavity threshold.
3. **VHACD:** volumetric decomposition, which voxelises the shape and recursively splits it to reduce concavity.

Each computation is timed with `ChTimer`, giving a rough performance comparison. Results depend strongly on the chosen parameters, so this is not a like-for-like benchmark, and approximation error is not measured.

Notably, **no dynamic simulation takes place**. The main loop only renders the scene (using VSG or Irrlicht) and never calls `DoStepDynamics()`. No collision shapes are attached to the bodies either, so the hulls are purely visual. Contact detection, the constraint solver and time integration are never exercised. The numerical content is therefore computational geometry rather than multibody dynamics.

<img src="./fig_1.svg" width="100%">
