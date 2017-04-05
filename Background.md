In order to understand how the different steps of the method work, some background information is needed. This section contains an explanation of the fundamental equations, a brief repetition of relevant vector calculus and a short description
of the infamous Stable Fluids method. It also explains the difference between the Eulerian and the Lagrangian viewpoints as well as the benefits of using a staggered grid.

### Governing equations

## Navier-Stokes equations

The two equations governing fluid flow are called the Navier-Stokes equations.

## Representing fluids

There are two common ways of representing fluids which are based on completely different viewpoints. One way is to think of the fluid as a collection of tiny particles, or atoms, which together make up the volume of the fluid. This representation is a Lagrangian representation and has given rise to a whole family of purely particle-based fluid simulations of which smoothed particle hydrodynamics, or SPH is the most common. These methods can be beneficial as their definition is intuitive and understandable but have a great flaw. The calculations are based on the assumption that the particle density always is sufficient. This is not the case as particles are able to spread out, allowing for regions with low density. In these regions, the calculations become less accurate as there simply is not enough information stored in the nearby particles.

Another way of representing fluids is from the Eulerian point of view. For this representation, the fluid is observed from
a domain of interest which is divided into a number of cells. This forms a grid, which is why the Eulerian representation also is known as the grid-based representation. Grid-based representations do not suffer from the same problems with low density regions as particle-based representations do. Instead, other problematic issues arise. In order for the fluid surface to be detailed enough, the grid must consist of a multitude of cells. It is not uncommon for purely grid-based fluid simulations to use millions of cells. This effect is due to the Nyquist criterion which states that the sampling frequency of a signal must be twice that of the highest frequency component. In other words, the simulation is only guaranteed to capture surface details larger than the magnitude of two cell widths. This is why the number of cells must be extremely large for purely grid-based methods.

A fluid simulation can also use a hybrid method, which combines the surface capturing possibilities of a particle-based
method and couples it with an auxiliary grid to enforce accurate mass conservation. Such a method is explained in detail in the method section. The liquid project is implemented using this method.

