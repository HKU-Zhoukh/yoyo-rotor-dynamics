# Yo-Yo Nonlinear Spin Dynamics Solver

**Live Interactive Demo:** https://hku-zhoukh.github.io/yoyo-rotor-dynamics/

An interactive browser-based rotor-dynamics simulator built on **axisymmetric 2D finite-element inertia integration** and an **RK4 nonlinear spin-decay solver**, comparing spin endurance and gyroscopic stability across seven yo-yo architectures under strictly controlled envelope and mass constraints.

## Architectures Compared

1. **Mono-Metal** — Solid CNC aluminum body
2. **CNC Plastic** — Solid CNC POM body with central metal hub insert
3. **Metal Inner-Rim** — Thin-wall metal body with internally seated weight ring
4. **Metal Outer-Rim** — Ultra-thin metal body with exposed outer weight ring
5. **POM Inner-Rim** — CNC POM body with internally seated weight ring
6. **POM Outer-Rim** — CNC POM body with exposed outer weight ring
7. **Tri-Material** — Stiff metal core + inner weight ring + CNC polycarbonate (PC) outer rim + CNC titanium axle

## Key Features

- **Five Selectable Cross-Section Profiles**: Real-time switching across five authentic yo-yo profile families (**O-Shape** high-wall organic, **V-Shape** sharp straight cone, **W-Shape** classic balanced baseline, **H-Shape** deep recessed waist with chunky rim, and **Wide Wing** ultra-low-wall dual-stepped 50 mm+ funnel), dynamically updating both the 2D axisymmetric FEM geometry/inertia/windage solver and the CAD-contoured SVG/Canvas visualizations.
- **Controlled Geometry & Mass Normalization**: Real-time sliders for outer diameter ($D$), width ($W$), target mass ($M$), initial rotational kinetic energy ($E_k$), string length ($L_s$), and bearing friction class, with one-click presets (**Standard / Wide / Small Dia / Large Dia**).
- **Context-Aware Advanced Engineering Controls**: Collapsible panel for gap width, profile slope fine-tuning, metal body alloy (`6061` / `7075` / `7068` / `Mg`), weight ring alloy (`304 SS` / `Brass` / `Ti` / `Tungsten`), air density ($\rho_{\text{air}}$), external tilt torque ($M_{\text{ext}}$), and real-world micro-disturbance severity—automatically locking inapplicable controls for the selected architecture and operating mode.
- **Multi-View Rotor-Dynamics Visualization**:
  - Soft-support supercritical rotor dynamics schematic (SVG)
  - Axisymmetric mirror cross-section comparison with polar inertia ($r^3\rho$) and axial penalty ($rz^2\rho$) heatmaps
  - Nonlinear RK4 spin decay curves ($\omega(t)$ & angular momentum $L(t)$) with interactive crosshair readout
  - 6-axis performance radar chart & full 7-architecture numerical comparison matrix
- **Multi-Language & Theme Support**: Instant switching across **English / 中文 / 日本語 / 한국어** and **Light / Dark** modes.

## Physics Model Summary

- **Inertia Tensor Integration**: Two-stage bisection with $2 \times 2$ sub-cell axisymmetric integration solving $I_p = \int r^2\,dm$, $I_d = \frac{1}{2}I_p + \int z^2\,dm$, gyration radii ($R_g, Z_g$), and spin stability ratio $I_p / I_d > 1 \iff R_g > \sqrt{2}\,Z_g$.
- **Nonlinear Spin-Decay ODE (RK4)**:
  $$I_p \frac{d\omega}{dt} = -\left(M_0 + c_1 \omega + c_2 \omega^2\right)$$
  accounting for bearing Coulomb/viscous drag, aerodynamic windage ($M_{\text{aero}} \propto \rho_{\text{air}}\omega^2 R^5$), and real-world couple-unbalance vibe loss.

## Local Usage

Pure static single-page app (`index.html`) with zero build step—open `index.html` directly in any modern browser or host directly via GitHub Pages.
