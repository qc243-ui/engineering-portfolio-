---
layout: project
title: Drone-Mounted ChipSat Deployer
order: 2.5
image: /assets/images/drone-deployer-cad.png
summary: Designed a servo-released deployer for simpler, lower-cost ChipSat drop tests from a drone.
context: Cornell Space Systems Design Studio, Fall 2026
role: Mechanical design and test support
tools: Autodesk Fusion, mechanism design, servo actuation, drop testing
---

## Overview

I designed a deployer that carries a ChipSat under a drone and releases it in the air. It gives the team a simpler and less costly way to run ChipSat drop tests.

<img src="{{ '/assets/images/drone-deployer-cad.png' | relative_url }}"
     alt="CAD model of the drone deployer: a dark housing holding a green ChipSat board above a hinged door, with a blue micro servo at one end"
     style="width:100%; border-radius:12px; margin-top:15px;">

<p style="text-align:center; font-style:italic;">
CAD assembly in Autodesk Fusion, with the ChipSat loaded.
</p>

## How it works

- The ChipSat sits inside the housing, above a hinged door.
- A micro servo at the opposite end from the hinge holds the door closed.
- When the servo turns, the door opens and the ChipSat drops out.

## Testing

The team ran three drone drop tests and a range test in Fall 2026. The third drop test verified GPS and the ChipSat's switch from in-flight to ground transmission.

## Next steps

- Run more drop tests to confirm that GPS and transmission switching are repeatable
- Check the predicted flight time and hover current against measured values
