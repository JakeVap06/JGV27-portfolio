---
layout: project
title: "ENGRD 2020 - Pedestrian Bridge Design"
description: "Structural analysis and iterative mass optimization of a 12-meter pedestrian Warren truss bridge."
technologies:
  - Structural Mechanics
  - Truss Analysis
  - Excel
  - Engineering Design
image: /assets/images/bridge-design.png
imagealt: "Initial dimensioned Warren truss sketch"
featured: true
---

<!-- AI-assisted draft based on your original notes. Review and revise in your own voice. TODO sections are not final results. -->

## Project Objective

This project investigates a lightweight pedestrian bridge spanning a 12-meter gorge. The goal is to minimize the mass of the longitudinal trusses while meeting the specified strength, stability and vertical deflection constraints. The approach begins with handwritten static equilibrium calculations, followed by preliminary member sizing and parametric evaluation of candidate designs.

## Design Requirements

| Parameter | Requirement |
|---|---|
| Span | 12 m |
| Height | 2–3 m |
| Width | 2 m |
| Total pedestrian loading | 30 kN, uniformly distributed |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |
| Structural model | Symmetric planar pin-jointed trusses |

Member self-weight must be included in final verification. The current analytical scope is the two longitudinal trusses; decking, connections and lateral bracing are not included in the calculated mass.

## Initial Truss Design

A Warren truss with a 3 m height and three 4 m bottom-chord panels was chosen as an initial configuration. Each longitudinal truss contains seven joints and eleven members. The horizontal members are 4 m long, and each diagonal is √13 m long. The triangulated geometry is stable in the plane and satisfies the static determinacy count of 11 + 3 = 2 × 7.

![Original dimensioned truss sketch]({{ site.baseurl }}/assets/images/bridge-design.png)

The pedestrian load is split evenly between the two longitudinal trusses. Assuming deck loads are transferred at the lower joints, the 15 kN load on each truss is represented by 2.5, 5, 5 and 2.5 kN downward at D, E, F and G respectively. Self-weight is omitted in this initial calculation only.

![Equivalent concentrated joint loads]({{ site.baseurl }}/assets/images/bridge-joint-loads.png)

## Preliminary Structural Analysis

Symmetry gives vertical reactions of 7.5 kN at D and G, with zero horizontal reaction at D. The method of joints is applied using a tension-positive sign convention.

![Handwritten member-force summary]({{ site.baseurl }}/assets/images/bridge-force-summary.png)

| Members | Signed axial force (kN) |
|---|---:|
| AD, CG | −6.009 |
| AE, CF | +6.009 |
| BE, BF | 0 |
| AB, BC | −6.667 |
| DE, FG | +3.333 |
| EF | +6.667 |

The largest preliminary tensile and compressive force magnitudes are both 6.667 kN. The middle diagonals are zero-force members for this specific load case, but they remain necessary for geometric stability.

<!-- TODO: Insert corrected joint D, A and E calculations from Notability. -->

## Material Selection

The material properties used in this analysis come from Table 1 of the ENGRD 2020 formula sheet. Titanium is selected as the initial candidate because of its high specific yield strength and its specific modulus comparable to steel and aluminum. The selection is provisional; cost and manufacturability have not been optimized.

| Material | Density (kg/m³) | Yield strength (MPa) | Young's modulus (GPa) | Specific yield strength (kN·m/kg) | Specific modulus (MN·m/kg) |
|---|---:|---:|---:|---:|---:|
| Structural steel | 7860 | 250 | 200 | 31.81 | 25.45 |
| Aluminum | 2710 | 95 | 70 | 35.06 | 25.83 |
| Brass | 8470 | 410 | 105 | 48.41 | 12.40 |
| Bronze | 8800 | 145 | 95 | 16.48 | 10.80 |
| Titanium | 4730 | 830 | 115 | 175.48 | 24.31 |

![Handwritten titanium material assumptions]({{ site.baseurl }}/assets/images/bridge-titanium.png)

For preliminary analysis, compressive yield strength is assumed equal to tensile yield strength. The allowable axial stress is 415 MPa for a factor of safety of 2.

## Cross-Sectional Design

Hollow circular tubes are used throughout the baseline truss. A fixed inner-to-outer diameter ratio of 0.8 permits individual outer diameters to be varied while maintaining geometrically similar sections. This gives a wall thickness equal to 0.1 times the outer diameter. Circular tubes provide equal second moments of area about every centroidal bending axis.

![Handwritten cross-sectional and sizing equations]({{ site.baseurl }}/assets/images/bridge-section-equations.png)

The preliminary size is governed by axial yielding for tension members and by the larger of the yielding and ideal Euler buckling requirements for compression members. The buckling model assumes pin-ended members with effective length equal to member length.

| Members | Yield minimum (mm) | Buckling minimum (mm) |
|---|---:|---:|
| AD, CG | 7.156 | 46.68 |
| AE, CF | 7.156 | — |
| BE, BF | 0 | — |
| AB, BC | 7.537 | 50.47 |
| DE, FG | 5.329 | — |
| EF | 7.537 | — |

These values are theoretical lower bounds under pedestrian loading only, not selected dimensions. In particular, the zero-force members must have nonzero dimensions. Buckling governs the initial compression-member sizing, while the tension-member sizes may increase when deflection and practical limitations are considered.

## Computational Model

<!-- TODO: Independently verify the AI-assisted starter spreadsheet before presenting it as your analysis. -->

[Download the preliminary analysis workbook]({{ site.baseurl }}/assets/files/bridge_analysis_starter.xlsx)

The workbook is organized around six independent outer diameters. Member cross-sectional properties, masses, self-weight, joint forces, support reactions and safety factors are linked by formulas. Member weight is represented by equal downward loads at the two end joints. Separate downward unit-load cases allow vertical displacements to be computed at every unsupported joint using virtual work.

### Model Validation

<!-- TODO: Verify the pedestrian-only case against your hand calculations, verify the self-weight load balance and independently verify at least one virtual-load calculation. Document the checks. -->

### Self-Weight and Deflection

<!-- TODO: Enter your selected trial dimensions and report the support reactions, revised member forces, governing factors of safety, and maximum absolute vertical nodal displacement. -->

## Design Iterations

| Candidate | Diameter selections | Total truss mass (kg) | Minimum FS | Maximum vertical nodal deflection (mm) | Decision |
|---|---|---:|---:|---:|---|
| Baseline | TBD | TBD | TBD | TBD | TBD |
| Iteration 1 | TBD | TBD | TBD | TBD | TBD |
| Iteration 2 | TBD | TBD | TBD | TBD | TBD |

<!-- TODO: Choose and run your own candidates. Discuss which constraints govern and why the final candidate is preferred. Do not claim global optimality. -->

## Final Design and Conclusions

<!-- TODO: Add final dimensioned side and plan drawings, final dimensions, verified safety factors, mass, displacement and engineering limitations. -->

## References and AI Disclosure

- ENGRD 2020 Fall 2026 portfolio problem statement.
- ENGRD 2020 formula sheet, Table 1: Typical Properties of Selected Materials Used in Engineering.
- [Original handwritten design notes]({{ site.baseurl }}/assets/files/bridge-original-notes.pdf) (working notes contain intermediate sign errors; see corrected calculations).
<!-- TODO: Add a verified technical reference for virtual work. -->

