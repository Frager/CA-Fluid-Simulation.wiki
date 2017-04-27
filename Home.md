Welcome to the CA-Fluid-Simulation wiki!

The CA-Fluid Simulation is Unity-Project that uses a cellular automaton for a fluid simulation.
The project contains two approaches, a CPU based and a GPU based. The CPU version is mainly for comparison and fast tests, while GPU version is the main part of this project.



# The Cellular Automaton
## The CPU version
## The GPU version

# The Visualization
For the visualisation we used the Marching Cubes Algorithm (http://paulbourke.net/geometry/polygonise/), since this is a common method for visualizing fluids, e.g. SPH. In doing so a great challenge is the outsourcing of the marching cubes algorithm on the GPU. Thanks to the HLSL's AppendStructuredBuffer (https://msdn.microsoft.com/en-us/library/windows/desktop/ff471448(v=vs.85).aspx) and Unity's "DrawProceduralIndirect"-method (https://docs.unity3d.com/ScriptReference/Graphics.DrawProceduralIndirect.html) it is quite easy.  It was neccessary to execute the marching cubes on the GPU because on the one hand, our CA already lies on the GPU and on the other hand the result of the marching cubes algorithm (a mesh!) always has to be send to GPU for rendering, but reading or writing from RAM to GPU and vice versa is always expensive. However in our project everything happens on the GPU and so we avoid these exepensive operations.