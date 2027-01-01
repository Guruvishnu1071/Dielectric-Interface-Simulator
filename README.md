# Dielectric Interface Simulator

An interactive educational simulator for studying **electrostatic boundary conditions at a planar interface between two dielectric materials**.

This project pairs a rigorous electrostatic boundary-condition solver with an interactive browser-based visualization. Users can vary material permittivities, incident electric field magnitude, incident angle ($0^\circ$–$180^\circ$), and free surface charge density to inspect how normal and tangential electric field components, flux densities, polarization, and energy densities behave across a dielectric–dielectric boundary.

## Repository Structure

```text
Dielectric-Interface-Simulator/
├── README.md
├── simulator/
│   └── index.html
└── docs/
    ├── Technical-Case-Study.pdf
    ├── Verification-Report.pdf
    └── Browser-Testing-Checklist.pdf
```

## Mathematical Model

Let Medium 1 (left) and Medium 2 (right) be linear, homogeneous, isotropic dielectrics separated by a planar vertical interface, with unit normal $\mathbf{a}_{n12}$ directed from Medium 1 toward Medium 2. Their absolute permittivities are:

$$
\varepsilon_1 = \varepsilon_0 \varepsilon_{r1}, \qquad \varepsilon_2 = \varepsilon_0 \varepsilon_{r2}
$$

where $\varepsilon_0 = 8.8541878188 \times 10^{-12}\ \text{F/m}$ is the permittivity of free space, and $\varepsilon_{r1}$, $\varepsilon_{r2}$ are the relative permittivities of Medium 1 and Medium 2.

### 1. Incident Field Decomposition

For an incident electric field of magnitude $|E_1|$ oriented at angle $\theta_1 \in [0^\circ, 180^\circ]$ measured from the interface normal $\mathbf{a}_{n12}$:

$$
E_{1n} = |E_1|\cos\theta_1, \qquad E_{1t} = |E_1|\sin\theta_1
$$

At exact boundary angles, the solver enforces $E_{1t} = 0$ at $\theta_1 = 0^\circ$ and $180^\circ$, and $E_{1n} = 0$ at $\theta_1 = 90^\circ$.

### 2. Tangential Electric-Field Continuity

From the conservative nature of the electrostatic field ($\oint \mathbf{E}\cdot d\mathbf{l} = 0$), the tangential electric field component is continuous across the interface:

$$
E_{1t} = E_{2t}
$$

### 3. Normal Electric-Flux-Density Condition

From Gauss's law ($\oint \mathbf{D}\cdot d\mathbf{S} = Q_{\text{free}}$), the discontinuity in the normal component of electric flux density equals the free surface charge density $\rho_s$ at the interface:

$$
D_{2n} - D_{1n} = \rho_s
$$

Substituting $D_{1n} = \varepsilon_1 E_{1n}$ and $D_{2n} = \varepsilon_2 E_{2n}$ yields the normal electric field in Medium 2:

$$
E_{2n} = \frac{\varepsilon_1 E_{1n} + \rho_s}{\varepsilon_2}
$$

### 4. Resultant Field Magnitude and Orientation

The magnitude and orientation angle of the resulting electric field in Medium 2 are:

$$
|E_2| = \sqrt{E_{2n}^2 + E_{2t}^2}
$$

$$
\theta_2 = \operatorname{atan2}(E_{2t}, E_{2n}) \in [0^\circ, 180^\circ]
$$

When $|E_2| = 0$ (zero incident field with $\rho_s = 0$, or exact normal-field cancellation where $\varepsilon_1 E_{1n} + \rho_s = 0$ and $E_{1t} = 0$), $\theta_2$ is reported as `Undefined` to prevent invalid `0/0` angular calculations.

### 5. Charge-Free Field-Orientation Relation

When the interface is charge-free ($\rho_s = 0$) and $\theta_1 \notin \{0^\circ, 90^\circ, 180^\circ\}$, combining the two boundary conditions gives the electrostatic field-orientation relation:

$$
\frac{\tan\theta_1}{\tan\theta_2} = \frac{\varepsilon_{r1}}{\varepsilon_{r2}}
$$

### 6. Polarization, Bound Surface Charge, and Energy Density

In each dielectric medium ($i \in \{1, 2\}$), the polarization, interfacial bound surface charge density, and electrostatic energy density are given by:

$$
\mathbf{P}_i = \varepsilon_0(\varepsilon_{ri} - 1)\mathbf{E}_i
$$

$$
\rho_{ps} = P_{1n} - P_{2n}
$$

$$
w_{e,i} = \frac{1}{2}\varepsilon_i |E_i|^2
$$

## Simulator Features

- **Interactive Parameter Controls**: 12 dielectric material presets per medium, relative permittivity sliders ($\varepsilon_{r1}, \varepsilon_{r2} \in [1.0, 80.0]$), incident field magnitude ($|E_1| \in [0, 500]\ \text{V/m}$), full $0^\circ$–$180^\circ$ incident angle control (slider, numeric input, and direct canvas vector dragging), and free surface charge density ($\rho_s \in [-2.0, +2.0]\ \text{nC/m}^2$) with a one-click `Zero` reset.
- **Live Vector & Field-Line Canvas**: Distinguishes Medium 1 and Medium 2, renders $\mathbf{E}_1$, $\mathbf{E}_2$, normal/tangential components, $\theta_2$ arcs (including $\theta_2 > 90^\circ$ and negative normal components), surface charge polarity indicators, and field-line animation.
- **6 Real-Time Analytical Charts**: Field orientation sweep ($0^\circ$–$180^\circ$), permittivity sweep, component comparison, and field/flux ratio charts powered by Chart.js.
- **9 Built-In Presets & Data Export**: Includes Air $\to$ Glass, Air $\to$ Water, Air $\to$ Ceramic, Glass $\to$ Air, FR4 PCB $\to$ Air, Charged Interface, and Normal Incidence presets, an observation table, live boundary-condition residual verification, and one-click CSV export (`dielectric_interface_observations.csv`).

## Running the Simulator

1. Download or clone this repository.
2. Open [`simulator/index.html`](simulator/index.html) directly in any modern web browser (Google Chrome, Edge, Firefox, or Safari).
3. Select materials or presets, adjust $|E_1|$, $\theta_1$, and $\rho_s$, and observe the live vector diagram, boundary-condition residuals, and analytical charts.

No build step or local server is required; `simulator/index.html` is a self-contained HTML application (internet access is only needed to load Chart.js from CDN).

## Documentation & Verification

All project documentation and test records are located in the `docs/` directory:

- **[Technical Case Study](docs/Technical-Case-Study.pdf)** — Complete electrostatic derivation, simulator architecture, analytical results, and engineering discussion.
- **[Verification Report](docs/Verification-Report.pdf)** — Automated numerical verification across 30 test cases, 13 reference dataset rows, and 26 directional cases ($0^\circ$–$180^\circ$, positive/negative $\rho_s$, zero-field, and exact cancellation), with zero `NaN`/`Infinity` values and maximum boundary residuals of $0.0\ \text{V/m}$ (tangential) and $2.1 \times 10^{-25}\ \text{C/m}^2$ (normal, within $\le 10^{-12}$ tolerance).
- **[Browser Testing Checklist](docs/Browser-Testing-Checklist.pdf)** — Completed functional and visual verification in Chromium across all 10 test categories (78 checklist items, 9 directional angles, responsive desktop/tablet/mobile layouts, CSV export, and 0 console errors).

## Model Assumptions and Scope

- The interface is planar and infinite in extent.
- Both media are idealized as linear, homogeneous, isotropic dielectrics with constant permittivities.
- The model is strictly electrostatic; it does not simulate electromagnetic-wave propagation, dispersion, or optical refraction (Snell's law).
- Real dielectric properties vary with frequency, temperature, and field strength; this simulator is intended for educational and conceptual study.

## Author

**Guru Vishnu**  
Electronics and Communication Engineering

## Disclaimer

This project is developed for educational and technical-study purposes. Results depend on the stated idealized electrostatic assumptions and user-supplied parameters.
