# AI-Assisted Reflection and Transmission Analyzer for a Two-Medium Interface

A single-file, browser-based simulator for a time-harmonic plane wave meeting a planar interface between two homogeneous, isotropic media. It computes Fresnel coefficients, power reflectance and transmittance from the Poynting vector, detects special angles, handles lossy media, and checks any AI-generated commentary against the physics engine.

> MSc / postgraduate computational electromagnetics project.

**File:** `Reflection_Transmission_Analyzer_Reference_Tab_Switch.html`

---

## Table of contents

1. [Overview](#overview)
2. [Features](#features)
3. [Quick start](#quick-start)
4. [Using the simulator](#using-the-simulator)
5. [Tab guide](#tab-guide)
6. [Input parameters](#input-parameters)
7. [Built-in presets](#built-in-presets)
8. [Physics and numerical method](#physics-and-numerical-method)
9. [AI interpretation and verification](#ai-interpretation-and-verification)
10. [Validation benchmarks](#validation-benchmarks)
11. [Exports](#exports)
12. [Assumptions and limitations](#assumptions-and-limitations)
13. [Project structure](#project-structure)
14. [Dependencies](#dependencies)
15. [References](#references)
16. [Contributors](#contributors)

---

## Overview

**Research gap.** Standard Fresnel tools usually plot TE/TM reflection and transmission separately from energy-flow verification. They also tend to say little about lossy media, complex Fresnel coefficients, special incidence angles, evanescent fields and Poynting-vector continuity.

**Research question.** Can an auditable AI-assisted numerical workflow accurately determine and interpret reflection, transmission and energy flow at lossless and lossy two-medium interfaces, correctly identify special-angle phenomena, and distinguish field coefficients from power coefficients?

**Central principle.** Physics is deterministic and equation-driven. AI only assists with parsing, classification and interpretation, and every quantitative AI claim is independently re-checked against the coded model.

The analysis chain is:

```
User inputs → Material model → Wave geometry → Fresnel equations
→ Complex field coefficients → Poynting power → Angular sweep
→ Special angles → Energy verification → Error / sensitivity / uncertainty
→ AI interpretation → Numerical AI verification → Literature comparison
→ Auditable conclusion
```

## Features

- **Fresnel engine** for TE (s) and TM (p) polarisation, including magnetic media (μᵣ ≠ 1) and complex (lossy/conducting) media, with complex Snell's law and no forced real angles.
- **Power engine:** R and T come from explicit field vectors and ½ Re(**E** × **H**\*), not from |t|² by assumption.
- **Angular sweep** from 0° to <90° with selectable resolution (1° down to 0.01°) and wrapped or unwrapped phase display.
- **Automatic special-angle detection:** Brewster (TM or TE), pseudo-Brewster for lossy media, critical angle, total internal reflection, evanescent fields and impedance matching.
- **Energy verification:** |R+T−1| and Poynting-continuity residuals at every angle.
- **Lossy-media analysis:** complex permittivity ε − jσ/ω, effect of σ₂, decay depth and volumetric absorption.
- **Sensitivity and uncertainty:** one-at-a-time perturbation (±1, ±5, ±10 %) and GUM-style deterministic finite-difference uncertainty propagation.
- **Validation suite** of 8 benchmark interfaces plus a grid-convergence study.
- **AI layer** with a local rule-based field parser and plot interpreter, plus a claim verifier for text pasted from any external AI.
- **Audit trail** of runs, prompts, AI responses, verifications, corrections, citations, assumptions and ethics, exportable as JSON or CSV.
- **Real-life applications** explorer (optical fibres, anti-reflective coatings, polarised sunglasses).
- Light/dark theme and 16 navigable tabs.

## Quick start

No build step, server or installation is needed.

1. Download `Reflection_Transmission_Analyzer_Reference_Tab_Switch.html`.
2. Open it in a modern browser (Chrome, Edge, Firefox or Safari).
3. Choose a preset in the left panel and click **▶ Run Analysis**.

**Internet access** is only needed for MathJax (equation rendering) and Plotly.js (interactive plots). Without them, every calculation still works and plots fall back to a built-in SVG renderer. No external AI service is contacted.

## Using the simulator

1. Choose a **preset** or enter material parameters in the left panel.
2. Inspect the selected angle in **Interface Simulator**, the full sweep in **Angular Sweep**, and markers in **Special Angles**.
3. Check energy flow in **Energy Verification** and robustness in **Sensitivity & Uncertainty**.
4. Generate or paste an interpretation in **AI Interpretation**. Every quantitative claim is verified and logged in the **Audit Trail**.
5. Benchmarks and convergence are in **Validation & Error**. The results-based conclusion is generated automatically in **Results & Conclusions**.

## Tab guide

| # | Tab | What it contains |
|---|-----|------------------|
| 1 | Project Overview | Motivation, research gap and question, workflow, live status of the current configuration |
| 2 | Theory | Phasors, boundary conditions, material model, Snell's law, Fresnel equations, field vs. power coefficients, Brewster, critical angle, impedance matching, numerical methods |
| 3 | Literature Review | Background survey with a topic-coverage matrix |
| 4 | Interface Simulator | Results at the selected angle, media and wave geometry, physical interpretation |
| 5 | Angular Sweep | R, T, |r|, |t| and phase versus θᵢ, plus TE-vs-TM and lossless-vs-lossy comparison modes |
| 6 | Special Angles | Detected Brewster / pseudo-Brewster / critical angles with plots and the evanescent-field card |
| 7 | Lossy Media | Complex material parameters, boundary reflection vs. absorption, effect of σ₂ |
| 8 | Energy Verification | Poynting-vector verification and conservation residuals |
| 9 | Sensitivity & Uncertainty | Perturbation analysis and uncertainty propagation |
| 10 | AI Interpretation | Field-expression parser, plot interpretation, pasted-text verification |
| 11 | Validation & Error | Benchmark dashboard, convergence analysis, three distinct error sources |
| 12 | Results & Conclusions | Test cases, literature comparison, discussion and generated conclusion |
| 13 | Real-Life Applications | Interactive application demos |
| 14 | Project Contributors | Team and guide |
| 15 | Audit Trail | Full record of analysis, AI use and corrections |
| 16 | References | IEEE-style bibliography (19 entries) |

## Input parameters

| Group | Parameter | Notes |
|-------|-----------|-------|
| Source | **E₀** (V/m) | Incident amplitude. R and T are independent of E₀ (linear media); it only scales absolute fields |
| Source | **Frequency f** | Hz to THz. Matters only when a medium is conducting (through ε_c = ε − jσ/ω) |
| Source | **θᵢ** (°) | Angle from the interface normal, 0° ≤ θᵢ < 90°, with slider |
| Source | **Polarisation** | TE (s), TM (p) or both |
| Medium 1 / 2 | **εᵣ, μᵣ, σ** | Relative permittivity and permeability (must be > 0) and conductivity (S/m) |
| Numerics | **Δθ sweep** | 1, 0.5, 0.1 (default), 0.05 or 0.01° |
| Numerics | **Phase unit / display** | Degrees or radians; wrapped or unwrapped |
| Tolerances | Energy/Poynting, zero-reflection, impedance match, validation (relative, default 1 %), AI-claim angle, AI-claim R/T value, AI "R = 0" claim | All user-adjustable |

Hover the **i** icons in the app for per-field help. **Reset to Default** restores the initial state.

## Built-in presets

Each preset fills every input, and its note states which values are measured, representative or assumed.

| Preset | Frequency | Notes |
|--------|-----------|-------|
| Air → Glass (n = 1.50) | 509 THz | Representative crown glass, dispersion neglected |
| Glass → Air | 509 THz | Genuine critical angle and ideal lossless TIR |
| Air → Water (optical) | 509 THz | n ≈ 1.333 at 589 nm |
| Air → Water (microwave) | 2.45 GHz | ε′ ≈ 77, σ_eff ≈ 1.36 S/m, valid only near 2.45 GHz |
| Air → Lossy dielectric | 1 GHz | Assumed εᵣ = 10, σ = 0.5 S/m (hypothetical) |
| Air → Copper | 10 GHz | σ ≈ 5.8×10⁷ S/m, microwave regime only |
| Dielectric → Dielectric | 1 GHz | εᵣ 4 → 2.25 |
| Air → Magneto-dielectric | 1 GHz | εᵣ = 2, μᵣ = 3, shows a TE Brewster angle |
| Air → Impedance-matched | 1 GHz | εᵣ = μᵣ = 4, zero reflection at normal incidence only |

A **Custom** option appears once you edit any value.

## Physics and numerical method

- **Convention:** phasors e^{+jωt}, fields vary as e^{−jk·r}, plane of incidence is the xz-plane.
- **Boundary conditions:** tangential **E** and **H** continuous at z = 0 (no surface charge or current).
- **Material model:** complex permittivity ε_c = ε − jσ/ω, real μ.
- **Phase matching:** k_x is conserved, which gives complex Snell's law. The square-root branch is chosen so that Im(k_z) ≤ 0 (passivity condition).
- **Fresnel coefficients:** TE and TM forms using intrinsic impedance, valid for magnetic and lossy media.
- **Power coefficients:** R and T from time-averaged normal Poynting flux of the separately identified incident, reflected and transmitted waves. In lossy media, R + T ≠ 1 can be physical (absorption), so boundary reflection, interface transmission and volumetric absorption are shown separately.
- **Special angles:** detected on the sweep and refined by local search or interpolation, with explicit tolerances.
- **Uncertainty:** first-order, deterministic finite-difference propagation in the spirit of the GUM (JCGM 100:2008).

## AI interpretation and verification

No AI output is ever used as a numerical source. The layer has three parts:

1. **Incident-field parser** reads expressions such as `E = 5 ŷ exp(-j(10.479x + 18.151z)) V/m`, in either e^{+jωt} or e^{−iωt} convention, as phasor or time domain. It checks consistency (transversality, dispersion relation, direction of travel, lossless attenuation) and can apply the result to the inputs. Ten built-in examples include four deliberately inconsistent ones.
2. **Local rule-based interpreter** drafts a plot interpretation. You can also copy a ready-made prompt for an external AI, or load an example of flawed AI text.
3. **Claim verifier** splits pasted text into sentences and checks each quantitative claim against the engine. Categories include Brewster and critical angles, TIR, explicit R/T values, percentages, phase, R + T = 1, T = |t|², impedance matching, loss tangent and decay length.

Each claim gets one of four statuses:

| Status | Meaning |
|--------|---------|
| **VERIFIED** | Within tolerance |
| **WARNING** | Within 3× (angles) or 4× (R/T values) of tolerance |
| **FAILED** | Outside tolerance, logged with a correction |
| **NOT APPLICABLE** | Unparsed, needs human review |

## Validation benchmarks

| ID | Case | Checks |
|----|------|--------|
| B1 | Air → Glass, θᵢ = 0° | Partial reflection |
| B2 | Air → Glass, θᵢ = 45° | Born & Wolf trigonometric form (independent route) |
| B3 | Air → Glass Brewster | arctan(1.5) = 56.31° |
| B4 | Glass → Air critical angle and TIR | arcsin(1/1.5) = 41.81° |
| B5 | Air → Lossy dielectric | Real-arithmetic n, κ route |
| B6 | Air → Copper, 10 GHz | Hagen–Rubens good-conductor reflectance |
| B7 | Air → Magneto-dielectric | Generalised TE Brewster |
| B8 | Air → Matched medium | Zero reflection at normal incidence |

The default pass criterion is a relative error below 1 %. A **convergence study** (Δθ = 1, 0.5, 0.1, 0.05, 0.01°) compares grid, refined and interpolated estimates of θ_B, θ_c and θ_pB against analytic or high-resolution references.

## Exports

| Button | File |
|--------|------|
| Export current results | `current_results.csv` |
| Export sweep | `angular_sweep.csv` |
| Validation export | `validation.csv` |
| Audit Trail → Export JSON | `audit_trail.json` |
| Audit Trail → Export CSV | `audit_trail.csv` |

## Assumptions and limitations

- Planar, infinite interface (no curvature, roughness or edge effects).
- Homogeneous, isotropic, linear, time-invariant media (no anisotropy, chirality, nonlinearity or spatial dispersion).
- Infinite plane-wave excitation, so beam effects such as the Goos–Hänchen shift are not modelled.
- μᵣ is real (no magnetic loss). εᵣ and σ are real, frequency-independent values evaluated at the chosen f only.
- For a lossy incidence medium, θᵢ is used through the formal complex tangential wave number k̃ₓ = n₁ sin θᵢ.
- Some preset values are representative or assumed rather than measured. Check each preset's note before citing results.
- The local AI layer is rule-based. It is a transparent checker, not a language model.

## Project structure

Everything lives in one HTML file, organised into numbered JavaScript modules:

| Module | Purpose |
|--------|---------|
| 0 | Constants and complex arithmetic |
| 1 | Material model |
| 2 | Wave geometry |
| 3 | Fresnel engine |
| 4 | Power engine (Poynting) |
| 5 | Single-angle analysis |
| 6 | Angular sweep engine |
| 7 | Special-angle detector |
| 8 | Independent reference formulae |
| 9 | Presets |
| 10 | Validation engine |
| 11 | Convergence analysis |
| 12 | Sensitivity and uncertainty |
| 13 | AI interpretation layer (local, rule-based) |
| 14 | AI verification layer |
| 15 | Audit layer |

## Dependencies

| Library | Version | Purpose | Required? |
|---------|---------|---------|-----------|
| MathJax | 3 (jsDelivr CDN) | Equation rendering | Optional |
| Plotly.js | 2.35.2 (CDN) | Interactive plots | Optional (SVG fallback built in) |

The only browser storage used is `localStorage` for the theme preference, and it is wrapped in `try/catch`.

## References

The app includes 19 IEEE-style references (see the **References** tab). They cover Griffiths, Jackson, Born & Wolf, Cheng, Sadiku, Balanis, Hayt & Buck, Ramo/Whinnery/Van Duzer, Hecht, Kong, Chew and Stratton, plus Goos–Hänchen, Johnson & Christy (noble-metal optical constants), Hale & Querry (water), Kaatze (water permittivity), Zhu et al. (frustrated TIR), Brewster (1815) and the JCGM GUM.

## Contributors

| Name | SAP ID |
|------|--------|
| Samarth Patel | 590031884 |
| Daksh Negi | 590031427 |
| Anand Thosar | 590038810 |

**Project Guide:** Prof. Gagan Anand
