# CrackPy — Crack Analysis Tool in Python

This wiki documents **[CrackPy 1.4.0](https://github.com/dlr-wf/crackpy/releases/tag/1.4.0)**, released on **25 September 2026**. The examples and implementation notes refer to the [source code at tag `1.4.0`](https://github.com/dlr-wf/crackpy/tree/1.4.0).

CrackPy is research software for detecting cracks and characterising crack-tip fields from full-field displacement and strain data. Inputs can come from digital image correlation (DIC), finite-element calculations or analytical fields. The package combines geometric crack detection, fitting of analytical fields and numerical contour integrals.

The experimental and computational context is described in Strohmann et al., *Next generation fatigue crack growth experiments of aerospace materials*, Scientific Reports **14**, 14075 (2024), [doi:10.1038/s41598-024-63915-x](https://doi.org/10.1038/s41598-024-63915-x).

## Start here

Install the pinned version in a Python **3.12 or newer** environment:

```bash
python -m pip install "crackpy==1.4.0"
```

See [getting started](2.1-Getting-started) for an isolated environment, source checkout and first executable example. Repository datasets are separate from the installed package.

## Analysis workflow

![Schematic overview](https://github.com/dlr-wf/crackpy/assets/106669240/b1c32ec7-f031-4884-b45e-2417f073c705)

*Conceptual workflow from the original wiki: DIC fields and loading information support crack localisation and fracture-parameter evaluation. Image correlation itself is performed by the DIC software before the exported fields are analysed in CrackPy.*

1. Export fields and metadata using a documented coordinate system, strain measure and unit convention.
2. Read the nodemap and inspect its valid domain and mesh topology.
3. Determine the crack tip and extension direction, manually or with a detection method.
4. Transform the fields into the crack-tip coordinate system.
5. Select a mechanically valid fit region and/or integration contours, run the analysis and examine sensitivity to these choices.
6. Preserve inputs, settings, source version, intermediate checks and outputs with the scientific result.

Crack-tip localisation and fracture-parameter extraction are distinct steps. A successful neural-network prediction, a small fit residual or a completed computation does not independently establish physical accuracy.

## What the package provides

| Area | Implemented capabilities | Documentation |
|---|---|---|
| Input | Nodemap reader, metadata, coordinate transformations and triangular mesh conversion | Sections 3.1–3.4 |
| Crack detection | Neural-network tip/path detection, line-intercept method, iterative tip correction | Sections 4.1–4.4 |
| Fracture analysis | J-integral, interaction integral, Bueckner–Chen conjugate-work integral, Williams and CJP field fitting | Sections 5.1–5.3 |
| Simulation data | Analysis of compatible FE fields and synthetic-field comparisons | Section 6.1 |
| Visualisation | Static figures, VTK/PyVista and interactive viewing | Sections 3.4 and 7.1 |
| Theory | Conventions, assumptions, equations and primary references | Sections 8.1–8.4 |

Version 1.4.0 also contains J mode-decomposition and antiplane field routines. The relevant method and theory pages explain the requirements for using plane strain, Mode III or CJP fields and fitted quantities quantitatively. The documentation distinguishes a published mechanical model from the correctness of every implementation path.

### Original module overview

![CrackPy](https://github.com/dlr-wf/crackpy/assets/106669240/882482d1-beee-4a6c-9ad3-6a6f557362d1)

*Original module and data-flow diagram, retained for orientation. Its module names and numbered literature references belong to the earlier wiki. In 1.4.0, the DIC and simulation branches shown here are handled through the separate [DIC export workflow](3.3-DIC-control) and [compatible simulation data](6.1-Simulations); the capability table above and the current API examples describe the release's available interfaces. Bibliographic details are in [References](8.4-References).*

### Example visual outputs

![example_image_output](https://github.com/dlr-wf/crackpy/assets/106669240/2c71414f-f241-4bba-ac75-2288d994251a)

*Original single-field output showing evaluation nodes, fitting regions and reported parameters. The numerical values belong to that earlier example. The J-derived intensity labelled `K_I` in the image should be read as the energy-equivalent `K_J`; current quantity definitions and interpretation are explained in [fracture analysis](5.1-Fracture-Analysis).*

![explanation](https://github.com/dlr-wf/crackpy/assets/106669240/fdcfc9e5-bef9-4bc3-a9b8-29d6001c2aa1)

*Original animation illustrating comparisons between fracture-parameter histories during a crack-growth experiment. It retains the earlier example's results and presentation.*

## All pages

| Page | Topic |
|---|---|
| [2.1 Getting started](2.1-Getting-started) | Installation, examples and migration |
| [3.1 Input data format](3.1-Input-data-format) | Column layout, units, shear convention and metadata |
| [3.2 Read the data](3.2-Read-the-data) | Reading, constitutive reconstruction and coordinate transforms |
| [3.3 DIC control](3.3-DIC-control) | Separate ZEISS/ARAMIS exporter workflow |
| [3.4 Plotting the data](3.4-Plotting-the-data) | Connectivity, VTK and static plotting |
| [4.1 Crack detection (AI)](4.1-Crack-detection-(AI)) | Network-based localisation and pipelines |
| [4.2 Explainable AI for crack detection](4.2-Explainable-AI-for-crack-detection) | Attribution visualisation and interpretation |
| [4.3 Crack detection (Line Intercept Method)](4.3-Crack-detection-(Line-Intercept-Method)) | Displacement-profile fitting |
| [4.4 Crack-tip correction](4.4-Crack-tip-correction) | Williams-based correction and convergence checks |
| [5.1 Fracture Analysis](5.1-Fracture-Analysis) | Single-field and multi-file workflows |
| [5.2 Postprocessing](5.2-Postprocessing) | Tagged text results and CSV export |
| [5.3 Crack-tip field](5.3-Crack-tip-field) | Analytical field interfaces and examples |
| [6.1 Simulations](6.1-Simulations) | FE import, export and validation |
| [7.1 Interactive visualisation](7.1-Interactive-visualisation) | Interactive field viewers |
| [8.1 Theory and conventions](8.1-Theory-and-conventions) | Kinematics, elasticity, units and validity |
| [8.2 J-integral and mode decomposition](8.2-J-integral-and-mode-decomposition) | Energy integrals, mode separation and SIF conversion |
| [8.3 Williams and CJP fields](8.3-Williams-and-CJP-fields) | Expansions, fitting, coefficients and model limitations |
| [8.4 References](8.4-References) | Primary literature and source map |

## Important physical conventions

The standard examples use isotropic, infinitesimal linear elasticity and **plane stress**. Coordinates and displacements are in mm; elastic moduli and stresses are in MPa. Tensor shear strain is half the engineering shear strain. The API's `sig_vm` and `eps_vm` have specific definitions explained in [reading data](3.2-Read-the-data).

A J-integral is an energy-release quantity, not a stress-intensity factor. With mm/MPa input, its native unit is N/mm. Converting a native intensity in MPa√mm to MPa√m requires division by $`\sqrt{1000}`$. The signed in-plane mode factors cannot in general be recovered separately from one scalar J value. See [theory and conventions](8.1-Theory-and-conventions) and [J-integral theory](8.2-J-integral-and-mode-decomposition).

For measured fields, document the reference load state, residual deformation, rigid-body-motion handling, missing data and the fit/contour region. Linear-elastic reconstructions do not establish general elastic–plastic validity inside a plastic zone or under arbitrary cyclic loading.

## Software and method citation

[![DOI](https://zenodo.org/badge/554689806.svg)](https://zenodo.org/badge/latestdoi/554689806)

*Project DOI badge linking to the latest archived project record. This wiki documents release **1.4.0**, identified at the top of this page.*

For a reproducible software citation, record **CrackPy 1.4.0**, Git tag `1.4.0`, the exact commit used for your analysis and the analysis settings. Use the release's [CITATION.cff](https://github.com/dlr-wf/crackpy/blob/1.4.0/CITATION.cff) and cite the relevant method papers in [References](8.4-References).

The DOI in that `CITATION.cff`, `10.1038/s41598-024-63915-x`, identifies the 2024 journal article. It is not a version-specific archive DOI for software release 1.4.0. Do not label an older Zenodo software record as an archive of 1.4.0 without verifying its deposited version.

## License, research scope and contact

CrackPy is distributed under the [MIT License](https://github.com/dlr-wf/crackpy/blob/1.4.0/LICENSE). The project's [README](https://github.com/dlr-wf/crackpy/blob/1.4.0/README.md) states its research-only scope and cautions against production or specification use. Scientific users remain responsible for checking the applicability and accuracy of their particular analysis.

Development and scientific authorship are recorded in the release's README and citation metadata. For questions about the research or contributions, contact [Eric Breitbarth](mailto:eric.breitbarth@dlr.de) or use the repository's [issue tracker](https://github.com/dlr-wf/crackpy/issues).
