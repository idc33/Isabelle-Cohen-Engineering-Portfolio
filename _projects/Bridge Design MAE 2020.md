---
layout: project
title: Bridge Design 
description: Statics and Mechanics of Solids
featured: false   # change to true to always show this project on your home page
image: /assets/images/gorge-bridge.jpeg
imagealt: truss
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

On average, steel does not require as large of an area. If I am optimizing for material usage, I should select one of the steels. Upon further research on bridge materials, ASTM-A992 is a popular choice due to its strength and streamlined fabrication [1,2]. Based on tension, my design requires a minimum cross sectional area of 58.02 mm<sup>2</sup> when using the ASTM-A992 steel.

1. [American Steel & Aluminum: A709 Bridge Steel](https://americansteelandaluminum.com/resources/materials/a709-bridge-steel/){: style="text-decoration: underline;"}
2. [AISC Steel Bridge Design Handbook, Chapter 1](https://www.aisc.org/media/b2rltgbl/b901_sbdh_chapter1.pdf){: style="text-decoration: underline;"}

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

A cross sectional area of 58.02 mm<sup>2</sup> for all members results in a deflection of 53.278 mm, over twice the allowable deflection. 

After playing around with increasing the cross sectional area, I found that I need a minimum area of 125 mm<sup>2</sup>. 

# Buckling 
It is also necessary to check for buckling for the members in compression. First, I calculated the critical load P_cr for the members with the longest length AH (and LG) because a lower P_cr results in a lower FOS. AH has a two pinned ends, so L_eq = L. 

The moment of inertia is:

$$I = \frac{1}{12}bh^3 = \frac{1}{12}b^4 = \frac{1}{12}\left(\sqrt{58.02}\right)^4$$

$$P_{cr} = \frac{\pi^2 (7.72 \times 10^{10})\, I\, (0.001)^4}{\left(2\sqrt{2}\right)^2}$$

$$P_{cr} = 26.7 \text{ N}$$

This force gives a factor of safety that is much too small.

Given that the axial force on AH is 8.84 kN and the required factor of safety is 2:

$$P_{cr,\text{required}} = 2(8.84) = 17.68 \text{ kN}$$

Solving for the required moment of inertia:

$$17.68 \times 10^3 = \frac{\pi^2 (7.72 \times 10^{10})\, I}{\left(2\sqrt{2}\right)^2}$$

$$I = 185{,}633 \text{ mm}^4$$

From this moment of inertia, the side length would be 38.633 mm, and $A_{min} = 1{,}490 \text{ mm}^2$. This area far exceeds what the members in tension need. To save material, I experimented with changing the cross-section.

![new-cross-section]({{ "/assets/images/new-cross-section.png" | relative_url }})
*Figure 7: Updated cross-section: hollow square tube*

$$I = \frac{s_{out}^4 - s_{in}^4}{12} = \frac{50^4 - 44^4}{12}$$

$$I = 208{,}492 \text{ mm}^4$$

$$A = 50^2 - 44^2 = 564 \text{ mm}^2$$

By changing the cross-section, I increased the moment of inertia and decreased the required area.

$$P_{cr} = \frac{\pi^2 (7.72 \times 10^{10})(208{,}492 \times 10^{-12})}{\left(2\sqrt{2}\right)^2} = 19.9 \text{ kN}$$

This new design satisfies the factor of safety requirement:

$$\text{FOS} = \frac{19.9 \text{ kN}}{8.84 \text{ kN}} = 2.25$$

And based on my spreadsheet, the deflection is only 5.48 mm!

# Summary of New Design 
Description: Pratt truss made of ASTM-A992 steel with hollow square cross sections
![new-deflection]({{ "/assets/images/new-deflection.png" | relative_url }})
*Figure 7: Updated bridge design*

Total weight: 208.3 kg 

# Next Steps
1. Factor in the weight of the members themselves by adding half of it each of its joints and redoing the method of joints.
2. Continue to optimize the cross section.
4. Consider effects due to temperature change. 
5. Design the walkway part of the bridge.
6. Use FEA software to confirm calculations and visualize stress. 
7. Consider manufacturability and cost. 