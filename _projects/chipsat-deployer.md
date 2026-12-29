---
layout: project
title: ChipSat Deployer for a Sounding Rocket
order: 2
image: /assets/images/chipsat-deployer-section.png
summary: Designed, built and tested a spring-loaded deployer, fixing weak springs and a slot that blocked ejection.
context: Cornell Space Systems Design Studio, Spring to Fall 2026
role: Mechanical design, integration and testing
tools: CAD, mechanism design, 3D printing, heat-set inserts, integration testing
---

## Overview

I designed a spring-loaded mechanism that pushes ChipSats out of the side of the DeSCENT rocket. It has to fit inside the rocket's body tube, hold each ChipSat in line, and release them reliably.

<img src="{{ '/assets/images/chipsat-deployer-section.png' | relative_url }}"
     alt="Cutaway CAD view of the cylindrical deployer, showing the ChipSat slots and spring holes, with the curved door panel removed"
     style="width:100%; border-radius:12px; margin-top:15px;">

<p style="text-align:center; font-style:italic;">
Cutaway of the five-slot design, with the door panel removed. Springs push the ChipSats along the slots and out through the door.
</p>

## Problems I found and fixed

| Problem | What I changed | Result |
|---|---|---|
| A hinged door raised reliability concerns | Replaced it with a sliding panel, tied to the body so it can't fall away | Simpler release |
| Two springs were too weak to deploy five ChipSats | Redesigned the pushboard to hold four compression springs | Much higher exit speed in testing |
| One slot kept its ChipSat from ejecting smoothly | Resized the slots and reprinted the deployer | ChipSats ejected successfully |
| The rocket's thermal tube orientation changed | Resized the body, going from five slots to four | Fits the new layout |

I chose compression springs over extension springs because they take up less space and are less likely to catch on the ChipSats.

## Building it

<div class="photo-row">
  <img src="{{ '/assets/images/chipsat-deployer-coupler.jpg' | relative_url }}" alt="Black 3D-printed coupler held above the white printed deployer, which has brass heat-set inserts in its top face">
  <img src="{{ '/assets/images/chipsat-deployer-assembly.jpg' | relative_url }}" alt="Printed deployer held in a clamp on a lab bench">
</div>

I 3D-printed the deployer and designed a coupler that bolts to its top and holds a U-bolt for connecting to the launch system. Before printing the coupler, I tested the heat-set inserts in a small test piece with the same hole size.

## Testing and status

- Checked the fit inside the AV bay and body tube
- Tested ejection with a single ChipSat after moving to four springs
- Built a two-slot version to simplify testing, and ejected ChipSats successfully with it

Next, the deployer needs to go back to four slots, be tested with every slot loaded, and then fly on a launch.

## Related work: CubeSat for a high-altitude balloon

Working in a 4-person team, I also:

- Assembled a functional CubeSat with solar panels, temperature sensors and an onboard camera
- Mounted it on a custom-fabricated frame for balloon flight
- Tested mechanical fit, sensor calibration, thermal performance and burn-wire timing
- Established a 0.03 V threshold for detecting the door state
