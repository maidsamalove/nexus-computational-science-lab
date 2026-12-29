# NEXUS 2.0 | Computational Science Laboratory

NEXUS 2.0 is a browser-based educational computational environment combining symbolic mathematics, multivariable visualization and numerical physics models.

## Modules
- **Symbolic mathematics:** symbolic differentiation and expression simplification using math.js.
- **3D surface explorer:** interactive surface plots for z=f(x,y).
- **ODE solver:** classical fourth-order Runge–Kutta integration for y'=f(x,y).
- **N-body mechanics:** planar three-body Newtonian gravity with pairwise forces, Plummer-style softening and velocity-Verlet integration.
- **Electromagnetism:** electric potential contours and sampled electric-field directions for two point charges.
- **Numerical analysis:** bisection root finding and composite Simpson quadrature.

## Deploy on GitHub Pages
Keep `index.html`, `styles.css`, and `app.js` in the repository root. In Settings → Pages choose **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Dependencies
Plotly.js and math.js are loaded from public CDNs. An internet connection is required for these libraries and Google Fonts.

## Numerical model notes
The ODE solver uses fixed-step RK4. The gravity model is a dimensionless planar three-body demonstration, not a precision ephemeris. The electric field uses normalized Coulomb units with k=1 and excludes samples near charge singularities. Simpson quadrature uses 1,000 even subintervals. Bisection requires a sign-changing bracket.

## Validation and limitations
This is an educational project, not certified scientific software. Numerical accuracy depends on step size, model assumptions, floating-point arithmetic and conditioning. Compare against analytical solutions where available and perform convergence studies before relying on results. Symbolic integration, general PDE solving, relativistic dynamics, Maxwell time evolution and arbitrary coupled ODE systems are not implemented in this release.

## License
MIT. See `LICENSE`.
