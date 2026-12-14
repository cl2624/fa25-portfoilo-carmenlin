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

Our team selected the HAM-STD HS1-708 cambered airfoil for its favorable lift-to-drag characteristics and established application in propeller design. To maximize lift generation, we designed an untapered blade with the largest allowable planform area and incorporated a spanwise twist to maintain a target angle of attack of 6°. Although tapering offers structural and aerodynamic benefits in conventional wind turbines, we anticipated that these benefits would be less significant at our blade's small scale. We therefore prioritized maximizing the available surface area to increase lift and torque generation. We developed a MATLAB model to estimate aerodynamic forces, torque, and bending stress before translating our design into a CAD model for manufacturing.

![Final CAD Model]({{ "/assets/images/blade_cad.png" | relative_url }}){: style="width:100%;"} <br>
<p><em>Figure 1. Final wind turbine blade CAD model showing the untapered geometry and spanwise twist</em></p> <br>

![Manufactured Prototype]({{ "/assets/images/blade_prototype.heic" | relative_url }}){: style="width:100%;"} <br>
<p><em>Figure 2. Resin 3D-printed wind turbine blade prepared for experimental testing.</em></p> <br>

## Experimental Testing and Results

We conducted wind tunnel testing at three wind speeds, using LabVIEW to collect wind velocity, rotational speed, torque, and power data. Our blade generated approximately 1.2 W at 4 m/s and reached the experimental power limit of 2 W at 5 m/s. Compared with the benchmark's maximum output of 0.38 W at 4.6 m/s, our design generated approximately 216% more power despite operating at a lower wind speed. Limited performance at low wind speeds was expected, as our design prioritized higher operating speeds. Additionally, the experimental power curves differed from the benchmark's characteristic rounded shape. This difference may be attributed to the limited testing range and potential changes in blade alignment following a fracture and adhesive repair prior to testing.

![Experimental Power Curves]({{ "/assets/images/blade_power_curves.png" | relative_url }}){: style="width:100%;"} <br>
<p><em>Figure 2. Experimental power output as a function of rotational speed at various wind speeds compared with Blade 7</em></p> <br>

## Personal Contribution and Engineering Takeaways

Throughout this project, I collaborated with my team on design process, experimental design, and experimental result discussion. One of the most valuable lessons came from an unexpected fracture at the blade root during assembly. Although we successfully repaired the blade and experienced no further structural issues during testing, the failure highlighted a limitation in our initial structural analysis. A future design iteration would incorporate a larger root fillet to reduce stress concentrations and improve structural reliability. This experience reinforced the importance of considering the loads a component may experience throughout its entire lifecycle, including manufacturing, assembly, and operation.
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