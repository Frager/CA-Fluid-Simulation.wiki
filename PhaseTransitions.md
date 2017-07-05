# State of Matter & Phase Transitions

Phase transitions are rarely part of fluid simulations. For games, it is easier to script such things. We want to change this with our project. It should be easy to cause phase transitions based on temperature changes and to keep the system consistent. For the sake of simplicity, we have omitted the solid state (this would mean transforming a solid into a RigidBody) and laid the focus on liquid and gaseous. The temperature of course, not only cause phase transitions, it also affects the density and viscosity of fluids. Instead of using the temperature in the update rules for [density and viscosity](https://github.com/Frager/CA-Fluid-Simulation/wiki/CellularAutomaton) we decided to use a simpler approach: We increase the states of matter of a fluid by intermediate states. So, if it is needed it is possible for example to differ between water at 5°C and water at 90°C. But how are these states of matter part of the cellular automaton? We have included them as separate elements in the system. This of course causes a higher memory requirement, but we don't have to change anything in the previous update rules. Let's talk now about the interesting part, the implementation. For the phase transitions, we need two new things in our cellular automaton. The first thing is a global array like the ones that store the density and viscosity values. In this array we store the temperature that cause a phase transition and the id of the element after the phase transition (In our implementation we used two arrays). The phase transition happens in the flowing code, you can find in the vertical update:

	for (i = NUMBER_OF_ELEMENTS - 1; i >= 0; --i)
	{
		if (newGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].content[i] > 0.2)
		{
			if (currentGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].temperature >= AggregationChangeTemperatures[i].x)
			{
				newGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].temperature -= 2;
				newGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].content[i] -= 0.2;
				newGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].content[AggregationChangeElements[i].x] += 0.2;
			}
			if (currentGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].temperature < AggregationChangeTemperatures[i].y)
			{
				newGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].temperature += 2;
				newGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].content[i] -= 0.2;
				newGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].content[AggregationChangeElements[i].y] += 0.2;
			}
		}
	}

As you can see not all the amount of a fluid is transformed on reaching a threshold temperature. Instead we use a gradually transition, because it seems more natural to us. Another feature is the effect on the temperature. If you are familiar with cars, you know that the surrounding area is cooled during the vaporization and heated during condensation. For more information read the Wikipedia articles. Of course, we simplified this effect again, but it is part of our system. 
