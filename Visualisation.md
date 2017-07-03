# The Visualisation

In our fluid simulation are two types of visualisation. The voxelised one and one based on the *marching cubes algorithm*. Because the last one is more famous, more realistic and therefore more used, we will discuss it first in the following part. Experts in the topic of fluid simulation/rendering probably miss the *Screen Space Fluid Rendering* (SSFR). Because our simulation is meant to be VR ready, SSFR is not an option, because it is based on post-processing effects. Such effects are expensive operations, but in case of a VR application they must be executed twice (one time per eye). Nevertheless, we are about to implement SSFR, because it could be a prettier alternative to the marching cubes algorithm for non-VR applications.



## The Colouring

All the following methods generate meshes and use shader for correct lighting. But since we are using different elements it is necessary to give them a different look, to be able to distinguish them. We use the simple concept of different colours. Of course, this is only relevant, when you use different fluids in your simulation. When you only use one, you can use textures, etc. to have a perfect look. That every pixel has the right colour, we use a 3D-texture. The texture coordinates, are the non-transformed vertices of the mesh, since every method produces the mesh, scaled, that the coordinates are axis-aligned in the range from 0 till 1. The 3D-texture is filled by a compute shader, which essentially consists only of the following lines: 


	half4 color = half4(0, 0, 0, 0);

	for (uint i = 0; i < NUMBER_OF_ELEMENTS; ++i)
	{
		//User defined colours for each element are stored in a global array
		color += (cell.content[i] / cell.volume) * Colors[i];
	}



## The Marching Cubes Algorithm

The marching cubes algorithm is a common way for rendering Smooth Particle Hydrodynamics (SPH). It would be getting to far away from the issue to explain the functioning of the marching cubes algorithm, but who is interested or not familiar with it, finds on this link a helpful introduction. By the way our implementation is based upon the code example on this [website](http://paulbourke.net/geometry/polygonise/). Paul Bourke describes on the page, how the marching cubes algorithm is used to visualize a three-dimensional scalar field. But in our simulation, we have no scalar field but instead we have a cellular automaton, and that is very similar. The difference is, that a scalar field contains only one value per cell, while out cellular automaton has multiple values. The question is, how to use the data of the cellular automaton or rather which data to use. The solution is extremely simple: We use the volume of a cell. Of course, we only want to visualise cells with content, therefore with a volume greater than zero. For that case, we change the if-statements in Bourkes implementation. 

       if (grid.val[0] > 0) cubeindex |= 1;
       if (grid.val[1] > 0) cubeindex |= 2;
       if (grid.val[2] > 0) cubeindex |= 4;
       if (grid.val[3] > 0) cubeindex |= 8;
       if (grid.val[4] > 0) cubeindex |= 16;
       if (grid.val[5] > 0) cubeindex |= 32;
       if (grid.val[6] > 0) cubeindex |= 64;
       if (grid.val[7] > 0) cubeindex |= 128;



After that he uses the value of the grid cell (grid.val[?]), to create the intersection points. Remember, these intersection points are the vertices of the resulting triangles, that form our mesh. In our case the linear interpolation, used to determine the intersection points is unnecessary. We determine the intersection points of some edges, or more precisely, the one of the horizontal edges, always to the midpoint and save the interpolation. 

	//The vector 'scale' store the distance between the cells
	if (edgeTable[cubeindex] & 1)
	{
		vertlist[0] = grid.p[0] + half3(_scale.x / 2.0, 0, 0);
	}
	if (edgeTable[cubeindex] & 2)
	{
		vertlist[1] = grid.p[1] - half3(0, 0, _scale.z / 2.0);
	}
	if (edgeTable[cubeindex] & 4)
	...

In the first moment, you could assume that this means a gradual spread of fluids and you are right! But also with interpolation the water would spread gradually. The reason for this is the grid-like nature of the cellular automaton, as you can see in image below. The use of this concept for the vertical edges, would lead to a gradually rise of water, but there is no need for that, because only when a cell is full, the top cell will be filled and so interpolation causes a constant rise of the fluids. 

> Images that shows the gradual spreadof fluids.

### Marching Cubes on GPU

Now shown it is possible to execute the marching cubes algorithm on our cellular automaton, we must face a big problem. The name 'marching cubes' is due to the 'marching' through the scalar field, to generate the polygons, as you can see in this video. This process is sequential and therefore meant to be executed on the CPU. But for this purpose, we had to load our cellular automaton out from the GPU. And even then, it's a lot of work for the CPU to march through the whole cellular automaton. The last resort is shifting the marching cubes algorithm to the GPU and parallelize it, what seems impossible, because the algorithm uses a dynamic list and therefore access needs to be synchronised. Not a job for GPU, isn't it? It is! Fortunately, HLSL gives us the solution, it's called [AppendStructuredBuffer](https://msdn.microsoft.com/en-us/library/windows/desktop/ff471448(v=vs.85).aspx). The name suggests it already. This buffer behaves like a list, to which data can be stored, without worrying about synchronisation. With this opportunity, it is possible to run our marching cubes algorithm completely parallelized on the GPU. The foolwoing commands must be used in Unity to run the marching cubes compute shader.

			//Always set the counter to zero, before updating the mesh, 
			//otherwise the triangles would be append to previous ones.
            mesh.SetCounterValue(0);

			//Set the cellular automaton as input for th amarching cubes compute shader.
            marchingCubesCS.SetBuffer(marchingCubesCSKernel, "currentGeneration", cells);

			//Run the marching cubes compute shader. The thread-group numbers 
			//must fit to the dimensions of the cellular automaton.
            marchingCubesCS.Dispatch(marchingCubesCSKernel, dimensions.x, dimensions.y * 2, dimensions.z * 2);

### Normal Calculation

The result of the marching cubes algorithm is a list of triangles. How they are rendered will be explained in the following parts, but first we take a closer look to the data, produced by the marching cubes algorithm. As already mentioned triangles are generated. This only allows us to use flat shading, since we have no information about the vertex normals. To get this information we must extend the marching cubes algorithm. In the normal case, you would generate the normal of a vertex by taking the average of the normal of all adjacent triangles. The problem is, we don't know them and it would be expensive to search them. So, we use a little trick, by calculating normal that should fit. The image below shows, how to do this. The following code is the extension to the normal marching cubes algorithm.

	if (edgeTable[cubeindex] & 1)
	{
		vertlist[0] = grid.p[0] + half3(_scale.x / 2.0, 0, 0);
		normlist[0] = (grid.val[0] > grid.val[1]) ? half3(1, 0, 0) : half3(-1, 0, 0);
	}
	if (edgeTable[cubeindex] & 2)
	{
		vertlist[1] = grid.p[1] - half3(0, 0, _scale.z / 2.0);
		normlist[1] = (grid.val[1] > grid.val[2]) ? half3(0, 0, -1) : half3(0, 0, 1);
	}
	...

![](NormalCalculation.png)

### From Buffer to Screen

Now there is only one thing left: The triangles (with normals), we stored in the Buffer must be rendered to the screen. But this is no problem, since it is supported by Unity. First we need a normal (Vertex/Geometry/Fragment) shader with a buffer-slot for the AppendStructuredBuffer from the marching cubes algorithm (tip: in Unity you need a Vertex/Fragment shader, a SurfaceShader will not work). To convert the triangles from the buffer to triangles, that are rendered, you must take use of a Geometry shader, but this topic will be discussed later. To draw a mesh, you must tell the shader how many triangles, will be rendered. This number is the number of elements in the AppendStructuredBuffer and not easy to get. In Unity you can read it about a detour. For this you need a new ComputeBuffer. With the [ComputeBuffer.CopyCount](https://docs.unity3d.com/ScriptReference/ComputeBuffer.CopyCount.html) command it is possible to store the number in the new ComputeBuffer. But that’s not the only feature of Unity. You don't have to read the number out (expensive operation!), instead you can use the [Graphics.DrawProceduralIndirect](https://docs.unity3d.com/ScriptReference/Graphics.DrawProceduralIndirect.html) command that takes the buffer as an argument. The whole thing needs only a few lines:


			//Copy the number of triangles (mesh) inside the ComputeBuffer (args).
            ComputeBuffer.CopyCount(mesh, args, 0);

			//Set the material used for rendering.
            material.SetPass(0);
			material.SetBuffer("mesh", mesh);

			//Draw the mesh
            Graphics.DrawProceduralIndirect(MeshTopology.Points, args);

### Summary

No last but not least a short summary. We used the marching cubes algorithm on the data of our cellular automaton to create the fluid-mesh. The algorithm runs completely parallelized on the GPU, so that we don't have to read the cellular automaton out from the GPU. After that we used a shader, that takes the ComputeBuffer as an input, that was filled by the marching cubes algorithm, to render the mesh.

### Shading

After the implementation of the marching cubes algorithm was discussed, the following part explains the shader, that is used to render the mesh. In the simple variation, the buffer from the marching cubes algorithm only contains triangles, like in Bourkes implementation. This only allows us to use flat-shading, since we have no information about the vertex normals. The surface normal and the triangle is computed in the geometry shader, with the following code: 

			[maxvertexcount(3)]
			void geom(point GS_INPUT p[1], inout TriangleStream<PS_INPUT> triStream)
			{
				PS_INPUT pIn = (PS_INPUT)0;

				//Calculate the object-normal with the cross product.
				fixed3 normal = cross(p[0].positions[2] - p[0].positions[1], 
									p[0].positions[1] - p[0].positions[0]);

				//Transform it to the world-normal.
				normal = UnityObjectToWorldNormal(normal);

				//Calculate the lighting.
				fixed NdotL = max(0, dot(normal, _WorldSpaceLightPos0.xyz));
				fixed4 light = fixed4(_LightColor0.xyz * NdotL, 1);

				for (int i = 2; i >= 0; --i)
				{
					//Create the world-position. Remember the input position values are in range from 0 till 1.
					pIn.position = UnityObjectToClipPos(p[0].positions[i] * scale + offset);

					//Use the input positions as texture coordinate for the 3D-texture.
					pIn.uv = p[0].positions[i];

					pIn.light = light;
					triStream.Append(pIn);
				}

				triStream.RestartStrip();
			}


With our extension, we also can use the pseudo vertex normals for Gouraud and Phong shading. The result is a smoother, more realistic look.

![](MCPhong.PNG)

#### Tesselation

But, with a small cellular automaton, our rendering result still looks square, like in figure 3. A simple, but expensive, solution is to scaling up the dimensions of the cellular automaton in the horizontal directions. This causes a finer grid and therefore a finer visualisation. But this is an unnecessary solution, because the square look is not caused by the data, but by the linear interpolation in the shader. A common solution for such problems is the use of a tessellation shader. A tessellation shader computes new surfaces, by subdividing the existing ones. Therefore, it can be uses to generate a smoother mesh, like explained in this [paper](https://people.eecs.berkeley.edu/~sequin/CS284/PROJ_12/Brandon/Smooth%20GPU%20Tessellation.pdf). In the following part tessellation is not explained further, who wants to get more information about it can read [here](https://www.khronos.org/opengl/wiki/Tessellation). A real tessellation shader is not yet part of our project, instead we use currently a faked tessellation inside the geometry shader. The main principle is simple and shown in the image below. This process generates three new triangles, that replace the existing one. Figure 5 shows the result. It is obvious that this is not enough, since it still looks squared. For this reason, we will not continue working on this kind of tessellation. Instead we want to replace it with a real tessellation shader some time or other.

![](Tesselation.png)

#### Rendering Multiple Fluids Separated

Who has already tried our project, will probably have noticed the Multiple-Fluids shader, which produces a similar result like the marching cubes algorithm. For only one fluid in the simulation both results are the same. It is distinguished by the fact, that it not uses the volume of a cell for the computation, but the volume of each element inside the cell. The marching cubes algorithm is therefore executed for every element. This allows us to show some effects, like multiple fluids with different densities in one container, or bubbles inside the water.

![](Scene03.png)

## Voxel-Visualisation
Another type of visualisation is the voxel-visualisation. It generates a voxelised look and can be used in games like *Minecraft*. The algorithm is like the marching cubes algorithm. Depending on the neighbourhood of a cell, polygons are created, in this case quads instead of triangles. The implementation is not discussed here. The code is rather short and easy to understand. Besides there are more efficient solutions than ours. This kind of visualisation is not only interesting for games like Minecraft, but is also suitable for debugging, since it better mirrors the structure of the cellular automaton than the marching cubes variant. 

![](VoxelVisualisation.PNG)

## Screen Space Fluid Rendering
As already mentioned in the beginning we also want to use SSFR for the visualisation. Now, only the basic steps are implemented. We refer to this [presentation](http://developer.download.nvidia.com/presentations/2010/gdc/Direct3D_Effects.pdf). 
