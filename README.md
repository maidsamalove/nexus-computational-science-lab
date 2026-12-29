# NEXUS | Computational Science Laboratory

NEXUS is an interactive browser-based laboratory for mathematical visualization, numerical analysis and introductory computational physics. It is designed as a modular learning and experimentation environment rather than a single-purpose calculator.

![NEXUS](https://img.shields.io/badge/NEXUS-Computational%20Science-65e2e0?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-web-lightgrey?style=for-the-badge)

## Modules

| Module | What it does | Core ideas |
|---|---|---|
| Function Studio | Plots a user-entered real function over a selected domain | Function evaluation, sampling, Cartesian plots |
| ODE Solver | Numerically integrates a first-order initial value problem | Classical fourth-order Runge–Kutta (RK4) |
| Orbital Mechanics | Simulates a test particle in a central inverse-square field | Newtonian gravity, velocity-Verlet integration |
| Wave Laboratory | Combines two harmonic waves and plots the resultant | Superposition, phase, interference |
| Matrix Laboratory | Calculates sums, products, transpose, determinant, inverse and trace | Linear algebra |

## Run locally

No build system or package installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. For the most reliable local development experience, run a static server from the project directory:

   ```bash
   python -m http.server 8000
   ```

4. Visit `http://localhost:8000`.

The graphing modules use Plotly.js from its public CDN. Google Fonts are also loaded remotely. An internet connection is needed for those external assets; the rest of the application is plain HTML, CSS and JavaScript.

## Function syntax

The function studio uses a small restricted expression parser. It does not evaluate arbitrary JavaScript. Supported operators are `+`, `-`, `*`, `/`, `^`, and parentheses. Supported functions include:

`sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `sqrt`, `abs`, `log`, `log10`, `exp`, `sinh`, `cosh`, `tanh`, `floor`, `ceil`.

Constants: `pi`, `e`. Variable: `x`.

Examples:

```text
sin(x) * exp(-0.08*x)
sqrt(abs(x))
cos(x)^2 + sin(x)^2
log(x^2 + 1)
```

The ODE solver accepts expressions in `x` and `y`, for example `x - y`, `y*(1-y)`, or `-2*y + sin(x)`.

## Numerical methods and model notes

### RK4 initial value solver

For an initial value problem `y' = f(x,y)`, the solver advances each step using:

```text
k1 = f(x_n, y_n)
k2 = f(x_n + h/2, y_n + h*k1/2)
k3 = f(x_n + h/2, y_n + h*k2/2)
k4 = f(x_n + h,   y_n + h*k3)
y_(n+1) = y_n + h*(k1 + 2*k2 + 2*k3 + k4)/6
```

The method has fourth-order global accuracy for sufficiently smooth problems under the usual assumptions. Numerical error still depends on the step size and the behaviour of the particular differential equation.

### Orbital mechanics

The orbit module uses normalized units and a planar test-particle model around a fixed central mass. The acceleration is proportional to `-r / |r|^3`. A velocity-Verlet step updates position and velocity using half-step velocity estimates. The central body does not move, so this is not a full two-body barycentric simulation. The visualization is educational and should not be interpreted as a precision ephemeris.

### Wave superposition

The module plots `y1 = A1 sin(kx)` and `y2 = A2 sin(kx + φ)`, alongside their sum. It is a static spatial snapshot, not a time-dependent wave propagation simulation.

### Matrix operations

The matrix laboratory supports square matrices of order 2 and 3. The inverse is unavailable when the determinant is numerically close to zero.

## Project structure

```text
nexus-lab/
├── index.html   # Application structure and module views
├── styles.css   # Responsive visual system
├── app.js       # Numerical methods, simulations and UI logic
├── README.md    # Documentation
├── LICENSE      # MIT license
└── .gitignore   # Common local files to ignore
```

## Roadmap

Potential research-grade extensions:

- Adaptive Runge–Kutta integration and error estimation.
- Symbolic differentiation and expression simplification.
- Complex-plane function visualization.
- Eigenvalues, eigenvectors and singular-value decomposition.
- Coupled ODE systems and phase-space portraits.
- N-body gravity with energy and angular-momentum diagnostics.
- Fourier transforms and time-dependent wave packets.
- Unit-aware quantities and dimensional analysis.
- Automated tests for numerical kernels and parser edge cases.

## Limitations

NEXUS is an educational computational project, not a certified scientific instrument. Numerical outputs should be checked against analytical solutions, convergence tests or trusted reference implementations before being used in serious scientific work.

## License

MIT. See [LICENSE](LICENSE).
