# Dielectric Interface Simulator

An interactive educational simulator for studying **electrostatic boundary conditions at a planar interface between two dielectric materials**.

The project combines the mathematical boundary-condition equations with a browser-based visualization. Users can explore how the normal and tangential components of the electric field change across the interface when the material permittivities, incident field, angle, and surface charge density are varied.

## Project objectives

- Explain the electrostatic boundary conditions between two dielectric media.
- Resolve the electric field into normal and tangential components.
- Visualize the field on both sides of the dielectric interface.
- Explore the effect of relative permittivity and free surface charge density.
- Support learning through interactive calculations and comparative analysis.

## Mathematical model

Let medium 1 and medium 2 have permittivities

\[
\epsilon_1 = \epsilon_0\epsilon_{r1}, \qquad
\epsilon_2 = \epsilon_0\epsilon_{r2}
\]

where \(\epsilon_0\) is the permittivity of free space and \(\epsilon_{r1}\), \(\epsilon_{r2}\) are the relative permittivities.

The incident electric field in medium 1 is resolved into components, with the angle measured from the interface normal:

\[
E_{1n}=E_1\cos\theta_1, \qquad
E_{1t}=E_1\sin\theta_1
\]

### 1. Tangential electric-field boundary condition

For electrostatics, the tangential component of the electric field is continuous:

\[
E_{1t}=E_{2t}
\]

### 2. Normal electric-flux-density boundary condition

The normal component of electric flux density satisfies:

\[
D_{2n}-D_{1n}=\rho_s
\]

Using \(D=\epsilon E\), the normal electric field in medium 2 is:

\[
E_{2n}=\frac{\epsilon_1 E_{1n}+\rho_s}{\epsilon_2}
\]

where \(\rho_s\) is the free surface charge density at the interface.

The magnitude and direction of the resulting field in medium 2 are:

\[
E_2=\sqrt{E_{2n}^2+E_{2t}^2}
\]

\[
\theta_2=\operatorname{atan2}(E_{2t},E_{2n})
\]

The direction is undefined when the resulting field magnitude is zero.

## Model assumptions and scope

- The interface is planar.
- Both materials are treated as linear, homogeneous, isotropic dielectrics.
- The analysis is electrostatic; it does not model electromagnetic-wave refraction or use Snell's law.
- The angle is measured from the interface normal.
- The unit normal points from medium 1 toward medium 2.
- Material permittivities are treated as constant input values for the calculation.

Real material properties can depend on frequency, temperature, and other conditions. The simulator is an idealized educational model, not a substitute for detailed material characterization or engineering validation.

## Repository structure

The project files are organized as follows:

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

The simulator and documentation files will be available in their respective folders as they are added to the repository.

## Running the simulator

After `simulator/index.html` has been added:

1. Open the `simulator` folder.
2. Open `index.html` in a modern web browser.
3. Use the available controls to change the material properties and field inputs.
4. Observe the calculated field components and visualization.

No local server is required if the simulator is implemented as a self-contained HTML file.

## Documentation

The `docs/` folder is intended to contain:

- **Technical-Case-Study.pdf** — mathematical derivation, analysis, and project discussion.
- **Verification-Report.pdf** — computational verification results.
- **Browser-Testing-Checklist.pdf** — browser testing and validation checklist.

## Author

**Guru Vishnu**  
Electronics and Communication Engineering

## Disclaimer

This project is developed for educational and technical-study purposes. Results depend on the stated idealized assumptions and the values supplied by the user.
