---
layout: project
title: Small Wind Turbine Blade Design
description: Aerodynamic design, computational modeling, and experimental validation of a small-scale wind turbine blade to maximize power generation.
technologies: [Aerodynamics, Fluid Mechanics, MATLAB, CAD Modeling, Structural Analysis, 3D Printing, Wind Tunnel Testing, LabVIEW, Data Analysis]
image: /assets/images/wind_turbine_blade.png
---

## Project Overview

As part of MAE 4272: Fluids and Heat Transfer Laboratory at Cornell University, our team designed and tested a small-scale wind turbine blade to maximize power generation and outperform an existing benchmark, Blade 7. The design required balancing aerodynamic performance, structural integrity, geometric constraints, and manufacturing limitations associated with resin 3D printing.

## Design Process

Our team evaluated several airfoil profiles based on their lift-to-drag characteristics and selected the HAM-STD HS1-708 cambered airfoil. To maximize lift generation, we designed an untapered blade with the largest allowable planform area and incorporated a spanwise twist to maintain a target angle of attack of 6°. We developed a MATLAB model to estimate aerodynamic forces, torque, and bending stress before translating our design into a CAD model for manufacturing.

![Final CAD Model]({{ "/assets/images/blade_cad.png" | relative_url }}){: style="width:100%;"} <br>
<p><em>Figure 1. Final wind turbine blade CAD model showing the untapered geometry and spanwise twist</em></p> <br>

## Experimental Testing and Results

We conducted wind tunnel testing at three wind speeds, using LabVIEW to collect wind velocity, rotational speed, torque, and power data. Our blade generated approximately 1.2 W at 4 m/s and reached the experimental power limit of 2 W at 5 m/s. Compared with the benchmark's maximum output of 0.38 W at 4.6 m/s, our design generated approximately 216% more power despite operating at a lower wind speed. However, testing also revealed limited performance at low wind speeds.

![Experimental Power Curves]({{ "/assets/images/blade_power_curves.png" | relative_url }}){: style="width:100%;"} <br>
<p><em>Figure 2. Experimental power output as a function of rotational speed at various wind speeds compared with Blade 7</em></p> <br>

## Personal Contribution and Engineering Takeaways

Throughout this project, I collaborated with my team on design development, engineering analysis, and experimental evaluation. One of the most valuable lessons came from an unexpected fracture at the blade root during assembly. Although the blade was successfully repaired and remained intact throughout testing, the failure reinforced the importance of accounting for stress concentrations and structural loads throughout a component's entire lifecycle, including manufacturing, assembly, and operation.
<br>

Below is our final report:

<br>
<embed src="{{ '/assets/MAE 4272 Final Report.pdf' | relative_url }}" type="application/pdf" width="100%" height="600px" />
<br>

## Team Members

Carmen Lin, Lindsey McBride, Alexa Rosano, Yuxin Wang
<br>

## Project Details

**Course:** MAE 4272, Fall 2026  
**Institution:** Cornell University  
**Tools:** MATLAB, CAD Modeling, Airfoil Tools, LabVIEW, 3D Printing  
**Systems Used:** Wind Tunnel, Pitot Tube, Torque Measurement System, Data Acquisition System  
**Deliverables:** Optimized Wind Turbine Blade, Experimental Performance Analysis, and Final Technical Report  