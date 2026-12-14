---
layout: project
title: Fluids and Heat Transfer Laboratory Portfolio Project
description: Wind turbine blade design project
image: /assets/images/blade irl.png
---

## MAE4272 Wind Turbine Blade Design Project

#### Project overview

A wind turbine blade was designed to maximize the production of mechanical shaft power at a fixed angular velocity, not to exceed 2000-RPM in a prescribed wind environment. A minimum factor of safety of 1.5 is enforced. A modified SG6043 airfoil, with variable pitch and chord, was implemented across 20 radial stations along the blade span. The Blade element momentum (BEM) and quasi-static structural models guided the design to uphold the constraints of a 6-in span and 2-in downstream axial extent.

#### Design process

The selected cross sectional blade geometry was the cambered SG6043 airfoil to promote favorable lift-to-drag performance at smallscale turbine Reynolds numbers, Re = ρWc/µ, where W is relative velocity, c is local chord, and ρ and µ are air density and dynamic viscosity. Additional taper and pitch selection was investigated by maximizing the positive tangential force coefficient over 2◦–14◦ incidence. It also must have retained 95% of the local maximum lift-to-drag ratio.

![Free Body Diagram of Blade]({{ "/assets/images/fbd.png" | relative_url }}){: .inline-image-l}

The twist compensates for changes in inflow direction, while the taper reduces the outboard chord where relative velocity and torque moment arm increases. This balances useful loading with material mass and bending forces. 

A nominal 0.75 mm trailing-edge thickness for printing above the 0.635 mm minimum used in the geometry audit. This sacrifices exact agreement with the original polar geometry.

#### Testing summary

![power rpm graph]({{ "/assets/images/power rpm graph.png" | relative_url }}){: .inline-image-l}

![mechanical power comparison]({{ "/assets/images/mechanical power comparison.png" | relative_url }}){: .inline-image-l}

The blade was tested in a wind tunnel at 7, 8 and 9 Hz fan frequency. Three blades were mounted on a hub connected to a torque brake to measure the torque taken to fully stop the turbine, which through data processing gives the mechanical power output of the turbine at each frequency. Starting from 0 V, brake voltage was increased in 0.5 V increments, and reduced to 0.1 V increments near the peak-power and stopping regions to improve the sampling resolution and sweep profile. Each data point was recorded once rotational rate and power readings stabilized. The blade was evaluated on the power output generated. To obtain this metric, recorded torque was converted from oz-in to N·m using 0.00706155 N·m/(oz-in). Mechanical power was retained after cross-checking P = TΩ with Ω = 2πn/60 (n in RPM).

#### My contribution

I was in charge of the analysis of the modelled blade with the CAD model, in which we checked whether the blade fits within design and experimental constraints. I double-checked the geometric constraints of blade span and downstream axial extent for the CAD model, as well as calculated the maximum bending stress generated within the blades to make sure it is below the maximum bending stress of the material. Additionally, I checked whether the maximum predicted torque of the turbine blades would exceed the limit of the torque brake being used for our test experimental set up. We all set up the turbine blade in the wind tunnel to conduct the data measurements.

[MAE4272 Blade Design Final Report.pdf]({{ "/assets/MAE4272_Group143_Final_Report.pdf" | relative_url }})
