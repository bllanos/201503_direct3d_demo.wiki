Most of the following images show only some of the objects that are present in the full demo scene.
Preventing specific objects from displaying is relatively simple:

- The display of all particle effects can be turned off by setting the `demoMode` parameter on Line 104 of `configFiles/GameState.txt` to `false`.
  - Individual particle effects can be turned off by setting `nExplosions` in `configFiles/GameState.txt`
    or `GAMESTATEWITHPARTICLES_DEMO_NJETS`, `GAMESTATEWITHPARTICLES_DEMO_NLASERS` or `GAMESTATEWITHPARTICLES_DEMO_NBALLS` in `engine/header/GameStateWithParticles.h` to zero.
- The sphere and rectangle models can be made invisible by setting their transparency values to zero (the `transparencyMultiplier` parameters in the `configFiles/geometry/asteroid.txt` and `configFiles/geometry/quad/quad[0-7].txt` files, respectively). Stopping them from being constructed altogether will require modifying the C++ code. Transparency does not behave very intuitively, however, as:
  - A transparent object drawn before an object which is behind it will appear opaque. This is a well-known quirk of the z-buffer algorithm.
  - Transparent objects will appear black when screen-space special effects are active, because
    the background colour of the first rendering pass is black, whereas the background colour of the second rendering pass is not quite black, as configured in `configFiles/ssse/ripple.txt` and `configFiles/ssse/smear.txt` (specifically the `backgroundColor` parameter).

### Another view of the conical and spherical particle systems
![Another view of the conical burst and spherical burst particle systems](images/mods/640x350_jet_with_explosions.PNG)
[Full-size image](images/mods/jet_with_explosions.PNG)

This is just a less-cluttered image created by moving the camera around so that the spheres and rectangular meshes are not visible.

### Variations on the tubular particle system

#### Simpler, closed loop
![Tubular particle system formed into a figure-8](images/mods/640x350_spline_figure8_with_fireworks.PNG)
[Full-size image](images/mods/spline_figure8_with_fireworks.PNG)

#### Complicated, closed loop
![A more complicated loop formed by the tubular particle system](images/mods/640x350_spline_complex_particle_loop.PNG)
[Full-size image](images/mods/spline_complex_particle_loop.PNG)

The path of the particles in the stream can be altered by modifying the parameters in the section called "Detailed laser particle system external configuration" of `configFiles/GameState.txt`. It would take a while to explain what each parameter does, unfortunately, but it is possible to find some documentation in the code.
The actual endpoints of the path are hardcoded on Lines 1039 and 1045 of `engine/cpp/GameStateWithParticles.cpp`.

The motion and appearance of the particles is configured in `configFiles/geometry/laser.txt`. Many of the parameters in the "UniformRandomSplineModel geometry configuration" section loosely correspond to the documentation starting on Line 80 of `engine/header/geometry/vertexTypes.h`.

### Larger arrays of sphere models

#### More spheres
![A large lattice of lit, textured sphere models](images/mods/640x350_textured_sphere_array.PNG)
[Full-size image](images/mods/textured_sphere_array.PNG)

To change the dimensions of the grid of spheres, modify the parameters in the "Asteroids external configuration" section of `configFiles/GameState.txt`.

#### Spheres without a texture image
![A large lattice of lit, but untextured sphere models](images/mods/640x350_untextured_sphere_array.PNG)
[Full-size image](images/mods/untextured_sphere_array.PNG)

In this screenshot, the texture coordinates of the sphere meshes are being displayed as colours, rather than being used to lookup colours from a texture (loaded from an image file, for instance). Texturing can be turned off by setting `renderAlbedoTexture` to `false` in `configFiles/geometry/asteroid.txt`.
