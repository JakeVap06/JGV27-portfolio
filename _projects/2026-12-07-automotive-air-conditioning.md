---
layout: project
title: "Automotive Air Conditioning: Refrigerant Conversion"
description: "Thermodynamic analysis of converting an automotive air-conditioning system from R-134a to R-1234yf."
technologies: [Thermodynamics, Refrigeration Cycles, Engineering Analysis]
featured: true
image: /assets/images/automotive-ac.png
imagealt: "Automotive vapor-compression refrigeration system showing the compressor, condenser, expansion valve, and evaporator."
---


## Project Objective

The objective of this project is to evaluate the thermodynamic implications of replacing R-134a refrigerant with R-1234yf in an automotive air-conditioning system while maintaining equivalent cooling capacity.

The analysis compares the operating pressures, thermodynamic state properties, refrigerant mass flow rate, compressor power, coefficient of performance, and component design requirements of the two systems.

## System Requirements

| Parameter | Specified Value |
|---|---:|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator temperature | 5 °C |
| Condenser temperature | 50 °C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve | Isenthalpic |

## Part A — Operating Pressures

The operating pressures are determined using the supplied
R-1234yf saturated-temperature property table. Both specified
temperatures are directly tabulated, so interpolation is not required.

### Evaporator Pressure

At an evaporator temperature of 5 °C:

P₁ = P₄ = P_sat(5 °C) = 3.73075 bar (absolute)

### Condenser Pressure

At a condenser temperature of 50 °C:

P₂ = P₃ = P_sat(50 °C) = 13.023 bar (absolute)

### Compressor Pressure Ratio

The compressor pressure ratio is calculated as:

rₚ = P₂ / P₁

rₚ = 13.023 / 3.73075 = 3.491

| Quantity | R-134a | R-1234yf |
|---|---:|---:|
| Evaporator pressure (bar abs.) | 3.626 | 3.73075 |
| Condenser pressure (bar abs.) | 13.189 | 13.023 |
| Compressor pressure ratio | 3.64 | 3.491 |

Percentage change in pressure ratio:

Δrₚ = [(3.491 − 3.64) / 3.64] × 100 = −4.10%

The R-1234yf system operates with a slightly higher evaporator
pressure and a slightly lower condenser pressure, resulting in
a 4.10% reduction in compressor pressure ratio.

## Part B — Thermodynamic State Analysis

### State 1 — Compressor Inlet

The refrigerant enters the compressor as saturated vapor at 5 °C.
Using the R-1234yf saturated-temperature table:

- P₁ = 3.73075 bar (absolute)
- T₁ = 5 °C
- h₁ = 366.52 kJ/kg
- s₁ = 1.5987 kJ/(kg·K)
- v₁ = 0.048235 m³/kg
- x₁ = 1

### State 3 — Condenser Outlet

The refrigerant exits the condenser as saturated liquid at 50 °C.

From the saturated-temperature table:

- P₃ = 13.023 bar (absolute)
- T₃ = 50 °C
- h₃ = 269.85 kJ/kg
- x₃ = 0

### State 4 — Expansion Valve Outlet

The expansion valve is isenthalpic, meaning:

h₄ = h₃ = 269.85 kJ/kg

At the evaporator pressure, the saturated liquid and vapor
enthalpies are:

- hf = 206.51 kJ/kg
- hg = 366.52 kJ/kg

Since hf < h₄ < hg, state 4 is a saturated liquid-vapor mixture.

The quality is calculated as:

x₄ = (h₄ − hf) / (hg − hf)

x₄ = (269.85 − 206.51) / (366.52 − 206.51)

**x₄ = 0.39585**

Approximately 39.6% of the refrigerant is vapor by mass.

### State 2s — Isentropic Compressor Outlet

For ideal isentropic compression:

s₂ₛ = s₁ = 1.5987 kJ/(kg·K)

P₂ₛ = 13.023 bar (absolute)

At the condenser saturation temperature of 50 °C:

- sf = 1.2312 kJ/(kg·K)
- sg = 1.6092 kJ/(kg·K)
- hf = 269.85 kJ/kg
- hg = 391.98 kJ/kg

Since sf < s₂ₛ < sg, the ideal compressor outlet lies
inside the saturation dome.

The quality is calculated using entropy:

x₂ₛ = (s₂ₛ − sf) / (sg − sf)

x₂ₛ = (1.5987 − 1.2312) / (1.6092 − 1.2312)

x₂ₛ = 0.97222

The corresponding enthalpy is:

h₂ₛ = hf + x₂ₛ(hg − hf)

h₂ₛ = 269.85 + 0.97222(391.98 − 269.85)

**h₂ₛ = 388.588 kJ/kg**

Superheated-vapor table interpolation is not necessary
because the ideal outlet is a saturated mixture.

### State 2 — Actual Compressor Outlet

The compressor isentropic efficiency is 75%.

ηc = (h₂ₛ − h₁) / (h₂ − h₁)

Rearranging:

h₂ = h₁ + (h₂ₛ − h₁) / ηc

h₂ = 366.52 + (388.588 − 366.52) / 0.75

**h₂ = 395.944 kJ/kg**

Since h₂ exceeds the saturated vapor enthalpy of
391.98 kJ/kg at the condenser pressure, the actual
compressor outlet is superheated vapor.

### R-1234yf State Table

| State | P (bar abs.) | Temperature / Phase | h (kJ/kg) | Quality |
|---|---:|---|---:|---:|
| 1 | 3.73075 | Saturated vapor, 5 °C | 366.520 | 1.000 |
| 2s | 13.023 | Saturated mixture, 50 °C | 388.588 | 0.972 |
| 2 | 13.023 | Superheated vapor | 395.944 | N/A |
| 3 | 13.023 | Saturated liquid, 50 °C | 269.850 | 0.000 |
| 4 | 3.73075 | Saturated mixture, 5 °C | 269.850 | 0.396 |

Additional required state properties:

- s₁ = s₂ₛ = 1.5987 kJ/(kg·K)
- v₁ = 0.048235 m³/kg

All property values were obtained from the supplied
R-1234yf saturated-temperature table.

## Part C — System Performance

### Refrigeration Effect

The refrigeration effect is the heat absorbed per unit mass
of refrigerant passing through the evaporator.

qe = h₁ − h₄

qe = 366.52 − 269.85

**qe = 96.67 kJ/kg**

### Refrigerant Mass Flow Rate

The required evaporator cooling capacity is 6.50 kW.

ṁ = Q̇e / qe

ṁ = 6.50 / 96.67

**ṁ = 0.067239 kg/s**

### Compressor Power

The compressor power is calculated using the actual
enthalpy change across the compressor.

Ẇc = ṁ(h₂ − h₁)

Ẇc = 0.067239(395.943 − 366.52)

**Ẇc = 1.9784 kW**

### Cooling Coefficient of Performance

COP = Q̇e / Ẇc

COP = 6.50 / 1.9784

**COP = 3.2855**

### Condenser Heat Rejection

The condenser must reject both the heat absorbed by the
evaporator and the work supplied to the compressor.

Q̇c = Q̇e + Ẇc

Q̇c = 6.50 + 1.9784

**Q̇c = 8.4784 kW**

### Compressor Inlet Volumetric Flow Rate

V̇₁ = ṁv₁

V̇₁ = 0.067239 × 0.048235

**V̇₁ = 0.0032433 m³/s**

Converting to cubic meters per hour:

V̇₁ = 0.0032433 × 3600

**V̇₁ = 11.676 m³/h**

### R-1234yf Performance Summary

| Quantity | Result |
|---|---:|
| Refrigeration effect | 96.67 kJ/kg |
| Refrigerant mass flow rate | 0.067239 kg/s |
| Compressor power | 1.9784 kW |
| Cooling COP | 3.2855 |
| Condenser heat rejection | 8.4784 kW |
| Compressor inlet volumetric flow rate | 11.676 m³/h |


## Part D — Engineering Evaluation

### Performance Comparison

The percentage changes are calculated relative to the
original R-134a system using the following equation:

Percent change = [(New value − Original value) / Original value] × 100

| Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar abs.) | 3.626 | 3.73075 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | −1.26% |
| Pressure ratio | 3.64 | 3.491 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.067239 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.943 | — |
| Inlet volumetric flow (m³/h) | 10.19 | 11.676 | +14.58% |
| Compressor power (kW) | 1.79 | 1.9784 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |

### Refrigerant Mass Flow Rate

The required refrigerant mass flow rate increases by
33.65% because the refrigeration effect of R-1234yf
is lower than that of R-134a. Since each kilogram of
refrigerant absorbs less heat, more refrigerant must
be circulated to achieve the same cooling capacity
of 6.50 kW.

### Compressor Displacement

The compressor must accommodate the increased
volumetric flow rate required by R-1234yf.

Assuming constant compressor speed and volumetric
efficiency:

V̇₁ = ηv × Vd × N

Vd,yf / Vd,134a = V̇₁,yf / V̇₁,134a

Vd,yf / Vd,134a = 11.676 / 10.19 = 1.1458

**Required increase in compressor displacement = 14.58%**

The compressor displacement must therefore increase
by approximately 14.6% to maintain the same cooling
capacity under these assumptions.

### Compressor Power and Cooling COP

The compressor power increases by approximately
10.53%. Although the work required to compress each
kilogram of refrigerant decreases, the increased
mass flow rate results in a greater overall power
requirement.

Since more power is required to achieve the same
cooling effect, the cooling COP decreases by
approximately 9.49%.

### Condenser Heat Rejection

The condenser must reject both the heat absorbed
by the evaporator and the energy supplied by the
compressor. Since compressor power increases while
cooling capacity remains constant, the condenser
heat-rejection requirement increases by 2.27%.

### Operating Pressures

The evaporator pressure increases by 0.10475 bar,
while the condenser pressure decreases by 0.166 bar.

These changes result in an approximately 4.10%
reduction in the compressor pressure ratio.

### Component Design Considerations

The compressor and expansion valve must be
reconsidered when changing refrigerants because
the original components may not be optimized for
the physical properties and operating conditions
of the replacement refrigerant.

Differences in refrigerant density, required mass
flow rate, and operating pressure affect the
requirements of these components.

The compressor must accommodate the increased
volumetric flow, while the expansion valve may
need to be resized or recalibrated to regulate
the increased refrigerant mass flow at the new
operating pressures.

The condenser should also be evaluated to ensure
that it can accommodate the increased heat-rejection
requirement.

## Conclusion

The conversion from R-134a to R-1234yf allows
the automotive air-conditioning system to maintain
the same cooling capacity of 6.50 kW and evaporator
temperature of 5 °C.

However, because R-1234yf has a lower refrigeration
effect per kilogram, the system requires a higher
refrigerant mass flow rate, greater compressor
displacement, and more compressor power. These
changes result in a lower cooling COP.

This analysis demonstrates that changing the
refrigerant in a refrigeration system is not
necessarily a direct substitution. Even when
the required cooling output remains unchanged,
differences in refrigerant properties can require
changes to the design and operation of individual
components.

The results represent a simplified thermodynamic
comparison under fixed operating conditions.
Additional analysis would be necessary to determine
the actual performance of a redesigned automotive
air-conditioning system.
