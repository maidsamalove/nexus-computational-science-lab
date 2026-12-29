# NEXUS 4.0 — Computational Science Platform

NEXUS is a browser-based educational computational science environment combining interactive mathematics, numerical analysis, classical physics models and scientific visualization. Version 4.0 adds a dedicated numerical workbench while retaining the earlier modules.

## Existing platform modules
- Symbolic differentiation and simplification through Math.js; restricted polynomial antiderivatives
- Interactive 3D surfaces
- Fixed-step RK4 and adaptive Dormand–Prince 5(4) coupled ODE demonstrations
- Newtonian three-body mechanics using velocity-Verlet stepping
- Planar electric-field and 3D electric-potential visualization
- Bisection root finding and composite Simpson quadrature
- Fourier / spectral analysis
- Symmetric-matrix eigensolver
- Hamiltonian pendulum simulation with energy diagnostics
- Explicit finite-difference 2D heat-equation solver
- Lorenz attractor and numerical benchmark checks

## NEXUS 4.0 additions
1. **Adaptive Simpson quadrature** with recursive refinement, estimated absolute error and evaluation counts.
2. **Radix-2 Cooley–Tukey FFT and inverse FFT** with power-of-two input validation, one-sided amplitude spectrum and round-trip reconstruction error.
3. **General real 3×3 SVD** using one-sided Jacobi column orthogonalization, including a Frobenius reconstruction residual. The input matrix need not be symmetric.
4. **Two-dimensional wave equation** using a centered finite-difference time update, fixed-zero boundaries and an explicit CFL stability check.
5. **NEXUS 4.0 verification suite** with numerical reference checks for quadrature, FFT reconstruction, SVD reconstruction and the wave CFL condition.

## Run
Open `index.html` in a modern browser with an internet connection. Math.js and Plotly are loaded from public CDNs.

## Numerical scope and limitations
This is an educational research prototype, not a validated engineering package or general-purpose computer algebra system.
- Symbolic integration remains restricted to polynomial expressions.
- The original eigenvalue routine remains limited to real symmetric 3×3 matrices. The new SVD routine accepts general real 3×3 matrices.
- The original Fourier page remains a direct DFT demonstration; the NEXUS 4.0 workbench adds a radix-2 FFT implementation.
- Heat and wave solvers use finite-difference methods on simple square domains with idealized boundary conditions.
- Electromagnetic models use idealized point charges and normalized units.
- Adaptive error estimates are estimates, not guarantees of global accuracy. Perform convergence, conditioning and sensitivity studies before relying on results.

## Verification
The Research Core and NEXUS 4.0 workbench contain separate checks. Passing these selected checks does not validate every feature or establish suitability for safety-critical scientific or engineering work.

## License
See `LICENSE`.
