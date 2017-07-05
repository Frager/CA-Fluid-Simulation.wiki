Welcome to the CA-Fluid-Simulation wiki!

The CA-Fluid Simulation is Unity-Project that uses a cellular automaton for a fluid simulation.
The project contains two approaches, a CPU based and a GPU based. The CPU version is mainly for comparison and fast tests, while GPU version is the main part of this project.



# The Cellular Automaton
## [Implementation Basics](https://github.com/Frager/CA-Fluid-Simulation/wiki/CellularAutomatonImplementationBasics)

Read this text before you start with the other chapters. It explains the structure of our cellular automaton and is therfore the basic for all other pages. Since our cellular automaton runs on the GPU with HLSL compute shader it is good to have some background knowledge about it. This is not a prerequisite, however, since everything is also explained in an abstract way.

## [The Rules](https://github.com/Frager/CA-Fluid-Simulation/wiki/CellularAutomaton)

The main part of a cellular automaton are the update rules, since they determine its behaviour. We have three different rules for the different aspects of our system: Density, Viscsoity and Pressure. 

## [Temperature and Phase Transitions](https://github.com/Frager/CA-Fluid-Simulation/wiki/PhaseTransitions)

To make our fluid simulation more interesting and to show its expandability, we also added a temperature behaviour and phase transitions. We designed it in a way, that the update rules are only expanded and not changed.

----------

# [The Visualisation](https://github.com/Frager/CA-Fluid-Simulation/wiki/Visualisation)
For the visualisation we used the Marching Cubes Algorithm, since this is a common method for visualizing fluids, e.g. SPH. In doing so a great challenge is the outsourcing of the marching cubes algorithm on the GPU. Thanks to the HLSL's AppendStructuredBuffer and a few methods of Unity it is quite easy.  It was neccessary to execute the marching cubes on the GPU because on the one hand, our CA already lies on the GPU and on the other hand the result of the marching cubes algorithm (a mesh!) always has to be send to GPU for rendering, but reading or writing from RAM to GPU and vice versa is always expensive. However in our project everything happens on the GPU and so we avoid these exepensive operations.


----------


# [Fluid-Solid Interaction](https://github.com/Frager/CA-Fluid-Simulation/wiki/FluidSolidInteraction)
Fluid-Solid interaction is part of every fluid simulation and so also in our project. We distunguish between solid and dynamic obstacles. While solid obstacles are part of the cellular automaton, dynamic obstacles are part of Unitys physic engine, so we don't have to worry about the RigidBody-Interaction. 