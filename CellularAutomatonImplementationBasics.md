# The Cellular Automaton – Implementation Basics
Our CA runs on the GPU by means of compute shaders. This chapter will show you some of the implementation details, that help you to understand the code. If you are new to the topic, it is helpful to read this introduction to [compute shaders](http://kylehalladay.com/blog/tutorial/2014/06/27/Compute-Shaders-Are-Nifty.html). First of all, the question is how the data of the CA are stored on the GPU. Since the structure of a cell is a *struct*, the only possibility is the use of [StructuredBuffers](https://msdn.microsoft.com/de-de/library/windows/desktop/ff476335(v=vs.85).aspx). Of course, a 3D-texture seems to be the better option in the first moment, because it already has the grid structure we need, but the problem is, that we are limited to four values. Not so good, since we want to simulate more than two fluids. Nevertheless, a StructuredBuffer is also okay, we only have to convert 3D-coordinates into an array index. For that reason, you will see the following macro a lot in our code: 

	//The vector size stores the dimensions of the cellular automaton
	//This macro converts a 3D-coordinate into an array index
	#define ADDRESS(x,y,z,size) x + y * size[0] + z * size[0] * size[1]

By the resource limitation, the maximum number of cells is 2<sup>27</sup>, which corresponds to 512<sup>3</sup>. 

In a CA, we usually have to generations: The current one and next one that is created from the current generation through the execution of the update rules. After the update, the next becomes the current generation. A common implementation is therefore the use of two buffers, one for the current and one for the next generation. And after the execution of the update the buffers a swapped and the old current-generation-buffer is overwritten in the next update. We also use this concept in our project.

In the compute shader the two buffers are also registered. The buffer for the next generation is registered as a [RWSructuredBuffer](https://msdn.microsoft.com/de-de/library/windows/desktop/ff471494(v=vs.85).aspx). This is a writable type of a StructuredBuffer, that is normally only readable.
You may already have noticed the numbers that are about the update functions in the compute shader. They determine how many threads are running on the GPU. Multiplied they always have to be less or equal 1024. With the dispatch-call on the CPU you define how often the threads should run. Further information is on the official [website](https://msdn.microsoft.com/en-us/library/windows/desktop/ff471442(v=vs.85).aspx). 


## Cell Structure
A cell of our cellular automaton (CA) consists mainly of a list of floats. The index of the elements in this list, represent different types of fluids (in the following we speak of elements), that are part of our simulation. The list, called "content", is therefore as long as the number of elements. The values inside the list tell us how much percent of the cell is filled with this element. The values are in a range from 0 till 1 and the sum of all values hast to be less or equal 1 (This will change later with the introduction of a new factor!). The order of the list is not random. The elements are sorted by their density, which is helpful for the update rules (Chapter [Density](https://github.com/Frager/CA-Fluid-Simulation/wiki/CellularAutomaton)!).
The sum of all values is often needed and therefore saved in an own variable inside the cell, called "volume". The last value is the temperature. It is obviously that this describes the temperature inside the cell.
As already mentioned, the volume, is not every time between 0 and 1. In [this](https://github.com/Frager/CA-Fluid-Simulation/wiki/CellularAutomaton) chapter the *pressure* is introduced into the simulation, and so it is possible for the volume and the values in the content-list, to exceed the maximum of 1. Nevertheless, the volume describes the state of the cell. A value greater than 1 means that the cell is overfull. There is also a special value for the volume. Static obstacles, as described in [this](https://github.com/Frager/CA-Fluid-Simulation/wiki/FluidSolidInteraction) part use a volume less than 0 to mark a cell as an obstacle.
	
	struct Cell
	{
		half content[NUMBER_OF_ELEMENTS];
		half volume;
		half temperature;
	};

## The Dual-Cell Update
A cellular automaton stands out due to the fact, that every cell updates its state by oneself. In Conway's Game of Life it is also said that a cell is born or dies.  In a fluid simulation, this concept is rather unsuitable, because as much content is deleted in one cell, as much content must add to other cells. The content is therefore shifted. This principle caused us to reject the original concept, that every cell updates itself, instead we used a new concept, that two neighbouring cell are updated together, the dual-cell update. This saves unnecessary computations, because the same amount that is deleted from one cell must be added to another cell. With the old concept, the computation of this amount has to be computed by each of the two cells. Figure X shows this problem. If you use the dual-cell update, you have to consider, that the fluid will not spread, if you update always the same cell pairs, because the fluid could never leave them. For this purpose, we change the cell pair after each update and use sometimes an offset. The order we use is shown in image below (just an example for one pair, of course all cells are updated with the exception of the cell serving as offset). It is important to choose a suitable order, otherwise the fluid would spread in a certain direction. In our project the update steps are divided into two groups. Updates, where the pairs are horizontally neighboured are called horizontal updates, otherwise it is a vertical update. This division is important for the update rules.

![](DualCell.png)