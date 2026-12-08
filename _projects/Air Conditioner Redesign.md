---
layout: project
title: Automobile Air Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
featured: false   # change to true to always show this project on your home page
image: /assets/images/air-conditioner-flowchart.png
imagealt: flowchart of air conditioner
---

# Objective

An automobile air-conditioning system must be redesigned to use R-1234yf instead of R-134a.
The redesigned system must provide the same evaporator cooling capacity while operating at
the same evaporator temperature. Given a complete R-134a baseline, I used the
supplied R-1234yf property tables to determine the operating conditions and performance of the replacement system.

# Assumptions and Design Requirements

- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat).
- Saturated liquid leaves the condenser (zero liquid subcooling).
- The expansion valve is isenthalpic: $h_4 = h_3$.
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.

| Design Parameter | Specified value |
|:---|---:|
| Evaporator cooling capacity, \(Q_e\) | 6.50 kW |
| Evaporator saturation temperature, \(T_e\) | 5 °C |
| Condenser saturation temperature, \(T_c\) | 50 °C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency, \(n_c\) | 0.75 |
| Expansion valve | Isenthalpic |

# R-1234yf operating pressures
### 1. Evaporator Pressure

  At an evaporator temperature of $5^\circ\text{C}$, the saturation pressure is:

$$
P_{\text{sat}}(5^\circ\text{C}) = 3.73 \text{ bar}
$$

### 2. Condenser Pressure

  At a condenser temperature of $50^\circ\text{C}$, the saturation pressure is:

$$
P_{\text{sat}}(50^\circ\text{C}) = 13.02 \text{ bar}
$$

### 3. Compressor pressure ratio

$$\frac{P_2}{P_1} = \frac{13.02}{3.73} = 3.49$$

  The pressure ratio for R-134a is 3.64. Therefore, the percentage difference for R-1234yf is

$$\frac{3.64-3.49}{3.64}\times 100 = -4.12%$$

  Thus, R-1234yf has a 4.12% lower compressor pressure ratio than R-134a.

# Four Thermodynamic States
Below are the relevant properties for each state. 

## 1. State 1  

State 1 is a saturated vapor at an evaporator temperature of $5^\circ\text{C}$. From the R-1234yf property tables:

**Specific enthalpy:**

$$h_1 = 366.52 \text{ kJ/kg}$$

**Specific entropy:**

$$s_1 = 1.5987 \text{ kJ/(kg}\cdot\text{K)}$$

**Specific volume:**

$$v_1 = 0.0482 \text{ m}^3/\text{kg}$$

## 2. State 3: 

$$h_3 = 269.85 \text{ kJ/kg}$$

## 3. State 4: 

The expansion-valve is isenthalpic so  h<sub>4</sub> = h<sub>3</sub>. 
At 3.73 bar, h<sub>f</sub> < h<sub>4</sub> < h<sub>g</sub>, so the refrigerant is a two-phase mixture (inside the saturation dome).

The quality at State 4 is calculated using the saturated liquid and vapor enthalpies:

$$
h_4 = h_f + x_4(h_g-h_f)
$$

$$
x_4 = \frac{269.85-206.51}{366.52-206.51} = 0.396
$$

## 4. State 2s 
At the condenser pressure, s<sub>2</sub> = s<sub>1</sub>. At 13.02 bar, s<sub>f</sub> < s<sub>2s</sub> < s<sub>g</sub>, so the refrigerant is a two-phase mixture (inside the saturation dome).

$$
x_{2s} = \frac{s_{2s}-s_f}{s_g-s_f}
$$

$$
x_{2s} = \frac{1.5987-1.2312}{1.6092-1.2312} = 0.9722
$$

$$
h_{2s} = h_f + x_{2s}(h_g-h_f)
$$

$$
h_{2s} = 269.85 + 0.9722(391.98-269.85)
$$

$$
h_{2s} = 388.59 \text{ kJ/kg}
$$

$$
0.75 = \frac{388.59-366.52}{h_2-366.52}
$$

$$
h_2 = 395.74 \text{ kJ/kg}
$$

## 5. State 2
Given that the compressor isentropic efficiency is $0.75$:

$$
n_c = \frac{h_{2s}-h_1}{h_2-h_1}
$$

$$
0.75 = \frac{388.59-366.52}{h_2-366.52}
$$

Thus, the actual discharge enthalpy is:

$$
h_2 = 395.74 \text{ kJ/kg}
$$

## R-1234yf Thermodynamic State Summary Table
This table is filled in with the **relevant** state properties.

| State | Description | $P$ (bar abs) | $T$ (°C) | $h$ (kJ/kg) | $s$ (kJ/(kg⋅K)) | $v$ (m^3/kg) |
|:---:|:---|---:|---:|---:|---:|---:|
| 1 | Saturated vapor, compressor inlet | 3.73 | 5 |366.52| 1.5987 | 0.0482 |
| 2s | Isentropic compressor outlet | 13.02 | — | 388.59 | 1.5987 | — |
| 2 | Actual compressor outlet | 13.02 | — | 395.74 | — | — |
| 3 | Saturated liquid, condenser outlet |13.02 | 50 | 269.85 | — | — |
| 4 | Expansion-valve outlet | 3.73 | — | 269.85 | — | — |


# R-1234yf system performance
### 1. Refrigeration effect
$$
q_e = h_1 - h_4 = 96.67 \text{ kJ/kg}
$$

### 2. Required Refrigerant Mass Flow Rate
Given the cooling capacity of $\dot{Q}_e = 6.50 \text{ kW}$:

$$
\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50}{96.67} = 0.0672 \text{ kJ/kg}
$$

### 3. Compressor Power
$$
\dot{W}_c = \dot{m}(h_2-h_1) = (0.0672 \text{ kJ/kg})(395.74-366.52) = 1.978 \text{ kW}
$$

### 4. Cooling Coefficient of Performance (COP)

$$
COP_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50 \text{ kW}}{1.978 \text{ kW}} = 3.286
$$

### 5. Condenser Heat-Rejection Rate

$$
\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50 \text{ kW} + 1.978 \text{ kW}
$$

### 6. Compressor Inlet Volumetric Flow Rate

$$
\dot{V}_1 = \dot{m}v_1 = (0.0672)(0.0482) = 0.00324 \text{ m}^3/\text{s} = 11.69 \text{ m}^3/\text{h}
$$

## Refrigerant Baseline Comparison

| Quantity | R-134a Result | R-1234yf Result |
|:---|---:|---:|
| Evaporator pressure (bar absolute) | 3.626 | 3.73 |
| Condenser pressure (bar absolute) | 13.189 | 13.02 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.0672 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.74 |
| Compressor power (kW) | 1.79 | 1.978 |
| Cooling COP | 3.63 | 3.286 |
| Condenser heat rejection (kW) | 8.29 | 8.478 |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.66 |
| Compressor pressure ratio | 3.64 | 3.49 |

# Evaluating the conversion

The required refrigerant mass flow rate for R-1234yf is 33.6% higher than that of R-134a:

$$
\frac{0.0672-0.05031}{0.05031}\times100=33.6\%
$$

The compressor inlet volumetric flow rate is 14.4% higher:

$$
\frac{11.66-10.19}{10.19}\times100=14.4\%
$$

If the compressor speed and volumetric efficiency remain unchanged, the required compressor displacement is:

$$
V_{d,yf}=V_{d,134a}\left(\frac{\dot V_{1,yf}}{\dot V_{1,134a}}\right)
$$

$$
V_{d,yf}=V_{d,134a}\left(\frac{11.66}{10.19}\right)
$$

Therefore, the compressor displacement must increase by 14.4% to maintain the same cooling capacity.

The compressor power for R-1234yf is 10.5% higher than that of R-134a:

$$
\frac{1.978-1.79}{1.79}\times100=10.5\%
$$

Its COP is approximately 9.5% lower:

$$
\frac{|3.286-3.63|}{3.63}\times100=9.5\%
$$

The condenser heat rejection requirement for R-1234yf is 2.27% higher than that of R-134a:

$$
\frac{8.478-8.29}{8.29}\times100=2.27\%
$$

Lastly, the operating pressures for R-1234yf at states 1 and 4 are 0.104 bar higher than those of R-134a, while the operating pressures at states 2 and 3 are 0.169 bar lower.

| Parameter | Percent change (R-1234yf relative to R-134a) |
|:---|---:|
| Refrigerant mass flow rate | +33.6% |
| Compressor inlet volumetric flow rate | +14.4% |
| Required compressor displacement | +14.4% |
| Compressor power | +10.5% |
| Coefficient of performance (COP) | -9.5% |
| Condenser heat rejection | +2.27% |
| Evaporator pressure (States 1 and 4) | +2.87% |
| Condenser pressure (States 2 and 3) | -1.28% |
| Cooling capacity | 0% |

Even though the cooling capacity and the evaporator temperature are unchanged, changing the refrigerant may require changes to the compressor and expansion valve. As shown above in calculations above, the new refrigerant requires a higher mass flow rate, volumetric flow rate, and compressor power, so we would use a larger, more powerful compressor. The difference in pressure drop across the expansion valve would also impact the amount of refrigerant that must pass through. Thus, the expansion valve may also need to be resized. Also, R-1234yf is slightly flammable, so any component that is not flame resistant should be replaced. To be certain of all of the required changes, the compatibility of the existing components should be systematically tested with R-1234yf.