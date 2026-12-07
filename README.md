<div align="center">

# Flight Control System Design for a Morphing-Wing UAV

**LQR and nonlinear dynamic inversion for an aircraft with an SMPC (shape-memory polymer composite) flap module.**

[![CI](https://github.com/jihoonlee91/morphing-uav-flight-control-doc/actions/workflows/ci.yml/badge.svg)](https://github.com/jihoonlee91/morphing-uav-flight-control-doc/actions/workflows/ci.yml)
[![PDF](https://img.shields.io/badge/PDF-download-b31b1b?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://github.com/jihoonlee91/morphing-uav-flight-control-doc/releases/latest/download/morphing-fcs-design.pdf)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
![Project](https://img.shields.io/badge/MOTIE%20project-2016%E2%80%932020-1d4ed8?style=flat-square)
![Overleaf](https://img.shields.io/badge/Overleaf-ready-47A141?style=flat-square&logo=overleaf&logoColor=white)

<img src="resources/pdf/lqr.png" width="640" alt="Longitudinal and lateral LQR control structure">

<sub>Longitudinal and lateral LQR control structure for the morphing aircraft</sub>

</div>

## About

Technical design document (written in Korean) from the Ministry of Trade, Industry and Energy project **"Development of an SMPC Flap Module for Morphing Wings"** (2016–2020), with collaborators at Korea Aerospace University and Chungnam National University — the project behind my morphing-wing aircraft control research. It treats span and sweep morphing generically, following Seigler and Neal's modeling approach, and assumes an aerodynamic model is given.

- **Language.** The body text is Korean. Chapter titles, equations, figure captions, tables, and code listings are in English.
- **Scope.** This repository holds the document only: LaTeX sources, figures, and bibliography. Runnable code for related designs is in the [related repositories](#related-repositories).
- **Format.** A 20-page PDF dated December 31, 2020, rebuilt from source on current TeX Live in CI.

## Contents

| Chapter | What it covers |
|---|---|
| 1. Introduction | Why morphing complicates model-based flight control: modeling and designing for every shape is costly, and shape changes make the dynamics time-varying. Survey of earlier linear (time- or parameter-varying) and nonlinear designs. |
| 2. Modeling | Aerodynamic forces and moments in wind axes, the nonlinear 6-DOF equations of motion in body axes, and longitudinal (α, q, V<sub>T</sub>, θ) and lateral (β, φ, p, r) linear models from numerical linearization about steady level flight. |
| 3. Linear Quadratic Regulator | Infinite-horizon LQR via the algebraic Riccati equation. Simulations of a variable-span aircraft with the controller designed on the minimum-span model: a 10° pitch step at minimum span, and a 20° roll step at maximum span. |
| 4. Nonlinear Dynamic Inversion | Input–output linearization, vector relative degree, and internal dynamics. Longitudinal NDI with airspeed and altitude as outputs (relative degrees 3 and 4, using a second-order engine model). High-g turn and pushover simulations: the minimum-span aircraft stalls in the turn, while changing the wing shape in flight prevents it. Ends with the difficulties specific to morphing aircraft. |
| 5. Conclusion | Summary; the methods apply to any morphing aircraft with finitely many shape degrees of freedom. |
| Appendices A–B | MATLAB listings of the LQR and NDI control laws, with tables of their variables. |

<div align="center">
<img src="resources/pdf/rolling.png" width="640" alt="Roll-angle step response">

<sub>Roll-angle step response from the document</sub>
</div>

## Read

Download the compiled PDF from the [latest release](https://github.com/jihoonlee91/morphing-uav-flight-control-doc/releases/latest) (`morphing-fcs-design.pdf`). GitHub Actions rebuilds it from `main.tex` whenever the TeX sources on `main` change.

## Build

The document uses pdfLaTeX, Biber, and ko.TeX (`kotex`) for the Korean text. Any of these routes produces `main.pdf`:

**Docker** (no local TeX installation; current TeX Live, like CI):

```bash
docker run --rm -v "$PWD":/work -w /work texlive/texlive:latest latexmk -pdf main.tex
```

**Local TeX Live** (2023 or newer; a full TeX Live or MacTeX installation has everything):

```bash
# Ubuntu 24.04 / Debian: the minimal set, checked in a clean container
sudo apt-get install --no-install-recommends latexmk biber cm-super \
  texlive-latex-extra texlive-lang-korean texlive-bibtex-extra \
  texlive-science texlive-fonts-extra texlive-plain-generic

latexmk -pdf main.tex      # runs pdfLaTeX and Biber as often as needed
latexmk -c                 # cleans up auxiliary files
```

**Overleaf:** import the repository and compile `main.tex` with pdfLaTeX.

To run the same checks as CI, add `-Werror`: `latexmk -pdf -Werror main.tex` exits with an error when a reference or citation is undefined or a label is defined twice. CI also fails if Biber logs an error for `references.bib`; Biber warnings are shown as annotations.

## Continuous integration

| Workflow | Runs on | What it does |
|---|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | every pull request; pushes to `main` | Builds with `latexmk -Werror`. Fails on LaTeX errors, unresolved or duplicate references and citations, and Biber errors (Biber warnings are annotated). Uploads the PDF as a run artifact. |
| [`pdf.yml`](.github/workflows/pdf.yml) | pushes to `main` that change the TeX sources | Rebuilds the PDF and replaces `morphing-fcs-design.pdf` in release v1.0. |

## Repository layout

```
main.tex              the document
resources/bib/        references.bib
resources/pdf/        figures (PDF and PNG) and the title-page logo
packages/             Sleek LaTeX template (MIT); sleek-theorems.sty is kept but not loaded
.github/workflows/    ci.yml (build check), pdf.yml (release PDF)
```

## Related repositories

This document is the design background for a set of public repositories on morphing-UAV flight control. It contains no code; the other four do:

| Repository | What it is | Connection to this document |
|---|---|---|
| [`morphing-uav-gtm-sim`](https://github.com/jihoonlee91/morphing-uav-gtm-sim) | NASA's GTM-T2 6-DOF simulation (MATLAB/Simulink) extended with independently telescoping left and right wingtips. It can be trimmed and linearized across the envelope and is the shared simulation base for the GTM-based work. | Chapter 2's modeling steps (nonlinear 6-DOF model, trim, linearization) on a concrete airframe. The GTM-T2 is also the aircraft of the APISAT 2019 NDI paper below. |
| [`morphing-uav-lpv-control`](https://github.com/jihoonlee91/morphing-uav-lpv-control) | Self-scheduled LPV control of the asymmetric variable-span GTM-T2: control augmentation, autopilots, and 3-D guidance (*Sensors* 2023 and the Ph.D. dissertation). | Takes the LPV route cited in Chapter 1 ([3], [4]): one controller keeps stability for arbitrarily fast parameter variation over a 63-point scheduling grid, instead of one design per shape. Its `GTM_DesignSim/gtm_design/sfunction/` folder also contains NDI S-function blocks. |
| [`morphing-uav-hinf-learning`](https://github.com/jihoonlee91/morphing-uav-hinf-learning) | Mixed-sensitivity H∞ controllers synthesized across a span-and-sweep morphing envelope, with a baseline LQR, as training data for a learned controller tuner (MATLAB or GNU Octave). | Uses the same span-and-sweep airframe as reference [4] (AIAA SciTech 2019). |
| [`morphing-uav-jax`](https://github.com/jihoonlee91/morphing-uav-jax) | A differentiable JAX port of the GTM-based span-morphing UAV. LQR (fixed and gain-scheduled), LPV, PPO, and gradient-through-the-simulator controllers fly the same scenarios (Python, CPU only). | The workflow of Chapters 2–3 (6-DOF model, trim, linearization, LQR) as tested Python: Newton trim on exact Jacobians, `jax.jacfwd` linearization, and a gain-scheduled LQR on a 63-point design grid. |

## Related publications

| | Publication | Aircraft model |
|---|---|---|
| Same project | [Flight Control of a Variable Span Morphing Wing UAV](https://jihoonlee91.github.io/papers/2017-variable-span-morphing-flight-control-design-ko.html) — *KSAS Spring 2017 (in Korean)* | variable-span morphing UAV |
| Same project | [Hierarchical Flight Control System for Morphing Aircraft](https://jihoonlee91.github.io/papers/2018-hierarchical-flight-control-morphing-ko.html) — *SASE Fall 2018 (in Korean)* | overview of the group's morphing control work |
| NDI, journal | [Neural network-based nonlinear dynamic inversion control of variable-span morphing aircraft](https://jihoonlee91.github.io/papers/2020-nn-nonlinear-dynamic-inversion-morphing.html) — *Proc. IMechE Part G, 2020* | F-18 HARV with variable span |
| NDI | [Neural network-based nonlinear dynamic inversion control of variable-span morphing aircraft](https://jihoonlee91.github.io/papers/2017-nn-nonlinear-dynamic-inversion-conf.html) — *EUCASS 2017* | F-18 HARV with variable span |
| NDI | [Flight control of asymmetric variable-span morphing aircraft using nonlinear dynamic inversion](https://jihoonlee91.github.io/papers/2019-flight-control-nonlinear-dynamic-inversion.html) — *APISAT 2019* | NASA GTM-T2 |
| LPV, cited as [4] | [Linear parameter-varying control of variable span-sweep morphing aircraft](https://jihoonlee91.github.io/papers/2019-lpv-variable-span-sweep-morphing.html) — *AIAA SciTech 2019* | variable span-sweep morphing UAV (the airframe of `morphing-uav-hinf-learning`) |
| Pitch autopilot, cited as [7] | [Disturbance observer-based pitch autopilot for morphing UAV during transition phase](https://jihoonlee91.github.io/papers/2020-disturbance-observer-pitch-autopilot.html) — *AIAA SciTech 2020* | morphing UAV during the wing transition |

## Credits

Typeset with the [Sleek LaTeX template](https://github.com/francois-rozet/sleek-template) by François Rozet (MIT — see [`packages/LICENSE-sleek-template`](packages/LICENSE-sleek-template); that license covers the template files in `packages/`, not the document). Document text and figures © Jihoon Lee and the project collaborators.

<sub>Part of my morphing-aircraft control research at the Seoul National University Flight Dynamics and Control Lab — more at <a href="https://jihoonlee91.github.io/">jihoonlee91.github.io</a>.</sub>
