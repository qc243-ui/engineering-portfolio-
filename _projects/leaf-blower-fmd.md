---
layout: project
title: Leaf Blower Fluid Mechanical Dissection
order: 6
image: /assets/images/leaf-blower-card.jpg
summary: Took apart an axial-flow blower and mapped how air moves through it.
context: MAE 3230 Fluid Mechanics, Cornell, Fall 2026
role: Scaled internal drawing and streamline analysis
tools: Fluid mechanics, technical drawing, teardown
---

## Overview

My group of five took apart a Toro PowerJet axial-flow leaf blower to find out how each part shapes the airflow and why it was designed that way. I drew the internal components and mapped the streamlines through them.

<img src="{{ '/assets/images/leaf-blower-streamlines.jpg' | relative_url }}"
     alt="Hand-drawn cross-section of the leaf blower with blue streamlines running left to right past the motor, impeller, stator vanes and tail cone, labeled with low pressure, acceleration, energy addition, high pressure and gradual area increase"
     style="width:100%; border-radius:12px; margin-top:15px;">

<p style="text-align:center; font-style:italic;">
My flow drawing. Air moves left to right. Dark red marks where I expect wakes or flow separation.
</p>

## Following the air

1. **Intake:** the spinning impeller creates low pressure upstream, which pulls air in.
2. **Motor:** the motor takes up space inside the housing, so the air speeds up to get around it.
3. **Impeller:** six blades add energy and raise the total pressure, but they also make the air swirl.
4. **Stator vanes:** fixed vanes straighten the swirl and recover some of that energy as static pressure.
5. **Tail cone:** the gradual taper helps keep the flow attached and shrinks the wake behind the motor.

## Inside the blower

<img src="{{ '/assets/images/leaf-blower-parts.jpg' | relative_url }}"
     alt="Labeled teardown photos showing the blower tube, housing, tail cone, motor, impeller and stator vanes"
     style="width:100%; border-radius:12px; margin-top:15px;">

<img src="{{ '/assets/images/leaf-blower-exploded.jpg' | relative_url }}"
     alt="Pencil sketch of the parts pulled apart along one axis: tail cone and stator housing, impeller, motor housing and motor"
     style="width:100%; border-radius:12px; margin-top:15px;">

<p style="text-align:center; font-style:italic;">
Exploded sketch: tail cone and stator housing, impeller, motor housing and motor.
</p>

## What the group found

| Quantity | Estimate |
|---|---:|
| Air speed at the nozzle | about 50 m/s |
| Total pressure rise across the fan | about 1.5 kPa |
| Impeller speed | 12,500 to 16,000 rpm |
| Reynolds number | 1.6 to 2.0 × 10⁵ (turbulent) |
| Mach number | 0.20 to 0.26 (treated as incompressible) |

On the Cordier diagram, the fan falls in the axial-flow range. That fits a leaf blower, which needs a lot of flow and little pressure.

## Team

Claire covered the main components and how the impeller adds energy. Karen and Peter did the pressure, velocity and fan-selection calculations. Eliza analyzed the Reynolds and Mach numbers.

## Project Videos

- [Video 1](https://drive.google.com/file/d/1_1OLMH7XixlQE87pZqDMGNEdS-4wU5cg/view?usp=drivesdk)
- [Video 2](https://drive.google.com/file/d/12ZIpbd7WsTpllFPPmAIYrw0sCwBX74kM/view?usp=drivesdk)
