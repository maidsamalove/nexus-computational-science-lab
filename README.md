# NEXUS 3.0 — Computational Science Platform

NEXUS is a browser-based educational computational science environment. It combines interactive mathematics, numerical analysis, classical physics models and scientific visualization.

## Modules
- Symbolic expression operations and polynomial antiderivatives (limited symbolic scope)
- Interactive 3D surfaces
- ODE integration and adaptive coupled-system demonstrations
- Newtonian gravitational mechanics
- Electric-field and potential visualization
- Root finding and numerical quadrature
- Fourier / spectral analysis
- Symmetric-matrix eigensolver and derived singular values
- Hamiltonian pendulum simulation with energy diagnostics
- Explicit finite-difference 2D heat-equation solver
- Research Core: Dormand–Prince 5(4) integration of the Lorenz system and numerical benchmark checks

## Run
Open `index.html` in a modern browser with an internet connection. Math.js and Plotly are loaded from public CDNs.

## Numerical scope and limitations
This is an educational research prototype, not a validated engineering package or general-purpose computer algebra system.
- The symbolic integration feature handles a restricted polynomial syntax only.
- The current eigenvalue routine is restricted to real symmetric 3×3 matrices; the reported singular values are derived from eigenvalues of AᵀA.
- The Fourier module uses a direct discrete Fourier transform, not an optimized FFT.
- The PDE module currently demonstrates the 2D heat equation with an explicit finite-difference scheme and a stability restriction.
- Electromagnetic visualizations use idealized point charges and normalized units.
- Adaptive solvers estimate local error. Users should perform convergence and sensitivity studies for serious work.

## Verification
The Research Core includes benchmark checks for a Dormand–Prince step and Simpson quadrature, plus a matrix trace identity. Passing these checks does not validate every module.

## License
See `LICENSE`.
