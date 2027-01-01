# Project Chrono: An Open-Source Multiphysics Simulation Engine

<img src="./demos/multicore/demo_MCORE_cratering/fig_1.svg" width="50%">

<img src="./demos/fsi/sph/demo_FSI-SPH_RassorDrum/fig_1.svg" width="50%">

<img src="./demos/robot/curiosity/demo_ROBOT_Curiosity_Rigid/fig_1.svg" width="50%">

## Demos

+ [fea](./demos/fea/README.md)
+ [fsi / sph](./demos/fsi/sph/README.md)
+ [fsi / tdpf](./demos/fsi/tdpf/README.md)
+ [mbs](./demos/mbs/README.md)
+ [multicore](./demos/multicore/README.md)
+ [peridynamics](./demos/peridynamics/README.md)
+ [robot](./demos/robot/README.md)


## Overview

**[Project Chrono](https://projectchrono.org/)** is an open-source simulation platform for modeling the motion and interaction of mechanical systems, including rigid and flexible bodies, fluids, granular materials, and sensors. It is written primarily in C++ with Python bindings, released under a permissive BSD-3-Clause license, and developed mainly by the Simulation-Based Engineering Laboratory at the University of Wisconsin–Madison, with contributions from academic, government, and industry partners. The project aims to give engineers and researchers a free, extensible alternative to commercial multibody and multiphysics tools, and it is widely used in vehicle dynamics, robotics, and granular mechanics. Details of the current release may have changed, so check projectchrono.org and the **[GitHub repository](https://github.com/projectchrono)** for the latest version.

## Core Philosophy

Chrono is built around the idea that many engineering problems share the same mathematical backbone, so one framework can serve many domains. Its central solver formulates the equations of motion for constrained systems and advances them through time, while separate modules add specialized physics on top. This modular design lets users pull in only the capabilities they need, and it lets developers add new physics without rewriting the core.

## The Core Engine

The foundation, often called Chrono::Core, handles rigid-body dynamics. Its main concepts are:

- **Systems and bodies.** A `ChSystem` holds bodies (`ChBody`), constraints, and force elements. Bodies carry mass, inertia, position, and orientation.
- **Joints and constraints.** Revolute, prismatic, spherical, universal, and other standard joints are provided, along with motors and custom constraints.
- **Contact methods.** Chrono supports two main approaches. The non-smooth contact (NSC) method treats collisions as complementarity problems with impulses, which suits stiff contacts and large time steps. The smooth contact (SMC) method uses penalty-style spring-damper forces, which is easier to reason about physically and suits granular media.
- **Solvers and time-steppers.** Iterative solvers such as projected Gauss–Seidel and accelerated projected gradient descent are used for the variational inequalities that arise in NSC. Time-steppers include Euler, HHT, and Newmark-style integrators, chosen according to stiffness and accuracy needs.
- **Collision detection.** Broad- and narrow-phase collision algorithms are built in, and the engine supports convex and composite shapes.

## Major Modules

Chrono extends the core through a family of modules, each with its own domain focus. Their names and maturity change over time, so the list below is representative rather than exhaustive.

| Module | Purpose |
|---|---|
| Chrono::Vehicle | Wheeled and tracked vehicle dynamics, with tire models, suspensions, powertrains, steering, and driver models |
| Chrono::Multidomain / Chrono::FSI | Fluid–solid interaction, typically using smoothed particle hydrodynamics (SPH) |
| Chrono::FEA | Finite element analysis for flexible bodies such as beams, shells, and cables |
| Chrono::DEM / Chrono::GPU | Discrete element simulation of granular materials, including GPU-accelerated versions |
| Chrono::SCM | Soil contact model for deformable terrain, widely used in off-road vehicle studies |
| Chrono::Sensor | Simulation of cameras, lidar, radar, and GPS/IMU sensors, using ray tracing on NVIDIA GPUs |
| Chrono::Synchrono | Distributed simulation across multiple processes with MPI, for large multi-vehicle scenarios |
| Chrono::Irrlicht / Chrono::VSG | Real-time visualization, using Irrlicht or the Vulkan Scenegraph |
| Chrono::ROS | Bridge to the Robot Operating System for co-simulation with robotics software |
| Chrono::Models | Libraries of prebuilt vehicle, robot, and terrain models |

Some modules are maintained more actively than others, and some have been merged, renamed, or retired over the years, so it is worth checking the current module list before committing to one.

## Python Interface

PyChrono exposes most of the C++ API through SWIG-generated bindings. Scripting in Python is the usual entry point for prototyping, parameter studies, and teaching, and it is often distributed as a conda package, which simplifies installation. Many users prototype in Python and move performance-critical parts to C++ or use the GPU modules.

## Building and Dependencies

Chrono uses CMake for configuration. Its required dependencies are small, mainly Eigen for linear algebra. Optional dependencies enable specific capabilities: CUDA for GPU modules, MPI for distributed simulation, Irrlicht or Vulkan for visualization, OptiX for sensor ray tracing, and various CAD and file-format libraries. Modular builds let users enable only what they need, which keeps compilation times and dependency footprints manageable.

## Applications

Chrono is used across several engineering domains:

- **Automotive and off-road mobility.** Vehicle dynamics, tire–terrain interaction, and autonomous driving testbeds, often coupled with sensor simulation for perception research.
- **Robotics.** Articulated robots, legged systems, and manipulation, with integration into ROS-based toolchains.
- **Granular mechanics.** Excavation, mining, and agricultural processes, where discrete element models capture the behavior of soil, rock, and grain.
- **Fluid–structure problems.** Flexible structures in fluid flows and fluid-driven rigid-body motion.
- **Education and research.** Teaching multibody dynamics and experimenting with new solvers and contact models.

## Strengths

Chrono's main strengths are its open license, its breadth of physics in one framework, its emphasis on vehicle and terramechanics applications, and its GPU and distributed-computing capabilities. Its modular architecture makes it extensible, and its active academic community produces regular examples, tutorials, and workshops.

## Limitations and Trade-offs

Chrono also has real limitations to weigh. Its learning curve is steeper than that of some alternatives, especially for users new to multibody formulations. Documentation quality varies between modules. Some advanced features depend on NVIDIA hardware. Its scope is broad, so narrow tasks may be better served by specialized tools. Finally, the choice between NSC and SMC contact has real consequences for accuracy and performance, so users need to understand the modeling assumptions they are making.

## How Chrono Compares

- **MuJoCo** is optimized for fast, accurate control and reinforcement learning research, with a smaller, more focused scope.
- **Bullet** and **PhysX** are popular for games and real-time interactive applications.
- **MBDyn** and **Simbody** are other open-source multibody codes with different formulations and feature sets.
- **Adams** (commercial) and **Simpack** (commercial) are established industrial multibody tools with extensive support, at a license cost.

Chrono's niche is the combination of research-grade physics, open licensing, and a strong focus on vehicles, terrain, and granular media.

## Getting Started

The most common path is to install PyChrono through conda, run the bundled demos, and then explore the modules relevant to the problem at hand. Working through the examples in the repository is the fastest way to learn the API. The Chrono Users Forum and GitHub issue tracker are good places to ask questions and find answers from both developers and users.
