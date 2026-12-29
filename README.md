# NEXUS 5.0 — Unified Scientific Computing Environment

NEXUS is a browser-based educational scientific-computing prototype. This upgrade builds on the NEXUS 4.0 source and adds a fifth-generation computational layer.

## NEXUS 5.0 additions

- **General symmetric eigensolver:** Jacobi rotations for real symmetric matrices from 2×2 through 8×8, with eigenpair residual and orthogonality diagnostics.
- **Poisson PDE solver:** five-point finite differences and successive over-relaxation (SOR) for a zero-Dirichlet unit-square problem. Reports the discrete RMS residual and comparison with a manufactured continuous solution.
- **3D vector-field visualization:** Plotly cone rendering of an idealized two-charge inverse-square field in normalized units.
- **Symplectic mechanics:** velocity-Verlet integration of a nonlinear pendulum with phase-space and Hamiltonian-drift diagnostics.
- **Verification suite:** eigensystem residual, Poisson residual, and symplectic energy diagnostic.

## Files

- `index.html` — application structure and module interfaces
- `styles.css` — responsive dark scientific interface
- `app.js` — numerical algorithms and visualization logic
- `.gitignore` — common local development exclusions
- `LICENSE` — existing project license

## Deploy on GitHub Pages

1. Extract this archive.
2. In the repository, choose **Add file → Upload files**.
3. Upload and replace `index.html`, `styles.css`, `app.js`, and `README.md`. Keep the existing `LICENSE` and `.gitignore`.
4. Commit to the `main` branch.
5. Wait for GitHub Pages to rebuild, then reload the site.

## Dependencies

The application uses Math.js and Plotly.js from jsDelivr CDN. An internet connection is required for these libraries.

## Scientific limitations

This is an educational prototype, not a validated scientific or engineering package. The eigensolver is for real symmetric matrices only. The Poisson solver uses a fixed square grid and zero Dirichlet boundaries. The vector field is an idealized electrostatic model and is not a full Maxwell solver. The mechanics module is a dimensionless pendulum model. Perform independent convergence, stability, conditioning and physical-model validation before relying on results.
