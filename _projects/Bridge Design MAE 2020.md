---
layout: project
title: Bridge Design 
description: Statics and Mechanics of Solids
technologies:
  - ANSYS
featured: false   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---
# Objective and Design Constraints

For my statics class, we were asked to design a lightweight bridge to cross a narrow gorge in Ithaca. We were responsible for: 
1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements

| **Parameter** | **Design Specification** |
|---------------|--------------------------|
|Bridge Span|12 m|
|Truss Height|2.0-3.0 m|
|Bridge Width|2.0 m|
|Maximum Vertical Load|30 kN|
|Minimum Factor of Safety|2.0|
|Maximum allowable Vertical Deflection|25 mm|
|Support conditions| Pin and Roller|
|Structual Configuration|Planar, pin-jointed truss|
|Loading Conditions|Support a uniformly distributed pedestrian load = 30 kN vertical load; loading transferred symmetrical to two longitudinal trusses|  

# Research and Brainstorming 
I began by researching existing truss designs and their applications. Four common designs are the Pratt Truss, the Howe Truss, the Warren Truss, and the K-Truss. The placement of horizontal, vertical, and diagonal members controls how compression and tension are distributed. Pratt Trusses are popular for pedestrian bridges, and I have seen some around Ithaca, so I decided to pursue this design.

![Pratt Truss bridge]({{ "/assets/images/black-dimond-bridge.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}
*Figure 1: Pratt Truss bridge across Ithaca's inlet ([source](https://www.erdmananthony.com/project/black-diamond-trail-bridge/))*

Below is my initial truss layout with horizontal and vertical members all measuring 2 m, meaning that the diagonals are sloped at 45 degrees.

![Initial truss layout]({{ "/assets/images/original-truss-design.png" | relative_url }})
*Figure 2: Initial truss layout sketched in Autodesk Fusion 360*

# Axial Load Calculations 
I used the method of joints to calculate the axial loads in each member. The distributed load of 30 kN from the pedestrians is evenly distributed, so each truss receives 15 kN. The external downward force gets transferred to the bottom joints. The outer joints A and G receive half as much of this force than the inner joints B-F.

![FBD]({{ "/assets/images/FBD.png" | relative_url }})
*Figure 3: FBD - forces in kN, dimensions in m; axes: +y points up, and +x points right*

### Method of Joints

![hand calcs 1]({{ "/assets/images/hand-calcs-1.png" | relative_url }}){: style="width: 48%; display: inline-block; vertical-align: top;"} ![Image two]({{ "/assets/images/hand-calcs-2.png" | relative_url }}){: style="width: 48%; display: inline-block; vertical-align: top;"}
*Figure 4: Hand Calculations*

![updated FBD]({{ "/assets/images/updated-FBD.png" | relative_url }})
*Figure 4: FBD annoted for compression and tension - forces in kN, dimensions in m*

# Material Selection 
Steel is used for many bridge applications, while aluminum is sometimes used for lighter-duty pedestrian bridges. For these reasons, I selected my material based on analysis of different types of steel and aluminum. 

#### Summary Table
![materials]({{ "/assets/images/materials.png" | relative_url }})
*Figure 5: Comparison of steel and aluminum*

The values in the table above were taken from *Statics and Mechanics of Materials* by Ferdinand P. Beer and converted to metric units in Google Sheets. To find the allowable cross sectional area based on members in tension, I used the relationship: 

The factor of safety is defined as

$$
\text{FOS} = \frac{\sigma_y}{F/A}
$$

Setting the factor of safety to 2 and solving for area:

$$
2 = \frac{\sigma_y A}{F} \quad \Rightarrow \quad A_{\min} = \frac{2F}{\sigma_y}
$$

The highest axial force of the members in tension is $$F = 10\ \text{kN}$$ so for each of the materials,

$$
A_{\min} = \frac{2\,(10{,}000\ \text{N})}{\sigma_y}
$$

On average, steel does not require as large of an area. If I am optimizing for material usage, I should select one of the steels. However, it is important to note that steel is much heavier than aluminum. Upon further research on bridge materials, ASTM-A992 is a popular choice due to its strength and streamlined fabrication [1,2]. Thus, based on tension, my design requires a minimum cross sectional area of 58.02 mm^2.

1. https://americansteelandaluminum.com/resources/materials/a709-bridge-steel/		
2. https://www.aisc.org/media/b2rltgbl/b901_sbdh_chapter1.pdf			

From observation, many truss bridges have rectangular cross sections. If I use a solid square cross section, each side would be:

$$
s = \sqrt{58.02}
$$

This value is preliminary. It is the minimum required area for members in tension. The fact that it is so small tells me that I need to do more analysis to determine the true area that I need. 

# Deflection

I used the method “unit-load method for truss deflection” to determine the deflection and compare it to my constraint of 25 mm. 

**Unit Load Method (Virtual Work Method)**

Works by applying a fictitious "unit" load (a load of magnitude 1) at the target joint (D) and direction (downward), then equating external virtual work to internal virtual work

$$
\Delta = \sum \frac{N \, n \, L}{A \, E}
$$

where:

- $\Delta$ = deflection at the target joint in the direction of the unit load
- $N$ = axial member force from the real external loads
- $n$ = axial member force from a unit load
- $L$ = member length
- $A$ = cross-sectional area
- $E$ = modulus of elasticity

By applying the virtual load of 1 kN at point D (and removing all external forces), the reaction forces are 0.5 kN up. The table details all of members with the orignal axial loads as well as the virtual load. 

![original deflection]({{ "/assets/images/original-deflection.png" | relative_url }})
*Figure 6: Unit-load method to compute preliminary truss deflection*

A cross sectional area of 58.02 mm^2 for all members results in a deflection of 53.278 mm, over twice the allowable deflection. 