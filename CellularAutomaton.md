# The Cellular Automaton

Our cellular automaton (CA) based fluid simulation is intended mainly to show the interaction between different kind of fluids. However, our simulation is not meant to be physically correct, but it should look just like this for a quick computation. The formulas shown in the following and used technical terms have therefore no relation to the real physics of fluids. But not only fluids are part of our simulation, we also implemented a temperature-behavior and the change of aggregation states. Of course, it is not possible to create a solid body out of a fluid, that would be too complex, but it is possible for fluids to evaporate. Ore details are given in the corresponding chapter. Now let's start with the basic concepts of out fluid simulation.

## Density
It is well known, that oil floats on water as oil has a lower density as water. When you fill different kind of fluids in one container, like in [this](https://www.youtube.com/watch?v=4EMUsPJtCoc) video, they arrange themselves according to their density. The fluid with the highest density is on the bottom, the fluid with the lowest density on top. Density is therefore a basic factor, when examine the interaction between fluids. So, it is the first component of our simulation. Before we start explaining the density-based rule of our CA, you should read the text about the structure of our CA and the dual-cell update. For the update rule, in which the density comes into play, we use a vertical update. This is self-evident, because the density defines the vertical order of the fluids. The basic principle is very simple: You take the whole content of the two cells and fill the bottom cell up with the heaviest elements (= fluids with highest density) until it is full. Then you pour the rest into the top cell. On the one hand the condition is fulfilled that the elements are ordered according to their density, on the other hand we also built in the gravity, since elements are always sent to the bottom, as long as it is possible (under the assumption that the automat was placed so that its bottom is actually also in the world below). For the implementation, it is very helpful, that the elements in the cells are sorted by their density. We use in our simulation density values between zero and positive infinite. Values between 0 and 1 are used to describe gas. A higher value means a greater density. The code is the following:

	//Go through the elements from highest to lowest density.
	for (uint i = NUMBER_OF_ELEMENTS - 1; i >= 0; --i)
	{
		//All in all content of the curretn element in both cells.
		amount = (content1[i] + content2[i]);

		//How much of this amount fits in the bottom cell?
		//maxVol is the volume of the bottom cell.
		bottom = min(maxVol - vol, amount) * min(Densities[i], 1.0);

		//The difference to the amount that is currently stored inside the cell.
		difference = (bottom - content1[i]) * Viscosities[i];

		//The variable 'val' stores the amount of content in the bottom cell.
		//Only the elements which have been passed so far are considered.
		vol += bottom;

		//Update the amount in the bottom cell
		content1[i] += difference;

		//How much content is taken from the top cell?
		difference = (amount - bottom - content2[i]) * Viscosities[i];

		//Update the amount in the top cell
		content2[i] += difference;
	}

## Viscosity
The first step in the development of our fluid simulation is done. But if you would fill in elements now, they would sort themselves by their density, but they also would build a tower, since they are not spreading horizontally. That a job for the horizontal update (dual-cell update!). The question is, how the fluids should spread, especially since we have different kind of fluids. For example fuel spreads more slowly than water. The reason is the internal friction of the fluids. A physical value that describes this friction is the viscosity, which is therefore a measure for the tenacity of a fluid. Viscosity is after density the second basic factor of our simulation. For the viscosity, we use values between zero and positive infinite, but values greater than 1.5 don't make sense, because it leads to chaotic behavour. How the viscosity determines the horizontal spread of fluids is shown in the following code:

	for (uint i = NUMBER_OF_ELEMENTS - 1; i >= 0; --i)
	{
		mean = (content1[i] + content2[i]) / 2.0;

		difference = (mean - content1[i]) * Viscosities[i];

		difference *= (gravityForce > 0.6 * min(Densities[i], 1));

		difference -= ((volume.x + content1[i] + difference) > meanVolume) * (volume.x + content1[i] + difference - meanVolume);

		difference += ((volume.y + content2[i] - difference) > meanVolume) * (volume.y + content2[i] - difference - meanVolume);

		content1[i] += difference;
		content2[i] -= difference;
	}


## Pressure
Now, we have discussed the element specific factors of our fluid simulation, that influence the spread of fluids. In our simulation, we also have a third element-independent factor: pressure. If you imagine a water in levels, then the concentration of the water increases as the level is deeper. The water is compressed by the upper layers. When diving, you can feel this as increasing pressure on the ears. This pressure also causes the squaring of the water in a u-shaped pipe, as you can see in the image below. In our simulation, just with the use of the previously shown computations, the water would not square. Of course, that would be unrealistic. Introducing pressure is really simple like shown in [this](http://w-shadow.com/blog/2009/09/01/simple-fluid-simulation/) 2D fluid simulation. He has established that the lower of two horizontally adjacent cells can take more content than the upper one. We use the same concept. By trying out we have figured out, that it is the best for our simulation, when the lower cell can take 1.2 times as much as the upper one. The introducing of pressure makes itself felt only in one place, in the calculation of the *maxVol* value, that is used by the update rule for the density.

	half maxVol = max((volume.x + volume.y) / 2 * 1.2, 1);

## Gas
Gas behaves a little bit different than fluids, because it is not bound to the gravity, at least in our simulation. As already mentioned, the densities of gas are between 0 and 1. This value determines in which vertical direction the gas spreads most. Gas with density values less than 0.5 tend to soar, while values greater than 0.5 mean falling, as can be seen in the code below. In our simulation, ideal gas should have a value of 0.5 to spread equally in all directions. In reality gas spreads very quickly. To simulate this, it is necessary to give it a viscosity greater than 1. But beware to use a value greater than 1.5, because this leads to chaotic behaviour.

