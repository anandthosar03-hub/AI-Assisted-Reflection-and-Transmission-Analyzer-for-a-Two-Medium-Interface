# AI-Assisted-Reflection-and-Transmission-Analyzer-for-a-Two-Medium-Interface

A browser-based **postgraduate computational electromagnetics simulator** for studying electromagnetic-wave reflection, transmission, power flow, special-angle phenomena, lossy media, numerical validation, uncertainty, and auditable AI-assisted interpretation at a planar interface between two homogeneous isotropic media.

The project combines **Maxwell boundary conditions, complex Snell's law, TE/TM Fresnel coefficients, explicit Poynting-vector power calculations, deterministic angular sweeps, special-angle detection, validation, sensitivity analysis, uncertainty propagation, and an AI-verification workflow** in a single self-contained HTML application.

> **Core Design Principle:** All physics calculations are deterministic and equation-driven. The AI-assisted layer is used only for parsing and interpretation; quantitative claims are independently checked against the numerical electromagnetic model.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Research Motivation](#-research-motivation)
- [Research Question](#-research-question)
- [Key Features](#-key-features)
- [Scientific Model](#-scientific-model)
- [Mathematical Foundation](#-mathematical-foundation)
- [Fresnel Equations](#-fresnel-equations)
- [Power and Energy Flow](#-power-and-energy-flow)
- [Special-Angle Physics](#-special-angle-physics)
- [Numerical Architecture](#-numerical-architecture)
- [Simulator Modules](#-simulator-modules)
- [Built-in Presets](#-built-in-presets)
- [Installation and Usage](#-installation-and-usage)
- [Inputs](#-inputs)
- [Outputs and Visualizations](#-outputs-and-visualizations)
- [Validation](#-validation-and-error-analysis)
- [Sensitivity and Uncertainty](#-sensitivity-and-uncertainty)
- [AI-Assisted Interpretation](#-ai-assisted-interpretation)
- [Audit Trail](#-audit-trail)
- [Real-Life Applications](#-real-life-applications)
- [Data Export](#-data-export)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Assumptions and Limitations](#-assumptions-and-limitations)
- [Contributors](#-contributors)
- [References](#-references)

---

# 🔬 Project Overview

The **AI-Assisted Reflection and Transmission Analyzer for a Two-Medium Interface** is an interactive computational electromagnetics simulator designed to analyze a time-harmonic electromagnetic plane wave incident on a planar boundary separating two media.

The simulator supports:

- Lossless dielectric media
- Lossy dielectric media
- Conducting media
- Magnetic media
- TE (s) polarization
- TM (p) polarization
- Complex Fresnel coefficients
- Power reflectance and transmittance
- Brewster-angle phenomena
- Critical-angle detection
- Total internal reflection
- Evanescent waves
- Impedance matching
- Poynting-vector energy verification
- Sensitivity analysis
- Uncertainty propagation
- Numerical validation
- AI-assisted interpretation
- Deterministic AI claim verification

The interface is located at

\[
z=0
\]

with:

```text
                 Medium 2
                  z > 0
                    ↑
                    │      Transmitted Wave
                    │     /
                    │    /
────────────────────┼────────────────────
                   /│       z = 0
                  / │
       Incident  /  │  Reflected
          Wave  /   │  Wave
                Medium 1
                  z < 0
```

The plane of incidence is the **xz-plane**, and the tangential component of the wave vector is conserved across the interface.

---

# 🎯 Research Motivation

Standard Fresnel-equation simulators often calculate reflection and transmission coefficients without integrating the complete electromagnetic energy-flow problem.

Common limitations include:

- treating transmission as simply `|t|²`;
- limited treatment of complex Fresnel coefficients;
- incomplete support for lossy media;
- forcing Snell's law to use real angles;
- limited treatment of evanescent waves;
- lack of numerical error analysis;
- lack of uncertainty analysis;
- no verification of AI-generated physical interpretations.

This project addresses these limitations by creating an integrated and auditable workflow:

```text
User Inputs
    ↓
Material Model
    ↓
Wave Geometry
    ↓
Complex Snell's Law
    ↓
TE/TM Fresnel Engine
    ↓
Complex Field Coefficients
    ↓
Poynting Power Calculation
    ↓
Angular Sweep
    ↓
Special-Angle Detection
    ↓
Energy Verification
    ↓
Validation / Error Analysis
    ↓
Sensitivity / Uncertainty
    ↓
AI-Assisted Interpretation
    ↓
Numerical AI Verification
    ↓
Audit Trail
    ↓
Results and Conclusions
```

---

# ❓ Research Question

> **Can an auditable AI-assisted numerical workflow accurately determine and interpret electromagnetic reflection, transmission and energy flow at lossless and lossy two-medium interfaces while correctly identifying special-angle phenomena and distinguishing field coefficients from power coefficients?**

---

# ✨ Key Features

## Electromagnetic Physics Engine

- Complex-valued electromagnetic calculations
- Lossless and lossy materials
- Conducting materials
- Magnetic materials
- Complex permittivity
- Complex refractive index
- Complex intrinsic impedance
- TE Fresnel coefficients
- TM Fresnel coefficients
- Conserved tangential wave number
- Passive radiation-condition branch selection

## Energy Analysis

- Explicit electric-field vectors
- Explicit magnetic-field vectors
- Time-averaged Poynting vector
- Incident power
- Reflected power
- Transmitted power
- Power reflectance `R`
- Power transmittance `T`
- Energy-conservation residuals
- Boundary-condition residuals

## Angular Analysis

- Deterministic incidence-angle sweep
- Adjustable angular resolution
- Reflection magnitude
- Reflection phase
- Reflectance
- Transmittance
- Energy balance
- Complex reflection coefficient
- TE vs TM comparison
- Lossless vs lossy comparison

## Special-Angle Detection

- TM Brewster angle
- Generalized Brewster conditions
- Magnetic TE Brewster behavior
- Pseudo-Brewster angle
- Critical angle
- Total internal reflection
- Evanescent fields
- Impedance matching

## Numerical Analysis

- Independent validation formulas
- Benchmark tests
- Error analysis
- Angular convergence analysis
- Configurable numerical tolerances

## Sensitivity and Uncertainty

- ±1% perturbation
- ±5% perturbation
- ±10% perturbation
- Tornado sensitivity visualization
- Parameter sweep overlays
- First-order uncertainty propagation
- Finite-difference derivatives

## AI-Assisted Scientific Interpretation

- Local rule-based field parser
- Local interpretation generator
- External AI response verification
- Numerical claim checking
- AI correction records
- Transparent audit trail

---

# ⚛️ Scientific Model

The simulator uses the engineering phasor convention

\[
e^{+j\omega t}
\]

with plane-wave spatial dependence

\[
e^{-j\mathbf{k}\cdot\mathbf{r}}.
\]

For a homogeneous isotropic medium,

\[
\varepsilon=\varepsilon_0\varepsilon_r
\]

and

\[
\mu=\mu_0\mu_r.
\]

For conducting media, the complex permittivity is

\[
\varepsilon_c
=
\varepsilon-j\frac{\sigma}{\omega}.
\]

The loss tangent is

\[
\tan\delta
=
\frac{\sigma}{\omega\varepsilon}.
\]

---

# 📐 Mathematical Foundation

## Maxwell's Equations

For time-harmonic fields,

\[
\nabla\times\mathbf{E}
=
-j\omega\mu\mathbf{H}
\]

and

\[
\nabla\times\mathbf{H}
=
(\sigma+j\omega\varepsilon)\mathbf{E}.
\]

Using complex permittivity,

\[
\nabla\times\mathbf{H}
=
j\omega\varepsilon_c\mathbf{E}.
\]

---

## Complex Refractive Index

The simulator evaluates

\[
\tilde n
=
\sqrt{\mu_r\varepsilon_{rc}}
=
n'-j\kappa.
\]

The wave number is

\[
k=k_0\tilde n
=
\beta-j\alpha.
\]

Here:

- \(\alpha\) = attenuation constant
- \(\beta\) = phase constant
- \(\kappa\) = extinction coefficient

---

## Complex Intrinsic Impedance

For a lossy medium,

\[
\eta
=
\sqrt{
\frac{j\omega\mu}
{\sigma+j\omega\varepsilon}
}.
\]

Equivalently,

\[
\eta
=
\eta_0
\sqrt{
\frac{\mu_r}
{\varepsilon_{rc}}
}.
\]

For a lossless medium,

\[
\eta
=
\sqrt{
\frac{\mu}{\varepsilon}
}.
\]

---

## Complex Snell's Law

The tangential wave number is conserved:

\[
k_x
=
k_1\sin\theta_i
=
k_2\sin\theta_t.
\]

Instead of forcing \(\theta_t\) to remain real, the simulator evaluates

\[
\tilde k_x
=
\tilde n_1\sin\theta_i
\]

and

\[
\tilde k_{z1}
=
\sqrt{
\tilde n_1^2-\tilde k_x^2
},
\]

\[
\tilde k_{z2}
=
\sqrt{
\tilde n_2^2-\tilde k_x^2
}.
\]

This supports:

- propagating transmitted waves;
- lossy inhomogeneous waves;
- total internal reflection;
- evanescent fields.

---

# 📡 Fresnel Equations

## TE Polarization

For TE or s-polarized waves,

\[
r_{TE}
=
\frac{
k_{z1}/\mu_1-k_{z2}/\mu_2
}{
k_{z1}/\mu_1+k_{z2}/\mu_2
}.
\]

The transmission coefficient is

\[
t_{TE}
=
\frac{
2k_{z1}/\mu_1
}{
k_{z1}/\mu_1+k_{z2}/\mu_2
}.
\]

---

## TM Polarization

For TM or p-polarized waves,

\[
r_{TM}
=
\frac{
k_{z1}/\varepsilon_{c1}
-
k_{z2}/\varepsilon_{c2}
}{
k_{z1}/\varepsilon_{c1}
+
k_{z2}/\varepsilon_{c2}
}.
\]

The program also calculates the appropriate electric- and magnetic-field transmission amplitudes required for rigorous power calculations.

---

# ⚡ Power and Energy Flow

The time-averaged Poynting vector is

\[
\langle\mathbf{S}\rangle
=
\frac{1}{2}
\operatorname{Re}
\left(
\mathbf{E}
\times
\mathbf{H}^{*}
\right).
\]

The simulator defines

\[
R
=
\frac{
-\langle S_z\rangle_{\mathrm{ref}}
}{
\langle S_z\rangle_{\mathrm{inc}}
}
\]

and

\[
T
=
\frac{
\langle S_z\rangle_{\mathrm{trans}}
}{
\langle S_z\rangle_{\mathrm{inc}}
}.
\]

A central point demonstrated by the simulator is

\[
\boxed{T\neq |t|^2}
\]

in general.

Field transmission amplitude and transmitted electromagnetic power are different quantities.

---

# 📐 Special-Angle Physics

## Brewster Angle

For ordinary lossless non-magnetic media,

\[
\tan\theta_B
=
\frac{n_2}{n_1}.
\]

At the TM Brewster angle,

\[
R_{TM}\rightarrow0.
\]

The simulator also supports generalized Brewster behavior for magnetic media.

---

## Pseudo-Brewster Angle

For absorbing media, the reflection coefficient generally does not reach exactly zero.

The simulator therefore searches for the minimum of

\[
R_{TM}(\theta)
\]

and reports the corresponding **pseudo-Brewster angle**.

---

## Critical Angle

For lossless media with

\[
n_1>n_2,
\]

the critical angle is

\[
\sin\theta_c
=
\frac{n_2}{n_1}.
\]

---

## Total Internal Reflection

When

\[
\theta_i>\theta_c,
\]

the transmitted field becomes evanescent.

For ideal lossless TIR,

\[
R=1
\]

while the transmitted field still penetrates into the second medium.

The normal time-averaged transmitted power becomes

\[
\langle S_z\rangle=0.
\]

---

# 🧮 Numerical Architecture

The JavaScript implementation is divided internally into scientific modules:

| Module | Function |
|---|---|
| Module 0 | Constants and complex arithmetic |
| Module 1 | Material model |
| Module 2 | Wave geometry |
| Module 3 | Fresnel engine |
| Module 4 | Poynting/power engine |
| Module 5 | Single-angle analysis |
| Module 6 | Angular sweep |
| Module 7 | Special-angle detection |
| Module 8 | Independent reference equations |
| Module 9 | Scientific presets |
| Module 10 | Validation |
| Module 11 | Convergence analysis |
| Module 12 | Sensitivity and uncertainty |
| Module 13 | Local AI interpretation |
| Module 14 | AI claim verification |
| Module 15 | Audit layer |

The numerical implementation includes:

- overflow-safe complex division;
- cancellation-resistant complex square roots;
- passive branch selection;
- deterministic angular grids;
- interpolation of special angles;
- continuous minimization;
- independent validation routes.

---

# 🖥️ Simulator Modules

The user interface contains **16 main tabs**:

| # | Module | Purpose |
|---:|---|---|
| 1 | Project Overview | Research motivation and workflow |
| 2 | Theory | Mathematical and electromagnetic foundations |
| 3 | Literature Review | Scientific background and research gap |
| 4 | Interface Simulator | Single-angle electromagnetic analysis |
| 5 | Angular Sweep | Angle-dependent TE/TM behavior |
| 6 | Special Angles | Brewster, critical angle and TIR |
| 7 | Lossy Media | Conductivity, attenuation and absorption |
| 8 | Energy Verification | Poynting-vector verification |
| 9 | Sensitivity & Uncertainty | Robustness and uncertainty analysis |
| 10 | AI Interpretation | AI-assisted interpretation and verification |
| 11 | Validation & Error | Benchmark and convergence testing |
| 12 | Results & Conclusions | Computed project results |
| 13 | Real-Life Applications | Interactive application demonstrations |
| 14 | Project Contributors | Contributors and guide |
| 15 | Audit Trail | Reproducibility records |
| 16 | References | Scientific bibliography |

---

# 🧪 Built-in Presets

The simulator includes multiple scientific test cases:

| Preset | Phenomenon |
|---|---|
| Air → Glass | Standard dielectric Fresnel reflection |
| Glass → Air | Critical angle and TIR |
| Air → Water — Optical | Optical dielectric behavior |
| Air → Water — 2.45 GHz | Microwave lossy dielectric |
| Air → Lossy Dielectric | Conductive dielectric behavior |
| Air → Copper — 10 GHz | Good-conductor reflection |
| Dielectric → Dielectric | Dielectric interface |
| Air → Magneto-dielectric | Magnetic Brewster phenomena |
| Air → Impedance-Matched Medium | Zero normal-incidence reflection |

---

# 🚀 Installation and Usage

## 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Enter the project directory:

```bash
cd YOUR_REPOSITORY_NAME
```

---

## 2. Run Directly

Open:

```text
Reflection_Transmission_Analyzer_Reference_Tab_Switch.html
```

using a modern browser.

Recommended browsers:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

---

## 3. Optional Local Server

You can also start a local server using Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

---

# 🎛️ Inputs

## Incident Wave

- Electric-field amplitude \(E_0\)
- Frequency
- Frequency unit
- Incidence angle
- Polarization

## Medium 1

- Relative permittivity \(\varepsilon_{r1}\)
- Relative permeability \(\mu_{r1}\)
- Conductivity \(\sigma_1\)

## Medium 2

- Relative permittivity \(\varepsilon_{r2}\)
- Relative permeability \(\mu_{r2}\)
- Conductivity \(\sigma_2\)

## Numerical Controls

- Angular sweep resolution
- Phase units
- Wrapped/unwrapped phase
- Energy tolerance
- Zero-reflection tolerance
- Impedance-matching tolerance
- Validation tolerance
- AI verification tolerances

---

# 📊 Outputs and Visualizations

The simulator calculates and displays:

- \(r_{TE}\)
- \(r_{TM}\)
- transmission coefficients
- \(|r|\)
- reflection phase
- reflectance \(R\)
- transmittance \(T\)
- \(R+T\)
- incident Poynting flux
- reflected Poynting flux
- transmitted Poynting flux
- complex refractive index
- complex intrinsic impedance
- attenuation constant
- phase constant
- wavelength
- skin depth
- loss tangent
- boundary-condition residual
- energy residual
- special angles
- evanescent penetration
- sensitivity
- uncertainty
- validation error

The angular sweep contains plots for:

1. Reflection coefficient magnitude
2. Reflection phase
3. Power reflectance
4. Power transmittance
5. Energy conservation
6. Complex reflection coefficient

---

# ✅ Validation and Error Analysis

The simulator uses independent calculations to validate the main numerical engine.

Validation routes include:

- textbook Fresnel formulas;
- analytical Brewster-angle equations;
- analytical critical-angle equations;
- independent attenuation calculations;
- closed-form \(\alpha\) and \(\beta\);
- conductor approximations;
- benchmark test cases.

The project target is

\[
\boxed{\text{Relative Error}<1\%}
\]

where an appropriate independent analytical or numerical reference exists.

---

# 📈 Sensitivity and Uncertainty

## Sensitivity Analysis

Available perturbations:

```text
±1%
±5%
±10%
```

The simulator evaluates how changes in input parameters affect the selected output.

---

## Uncertainty Propagation

The first-order uncertainty model is

\[
u_c^2(Q)
=
\sum_i
\left(
\frac{\partial Q}
{\partial x_i}
\right)^2
u^2(x_i).
\]

Central finite differences are used to estimate the derivatives.

The implemented model assumes uncorrelated inputs.

---

# 🤖 AI-Assisted Interpretation

The project contains an AI-style interpretation workflow while keeping the numerical physics deterministic.

## Local Field Parser

The simulator can parse expressions such as:

```text
Ey = 10 cos(ωt - kz) V/m
```

and common phasor expressions.

---

## Local Interpretation Engine

The built-in interpretation engine is:

> **deterministic and rule-based**

It is **not a trained machine-learning model**.

---

## External AI Verification

Users can paste interpretations generated by systems such as:

```text
ChatGPT
Claude
Gemini
Other LLMs
```

The simulator then independently checks quantitative statements against its electromagnetic engine.

Examples include claims about:

- Brewster angle;
- critical angle;
- reflectance;
- transmittance;
- zero reflection;
- energy conservation.

This creates the architecture:

```text
AI Interpretation
        ↓
Extract Quantitative Claims
        ↓
Deterministic EM Solver
        ↓
Numerical Comparison
        ↓
VERIFIED / WARNING / FAILED
        ↓
Correction Record
```

---

# 📜 Audit Trail

The simulator records:

- analysis runs;
- prompts;
- AI responses;
- numerical verification;
- corrections;
- citations;
- assumptions;
- ethics/transparency information.

Audit information can be exported as:

```text
JSON
CSV
```

This supports reproducibility and scientific transparency.

---

# 🌍 Real-Life Applications

The project connects Fresnel-interface physics to practical applications.

## Optical Fiber Communication

Demonstrates:

- total internal reflection;
- core/cladding refractive indices;
- critical angle;
- numerical aperture;
- evanescent penetration.

## Anti-Reflective Coatings

Demonstrates:

- destructive interference;
- quarter-wave layers;
- wavelength dependence;
- angle dependence;
- TE/TM differences.

## Polarized Sunglasses

Demonstrates:

- Brewster-angle reflection;
- polarization of glare;
- TE/TM reflected components;
- polarization filtering.

The application section also connects reflection/transmission physics to sensing, communications, imaging, and other electromagnetic technologies.

---

# 💾 Data Export

The simulator can export:

| Data | Format |
|---|---|
| Current simulation results | CSV |
| Angular sweep | CSV |
| Validation results | CSV |
| Audit trail | JSON |
| Audit trail | CSV |

Exported data can be analyzed using:

- Python
- MATLAB
- Excel
- Origin
- R
- GNU Octave

---

# 🛠️ Technology Stack

## Frontend

```text
HTML5
CSS3
Vanilla JavaScript
```

## Scientific Visualization

```text
Plotly.js
MathJax 3
Built-in SVG fallback
```

## Backend

```text
None
```

All calculations are performed locally inside the browser.

## External AI API

```text
Not required
```

---

# 📁 Project Structure

```text
AI-Assisted-Reflection-Transmission-Analyzer/
│
├── Reflection_Transmission_Analyzer_Reference_Tab_Switch.html
│
├── README.md
└── LICENSE
```

The single HTML application contains:

```text
User Interface
│
├── CSS Styling
│
├── Complex Arithmetic
│
├── Material Model
│
├── Wave Geometry
│
├── Fresnel Engine
│
├── Poynting Engine
│
├── Angular Sweep
│
├── Special-Angle Detection
│
├── Lossy-Media Analysis
│
├── Energy Verification
│
├── Validation
│
├── Convergence Analysis
│
├── Sensitivity Analysis
│
├── Uncertainty Propagation
│
├── AI Parser
│
├── AI Interpretation
│
├── AI Claim Verification
│
├── Audit Trail
│
└── Real-Life Applications
```

---

# ⚠️ Assumptions and Limitations

The core electromagnetic model assumes:

- planar interface;
- homogeneous media;
- isotropic media;
- linear electromagnetic response;
- time-harmonic fields;
- scalar \(\varepsilon_r\);
- scalar \(\mu_r\);
- scalar conductivity;
- no automatic material-dispersion model.

### Important Limitations

**Material dispersion:** Material parameters must be selected appropriately for the operating frequency.

**Single-interface model:** The primary Fresnel solver analyzes one interface. General multilayer systems require transfer-matrix or equivalent techniques.

**Optical metals:** Real optical-metal modeling should use experimentally measured complex optical constants rather than extrapolating DC conductivity.

**Optical fibers:** The TIR model demonstrates ray/interface physics; rigorous fibers require waveguide modal analysis.

**AI layer:** The local interpretation system is rule-based rather than a trained AI model.

**Uncertainty:** First-order propagation may be insufficient for strongly nonlinear or correlated uncertainties.

---

# 🎓 Educational and Research Value

The simulator can support teaching and research in:

- Electrodynamics
- Electromagnetic Theory
- Optics
- Microwave Engineering
- RF Engineering
- Computational Physics
- Numerical Methods
- Scientific Computing
- Measurement Uncertainty
- AI-Assisted Scientific Workflows

The simulator particularly demonstrates why common assumptions can fail:

```text
T ≠ |t|² in general

Complex media require complex propagation constants.

Snell's law cannot always be restricted to real angles.

Evanescent fields can exist without normal transmitted power.

Brewster behavior changes in lossy and magnetic media.

Energy conservation should be verified through Poynting flux.

AI-generated scientific claims require independent verification.
```

---

# 👥 Contributors

## Project Contributors

### Samarth Patel

**SAP ID:** `590031884`

### Daksh Negi

**SAP ID:** `590031427`

### Anand Thosar

**SAP ID:** `590038810`

---

## 🎓 Project Guide

### Prof. Gagan Anand

---

# 📚 References

The simulator includes a complete IEEE-style bibliography.

Major references include:

1. D. J. Griffiths, *Introduction to Electrodynamics*, 4th ed.
2. J. D. Jackson, *Classical Electrodynamics*, 3rd ed.
3. M. Born and E. Wolf, *Principles of Optics*, 7th ed.
4. D. K. Cheng, *Field and Wave Electromagnetics*, 2nd ed.
5. M. N. O. Sadiku, *Elements of Electromagnetics*, 7th ed.
6. C. A. Balanis, *Advanced Engineering Electromagnetics*, 2nd ed.
7. W. H. Hayt Jr. and J. A. Buck, *Engineering Electromagnetics*, 8th ed.
8. S. Ramo, J. R. Whinnery, and T. Van Duzer, *Fields and Waves in Communication Electronics*, 3rd ed.
9. E. Hecht, *Optics*, 5th ed.
10. J. A. Kong, *Electromagnetic Wave Theory*.
11. W. C. Chew, *Waves and Fields in Inhomogeneous Media*.
12. J. A. Stratton, *Electromagnetic Theory*.
13. F. Goos and H. Hänchen, work on total reflection.
14. P. B. Johnson and R. W. Christy, optical constants of noble metals.
15. G. M. Hale and M. R. Querry, optical constants of water.
16. U. Kaatze, complex permittivity of water.
17. S. Zhu et al., frustrated total internal reflection.
18. D. Brewster, polarization by reflection.
19. JCGM 100:2008, *Guide to the Expression of Uncertainty in Measurement*.

For full bibliographic information and links, open the **References** tab of the simulator.

---

# 📝 Suggested Citation

```text
AI-Assisted Reflection and Transmission Analyzer for a Two-Medium Interface.
Computational Electromagnetics Simulation Project.

Contributors:
Samarth Patel
Daksh Negi
Anand Thosar

Project Guide:
Prof. Gagan Anand
```

---

# 📄 License

No software license was specified in the original simulation.

Before publishing the repository for public reuse, add an appropriate `LICENSE` file.

Common options include:

- MIT License
- Apache License 2.0
- GNU GPL v3

---

# ⭐ Acknowledgment

This project integrates **classical electromagnetic theory, numerical computation, scientific visualization, validation, uncertainty analysis, and auditable AI-assisted interpretation** into a single interactive environment for studying electromagnetic reflection and transmission at two-medium interfaces.

If this project is useful for your research, coursework, teaching, or scientific demonstrations, consider giving the repository a ⭐.
