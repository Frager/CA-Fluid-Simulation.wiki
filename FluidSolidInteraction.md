# Fluid-Solid Interaction
The fluid-solid interaction is the main part of fluid simulations. It makes the whole thing meaningful, otherwise every simulation with the same fluid-parameters would run in the same way. The fluid-sold interaction is therefore part of our simulation too, even if the fluid-fluid interaction is the main part. We differ between in our simulation static and dynamic obstacles.

## Static obstacles
As the name already suggest are static obstacles objects, that are not moved by the simulation. This does not mean that the can’t be moved at all, for example influences from outside the simulation may cause such a movement. An example for such an object is the container, in which the fluid is located. It is possible to move the container and therefore the fluid, but it is not possible for the fluid the move the container. At the moment it is not possible to move the static obstacles, this is the topic of further iterations! In the chapter about the cell-structure is mentioned that static obstacles are represented inside the CA with a negative volume (blocked cell), but what does that mean? It is a simple break-condition, that ensures that a cell with a negative volume can't take any fluid. This query is checked in the beginning of every update function:
By breaking the update, the cell is never considered and therefore never filled with any fluid. Because the dual-cell update always change the cell pairs, the neighbours of the blocked cells remain still part of the system.

	//Due to rounding errors, we have not taken a direct comparison with -1.
	if (currentGeneration[ADDRESS(id.x, (id.y * 2 + offset.y), id.z, size)].volume < -0.5 ||
		currentGeneration[ADDRESS(id.x, (id.y * 2 + offset.y + 1), id.z, size)].volume < -0.5)
	{
		return;
	}

Up to this point it still has to be clarified which cells are blocked. This happens before the first update starts. First, the area in the world, where the fluid simulation is located, is scanned. Then, all objects inside the area are measured and every cell they touch will be blocked. At the moment this only works for cubic objects.

## Dynamic Obstacles
For the viewer, dynamic obstacles are more interesting. These are objects, that can be moved by the simulation, by e.g. swimming on a fluid. This point is very interesting for our simulation, as you can see in this [video](https://www.youtube.com/watch?v=Z50jEi1igNQ), because objects swim, according to their density, on some fluids, while they sink on others. The principle is the same as with the fluid-fluid interaction. Is the density of an object lower as the fluid it is in, than it rises up, otherwise it sinks. The problem with the embedding of dynamic obstacles into the simulation is their representation inside the system. An elegant solution for this problem gives us [Nvidias FLEX](https://developer.nvidia.com/flex) engine, in which sold bodies as well as fluids are represented by particles. While static obstacles are represented by cells with a negative volume, this concept is not so easy to implement for dynamic obstacles. So we decided to not make them part of the CA, but they are part of the simulation and use the CA. This is done by querying for an object, its location in the CA. The content of the cell and the dnesity of the object determine the force that is applied to the object.

		//Apply only a force if the cell, the object is in, is filled, otherwise the gravity force works.
        if (floatHeight > 0)
        {
            forceFactor = 1f - ((position.y - waterLevel) / floatHeight);

            forceFactor *= (1.5f + Time.deltaTime * 50f);

            if (forceFactor > 0f)
            {
                upLift = -Physics.gravity * (forceFactor - rb.velocity.y * bounceDamp);
                rb.AddForceAtPosition(upLift, floatingPoint);
            }
        }
