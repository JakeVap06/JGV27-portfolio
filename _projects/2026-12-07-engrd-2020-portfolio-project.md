---
layout: project
title: "ENGRD 2020 - Pedestrian Bridge Design"
description: "Structural analysis and iterative mass optimization of a 12-meter pedestrian Warren truss bridge."
technologies:
  - Structural Mechanics
  - Truss Analysis
  - Excel
  - Engineering Design
image: /assets/images/bridge-final-design.png
imagealt: "Final dimensioned Warren truss bridge design"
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

[Download Computational Model]({{ site.baseurl }}/assets/bridge_analysis.xlsx)

The workbook is organized around six independent outer diameters. Member cross-sectional properties, masses, self-weight, joint forces, support reactions and safety factors are linked by formulas. Member weight is represented by equal downward loads at the two end joints. Separate downward unit-load cases allow vertical displacements to be computed at every unsupported joint using virtual work.

### Model Validation


To validate the computational model, structural self-weight was initially disabled and the calculated member forces were compared with the preliminary handwritten method-of-joints analysis.

| Member Group | Hand Calculation (kN) | Computational Result (kN) |
|---|---:|---:|
| AD / CG | -6.009 | -6.009 |
| AE / CF | 6.009 | 6.009 |
| BE / BF | 0 | 0 |
| AB / BC | -6.667 | -6.667 |
| DE / FG | 3.333 | 3.333 |
| EF | 6.667 | 6.667 |

Positive values indicate tension, while negative values indicate compression.

The computational results agree with the handwritten analysis to the displayed precision, validating the equilibrium calculations for the pedestrian-only loading condition.

![Computational model validation]({{ site.baseurl }}/assets/images/bridge-model-validation.png)




### Self-Weight Analysis

Following preliminary member sizing, the mass and weight of each individual truss member were calculated using:

**mᵢ = ρAᵢLᵢ**

**Wᵢ = mᵢg**

To maintain the idealized pin-jointed truss model, half of each member's weight was applied as a downward force at each of its two end joints.

The resulting joint loads were added to the pedestrian loads, and the support reactions and internal member forces were recalculated.

For the symmetric loading condition, the vertical support reactions are given by:

**D<sub>y</sub> = G<sub>y</sub> = (15,000 + W<sub>truss</sub>) / 2**

where the weight of one longitudinal truss is expressed in newtons.

### Vertical Deflection

Vertical deflection was evaluated using the unit-load method. A hypothetical downward unit force was applied independently at each unsupported joint.

The internal member forces resulting from these virtual loading conditions were combined with the actual member forces using:

**δ<sub>j</sub> = Σ [Nᵢ n<sub>ij</sub> Lᵢ / (Aᵢ Eᵢ)]**

where the summation includes all 11 members of one longitudinal truss, and:

- Nᵢ is the actual axial member force.
- n<sub>ij</sub> is the member force per unit virtual load applied at joint j.
- Lᵢ is the member length.
- Aᵢ is the cross-sectional area.
- Eᵢ is Young's modulus.

The maximum absolute vertical nodal displacement was compared against the allowable deflection of 25 mm.

## Design Iterations and Optimization

### Baseline Design

A uniform outer diameter of 60 mm was used to establish a feasible reference design. Structural self-weight was included.

Although this design satisfied all modeled structural requirements, the relatively high factors of safety indicated that substantial material could be removed.

![Baseline design results]({{ site.baseurl }}/assets/images/bridge-baseline.png)

### Theoretical Minimum Design

The theoretical minimum diameters previously calculated using yielding and Euler buckling criteria were evaluated without structural self-weight.

Although the factors of safety were approximately 2.0, the maximum vertical deflection was 40.500 mm, exceeding the allowable limit of 25 mm.

This demonstrated that strength-based sizing alone was insufficient.

![Theoretical minimum design]({{ site.baseurl }}/assets/images/bridge-theoretical-minimum.png)

### Iteration 1

The preliminary diameters were increased to convenient nominal dimensions in increments of 5 mm, and structural self-weight was incorporated.

The resulting design satisfied the yielding and deflection requirements. However, members BE and BF, which were previously zero-force members, experienced compression due to the structural self-weight.

Their buckling factor of safety was only 0.258, requiring further modification.

![First design iteration]({{ site.baseurl }}/assets/images/bridge-iteration-1.png)

### Iteration 2

The outer diameters of members BE and BF were increased from 10 mm to 20 mm while the remaining member dimensions were unchanged.

This resolved the buckling deficiency while adding only 5.786 kg to the total structural mass. The resulting design satisfied all modeled constraints and was selected as the final configuration.

![Second design iteration]({{ site.baseurl }}/assets/images/bridge-iteration-2.png)

### Comparison of Design Iterations

| Parameter | Baseline | Theoretical Minimum | Iteration 1 | Iteration 2 |
|---|---:|---:|---:|---:|
| Mass (kg) | 400.892 | 99.285 | 120.016 | 125.802 |
| Minimum Yield FS | 109.986 | 1.999 | 3.383 | 3.371 |
| Minimum Buckling FS | 3.524 | 1.999 | 0.258 | 2.508 |
| Max. Deflection (mm) | 1.208 | 40.500 | 20.390 | 20.356 |
| Self-Weight Included | Yes | No | Yes | Yes |
| Mass Reduction (%) | 0 | 75.23 | 70.06 | 68.62 |
| Model Result | Pass | Fail | Fail | Pass |


## Final Design

The selected design consists of two identical titanium Warren trusses with hollow circular cross sections and a constant inner-to-outer diameter ratio of 0.8.

### Final Member Dimensions

| Members | Length (m) | Outer Diameter (mm) | Inner Diameter (mm) | Wall Thickness (mm) |
|---|---:|---:|---:|---:|
| AD / CG | 3.606 | 50 | 40 | 5 |
| AE / CF | 3.606 | 10 | 8 | 1 |
| BE / BF | 3.606 | 20 | 16 | 2 |
| AB / BC | 4.000 | 55 | 44 | 5.5 |
| DE / FG | 4.000 | 10 | 8 | 1 |
| EF | 4.000 | 10 | 8 | 1 |

![Final dimensioned bridge design]({{ site.baseurl }}/assets/images/bridge-final-design.png)

### Final Design Verification

| Design Requirement | Required | Final Result |
|---|---:|---:|
| Span | 12 m | 12 m |
| Height | 2-3 m | 3 m |
| Width | 2 m | 2 m |
| Pedestrian Loading | 30 kN | 30 kN |
| Minimum Yield FS | 2.0 | 3.371 |
| Minimum Buckling FS | 2.0 | 2.508 |
| Maximum Deflection | 25 mm | 20.356 mm |
| Self-Weight Included | Yes | Yes |

The final combined mass of both longitudinal trusses is 125.802 kg, representing a 68.62% reduction relative to the initial uniform-diameter design.

### Conclusion

The iterative design process resulted in a 68.62% reduction in structural mass while satisfying all modeled strength, buckling, and deflection constraints.

One of the most significant observations was that the theoretical minimum dimensions obtained from strength calculations did not satisfy the deflection requirement. Additionally, incorporating structural self-weight introduced compressive forces into members that were initially classified as zero-force members.

The final design uses nominal outer diameters in increments of 5 mm rather than dimensions corresponding exactly to the theoretical minimum requirements. This simplifies dimensional specification and provides additional structural margin, although specific manufacturing tolerances have not been verified.

### Limitations and Further Considerations

The primary optimization objective was minimizing structural mass rather than cost. Although titanium was selected for its high specific strength, conventional structural steel may provide a more economical solution in practice.

The analysis assumes ideal pin joints, linear elastic behavior, symmetrical loading, and adequate lateral restraint. Decking weight, connection design, local wall buckling, manufacturing imperfections, fatigue, and environmental loading were not explicitly evaluated.

The final design represents the lightest acceptable configuration among the evaluated iterations, rather than a proven global optimum. Further analysis would be necessary before considering real-world construction.


- ENGRD 2020 Fall 2026 portfolio problem statement.
- ENGRD 2020 formula sheet, Table 1: Typical Properties of Selected Materials Used in Engineering.
- [View Original Handwritten Design Notes]({{ site.baseurl }}/assets/bridge-original-notes.pdf)
<!-- TODO: Add a verified technical reference for virtual work. -->

