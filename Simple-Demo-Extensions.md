Most of the following images show only some of the objects that are present in the full demo scene.
Preventing specific objects from displaying is relatively simple:

- The display of all particle effects can be turned off by setting the `demoMode` parameter on Line 104 of `configFiles/GameState.txt` to `false`.
- The sphere and rectangle models can be made invisible by setting their transparency values to zero (`transparencyMultiplier` parameters in the `configFiles/geometry/asteroid.txt` and `configFiles/geometry/quad/quad[0-7].txt` files, respectively). Stopping them from being constructed altogether will require modifying the C++ code. Transparency does not behave very intuitively, however, as:
  - A transparent object drawn before an object which is behind it will appear opaque. This is a well-known quirk of the z-buffer algorithm.
  - Transparent objects will appear black when screen-space special effects are active, because
    the background colour of the first rendering pass is black, whereas the background colour of the second rendering pass is not quite black, as configured in `configFiles/ssse/ripple.txt` and `configFiles/ssse/smear.txt` (the `backgroundColor` parameter).

### Another view of the conical and spherical particle systems
![Another view of the conical burst and spherical burst particle systems](images/mods/jet_with_explosions.PNG)

### Variations on the tubular particle system
![Tubular particle system formed into a figure-8](images/mods/spline_figure8_with_fireworks.PNG)
![A more complicated loop formed by the tubular particle system](images/mods/spline_complex_particle_loop.PNG)

### Larger arrays of sphere models
![A large lattice of lit, textured sphere models](images/mods/textured_sphere_array.PNG)
![A large lattice of lit, but untextured sphere models](images/mods/untextured_sphere_array.PNG)