This page presents the visible elements of the demo, and also summarizes their implementation.

## Initial View
![Initial view of the demo scene at launch](images/walkthrough/initial_view.PNG)

## Demo Elements

### Lit, Textured Spheres
![Array of spheres, all textured and lit with Phong lighting](images/walkthrough/spheres.PNG)

As currently configured (`nColumns` and `nRows` in `configFiles\geometry\asteroid.txt`), each sphere is made up of 400 rectangular sections and 40 triangular sections (there are 20 triangles forming each of the north and south poles). A texture has been mapped to the vertices of the mesh, and is being lit by a single point source light using the [Phong reflection model](https://en.wikipedia.org/wiki/Phong_reflection_model)

#### Implementation of Textured Geometry
Textured geometry was achieved through the coordination of two systems: The first is the abstract `Texture`
class, which is responsible for binding textures to the pipeline and creating and binding texture
sampler objects. The `Texture` class is inherited by `TextureFromDDS`, which uses the DirectX
Toolkit’s DDS texture loader to create textures and shader resource views for the textures.

The second system supporting textured geometry is the set of classes that inherit from
`IGeometryRenderer` and encapsulate shader and constant buffer setup and updating, as well as
pipeline execution. The `Shader` class, which is used by most derived classes of
`IGeometryRenderer` to create and bind shaders, accepts filepaths of HLSL source code from
configuration data. Therefore, creating texture-aware shaders is a matter of configuring `Shader`
class instances to compile HLSL shader files that make use of textures.

### Warping Rectangular Meshes
![Line of quads, each with its own combination of lighting, texture, and debugging or normal vertex winding order](images/walkthrough/quads.PNG)

### Particle Effects
![Four particle effects: Conical burst, spherical burst, something like ball lightning, and a tube-shaped flow of particles](images/walkthrough/particle_effects.PNG)

### Screen-Space Special Effects

#### Motion Blur
![View of the tube-shaped particle system under the motion blur effect](images/walkthrough/motion_blur.PNG)

#### Appearance with no active effects
![View of the tube-shaped particle system without screen-space special effects](images/walkthrough/no_ssse.PNG)

#### Ripple/Shockwave Effect
![View of the tube-shaped particle system with a screen-space ripple effect](images/walkthrough/shockwave.PNG)