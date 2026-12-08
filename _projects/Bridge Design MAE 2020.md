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

![Pratt Truss bridge]({{ site.baseurl }}/assets/images/black-diamond-bridge.png)
*Figure 1: Pratt Truss bridge across Ithaca's inlet ([source](https://www.erdmananthony.com/project/black-diamond-trail-bridge/))*

Below is my initial truss layout with horizontal and vertical members all measuring 2 m, meaning that the diagonals are sloped at 45 degrees.

![Initial truss layout]({{ site.baseurl }}/assets/images/original-truss-design.png)
*Figure 2: Initial truss layout*



The visual difference between the styles is the arrangement of the various vertical, horizontal, and diagonal members. The top and bottom chords control how the compression and tension are distributed. 



Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}

Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
