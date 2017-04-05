This was the first successful technique that allowed incompressible fluids to flow properly without too much distortion requiring the calculations to be “reset” by hand as with the Particle-In-Cell method.

Specifically in the liquid app, we use a staggered MAC grid, and this means:
* velocity grid width = grid width + 1
* velocity grid height = grid height + 1 
* velocity grid depth = grid depth + 1
* A scalar for cell [i, j, k] is positionally located at [i + 0.5, j + 0.5, k + 0.5].
* x velocity for cell [i, j, k] is positionally located at [i, j + 0.5, k + 0.5].
* y velocity for cell [i, j, k] is positionally located at [i + 0.5, j, k + 0.5].
* z velocity for cell [i, j, k] is positionally located at [i + 0.5, j + 0.5, k].

The boundaries are the boundaries of the grid. A grid cell can either be fluid, air (these are tracked by markTexture) or is a wall (implicit by position).
