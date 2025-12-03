# CDNozzle
This is for my personal project where I'm going to 3D print a converging-diverging (cd) nozzle and rig it up to a pressure tank and load sensor to verify mathmatical models.
All `Nozzle [x]N.step` files have a 1 inch long 1/4" NPT threaded section attached to the converging section so it can be hooked up to a pressure line.

Design Parameters for Rendered Nozzles
- $P_0 = 80~\text{psi}$
- $T_0 = 300~\text{K}$
- $P_amb = 101326~\text{kPa}$
- $R = 287.15~\frac{\text{J}}{\text{kg}\cdot\text{K}}$
- $\gamma = 1.4$

All of these can be changed in `NozzleSolver.ipynb`. To generate the `step` files for the nozzles, I used a configuration table in Autodesk Fusion 360. This is just a personal preference, any CAD software can be used.

### Index
- `NozzleSolver.ipynb` - Calculates nozzle geometry and other information that could be interesting
- Nozzles
    - `Nozzle 30N.step` - Expected 30N Thrust
    - `Nozzle 40N.step` - Expected 40N Thrust
    - `Nozzle 50N.step` - Expected 50N Thrust
    - `Nozzle CFD.step` - 50N Thrust Nozzle but with no threading and a longer section before the converging portion to allow fully developed flow for CFD analysis.