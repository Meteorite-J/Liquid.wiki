Even though the PIC and FLIP methods are basically the same method but with a slight difference in the velocity update, the fluid characteristics differ quite a bit. A fluid that only uses PIC is more viscous than a FLIP fluid, which is due to numerical dissipation because of the double interpolation of the velocity, but more on that in a bit. The FLIP method however, has little viscosity and is therefore very wellsuited for water effects but unwanted visible noise on the surface is present. By linearly combining the PIC and FLIP methods, one obtain a fluid which has little viscosity and is free of surface noise.

The severe numerical dissipation of the PIC method is caused by interpolation. The particle velocities are transferred to the grid through interpolation which introduces some smoothing and then the smoothed velocity values are being used to solve the new velocities with the Navier-Stokes equations and are then interpolated back to the particles replacing the
old velocities. As mentioned, due to this excessive double interpolation, a PIC fluid will appear more viscous than a FLIP fluid. Brackbill and Ruppel solved this problem by instead of interpolating the newly calculated velocities to the particles from the grid and replacing the velocities, they interpolated the change in velocity and added it to the already existing particle velocities. By doing so, only smoothing from one interpolation is performed and thus the smoothing is not accumulated as in the PIC method and makes the FLIP method almost free of numerical dissipation. Below follows a step-wise method-of-solution for a PIC/FLIP fluid simulation and a more in-depth view of the different steps.

1. Initialize the grid and the particle positions and velocities.

2. Transfer particle velocities to a staggered grid.

3. FLIP: Save a copy of the grid velocities.

4. Calculate and apply external forces.

5. Enforce the Dirichlet boundary condition.

6. Classify all voxels as fluid, solid or air.

7. Calculate the pseudo-pressure gradient using a Preconditioned Conjugate Gradient method.

8. FLIP: Update particle velocities by subtracting the new grid velocities from the saved grid velocities, interpolate and add the difference to the particle velocities.

9. PIC: Update particle velocities by interpolating and replacing the old velocities with the new grid velocities to the particles.

10. PIC/FLIP: Update the particle velocities by taking the interpolated FLIP and PIC velocities from 8. and 9. and for each particle weigh the PIC and FLIP velocities with a factor α between zero and one.

11. Update the particle positions with an ODE solver with the newly created velocities.







