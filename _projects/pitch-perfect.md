---
layout: project
title: "Pitch Perfect: Boeing 737-800 Pitch Dynamics"
order: 4
permalink: /projects/pitch-perfect/
image: /assets/images/pitch-perfect-response.svg
image_class: fit
summary: Derived a four-state flight dynamics model and compared it with published NASA data.
context: MAE 3260 System Dynamics, Cornell, Fall 2026
role: Longitudinal dynamics modeling and validation
tools: MATLAB, state-space modeling, control systems
---

## Project Overview

Our group investigated the longitudinal pitch dynamics of a Boeing 737-800 and how feedback control can improve aircraft stability, command following, and disturbance rejection.

Using a simplified linear model around a steady, level flight condition, we explored how elevator deflection affects aircraft pitch and how a feedback controller can improve the aircraft's dynamic response.

## My Contribution

I developed the mathematical model of the Boeing 737-800's longitudinal dynamics, which served as the foundation for my teammates' open-loop analysis and feedback controller design.

My responsibilities included:

- Deriving the linearized equations of motion.
- Determining aircraft parameters and aerodynamic stability derivatives.
- Developing a four-state state-space representation.
- Implementing the mathematical model in MATLAB.
- Evaluating system stability, controllability, and observability.
- Validating the model against published aircraft dynamics data.

## Flight Conditions and Aircraft Parameters

The aircraft was modeled during steady, level cruise at Mach 0.78 and an altitude of 35,000 ft.

| Parameter | Value |
|---|---:|
| Aircraft mass | 66,361 kg |
| Pitch moment of inertia | 3,394,953 kg·m² |
| Wing reference area | 124.6 m² |
| Wing mean chord | 3.96 m |
| Wingspan | 34.32 m |
| Horizontal tail area | 32.78 m² |
| Horizontal tail moment arm | 16.22 m |
| Cruise altitude | 10,668 m |
| Mach number | 0.78 |
| Trim airspeed | 231.3 m/s |
| Air density | 0.3796 kg/m³ |

The model assumes a rigid aircraft, flat Earth, constant thrust, small perturbations about steady flight, and decoupled longitudinal and lateral-directional dynamics.

## Mathematical Modeling

I applied Newton's second law to the longitudinal forces and pitching moment acting on the aircraft. The aerodynamic terms were linearized using first-order Taylor series expansions around the trim condition.

The four state variables are:

- **u:** Forward velocity perturbation
- **w:** Vertical velocity perturbation
- **q:** Pitch rate
- **θ:** Pitch angle perturbation

The system input is elevator deflection, δe, and the output is pitch angle, θ.

### Governing Equations

<pre style="overflow-x:auto;">
du/dt = Xu·u + Xw·w − g·θ

dw/dt = Zu·u + Zw·w + U₀·q + Zδ·δe

dq/dt = (Mu + MẇZu)u
      + (Mw + MẇZw)w
      + (Mq + MẇU₀)q
      + (Mδ + MẇZδ)δe

dθ/dt = q
</pre>

The model accounts for the delayed downwash effect at the horizontal tail and includes a compressibility correction at Mach 0.78.

### State-Space Representation

The equations of motion were expressed in the standard state-space form:

<pre>
dx/dt = Ax + Bδe

y = Cx + Dδe
</pre>

where the state vector and matrices are:

<pre style="overflow-x:auto;">
x = [u, w, q, θ]ᵀ

    [ Xu        Xw        0         −g ]
A = [ Zu        Zw        U₀         0 ]
    [ Mu+MẇZu   Mw+MẇZw   Mq+MẇU₀    0 ]
    [ 0         0         1          0 ]

B = [0, Zδ, Mδ+MẇZδ, 0]ᵀ

C = [0, 0, 0, 1]

D = 0
</pre>

I implemented these matrices in MATLAB through a function called `pitch_model.m`, allowing my teammates to directly access the model for their respective analyses.

### Transfer Function

The resulting elevator-to-pitch transfer function is:

<div style="overflow-x:auto; text-align:center; padding:20px 0;">
  <span style="display:inline-block; white-space:nowrap;">
    θ(s)/δe(s) =
    <span style="display:inline-flex; flex-direction:column; vertical-align:middle; text-align:center;">
      <span style="border-bottom:1px solid currentColor; padding:5px;">
        −2.613s² − 0.8066s − 0.01479
      </span>
      <span style="padding:5px;">
        s⁴ + 0.9046s³ + 2.371s² + 0.01610s + 0.01412
      </span>
    </span>
  </span>
</div>

## Results and Validation

The model exhibited two characteristic longitudinal aircraft dynamic modes: the short-period mode and the phugoid mode.

| Performance Metric | Short Period | Phugoid |
|---|---:|---:|
| Natural frequency (rad/s) | 1.537 | 0.0773 |
| Damping ratio | 0.293 | 0.029 |
| Oscillation period (s) | 4.28 | 81.3 |

The short-period mode represents relatively fast oscillations in pitch and angle of attack, while the phugoid mode represents slower exchanges between aircraft speed and altitude.

All four eigenvalues lie in the left half of the complex plane, confirming that the modeled open-loop system is asymptotically stable. Both the controllability and observability matrices have full rank.

### Open-Loop Pitch Response

<img src="{{ '/assets/images/pitch-perfect-response.svg' | relative_url }}"
     alt="Boeing 737-800 open-loop pitch response"
     style="width:100%; border-radius:12px; margin-top:15px;">

<p style="text-align:center; font-style:italic;">
Open-loop pitch response to a positive 1-degree elevator step,
reconstructed from the transfer function in our final report.
</p>

A positive 1-degree elevator deflection produces an initial nose-down response, followed by a slowly decaying phugoid oscillation. The predicted steady-state pitch angle is approximately −1.048 degrees.

Although the aircraft model is stable, the lightly damped phugoid mode results in a prolonged oscillatory response, demonstrating the importance of feedback control.

### Model Validation

I compared the mathematical model against a published NASA Boeing 737 model at the same Mach number and altitude.

| Parameter | My Model | NASA Model |
|---|---:|---:|
| Short-period natural frequency (rad/s) | 1.537 | 1.601 |
| Short-period damping ratio | 0.293 | 0.443 |
| Phugoid period (s) | 81.3 | 70.2 |
| Phugoid damping ratio | 0.029 | 0.387 |

The short-period natural frequency differed by approximately 4%, providing support for the developed model. However, differences in aerodynamic damping highlight the limitations of estimated stability derivatives.

An independent Python reconstruction also reproduced the state-space matrices to within approximately 4 × 10⁻¹⁶.

## Group Project Results

Using my mathematical model, my teammates performed open-loop analysis and designed a filtered PID feedback controller.

The following table summarizes our group's simulated controller performance.

| Performance Metric | Open Loop | P Control | PID Control |
|---|---:|---:|---:|
| Final pitch angle (deg) | 1.000 | 0.677 | 1.000 |
| Settling time (s) | 2340.3 | 110.8 | 10.9 |
| Overshoot (%) | 398.2 | 82.3 | 14.0 |
| Peak disturbance (deg) | 5.221 | 0.617 | 0.275 |
| Final disturbance (deg) | 1.048 | 0.338 | 0.000 |

Settling time and overshoot are measured relative to each configuration's own final pitch value.

The PID controller significantly improved command tracking and disturbance rejection, reducing peak disturbance deviation by approximately 94.7% compared with the open-loop system.

## Limitations and Future Improvements

The developed model is limited to small perturbations around a single steady-flight condition.

Potential improvements include:

- Obtaining more accurate aircraft-specific aerodynamic stability derivatives.
- Incorporating elevator actuator dynamics and limitations.
- Modeling realistic atmospheric turbulence.
- Accounting for changes in thrust and flight conditions.
- Introducing an outer altitude feedback loop.

While pitch control improves aircraft attitude regulation, maintaining a constant pitch angle does not necessarily guarantee constant altitude.

## Key Takeaways

Through this project, I gained a better understanding of how aircraft aerodynamic forces and moments can be translated into mathematical models for feedback control.

I learned how to derive and implement a multi-state dynamic system, evaluate its stability, and validate its behavior against published engineering data.

One of my most important takeaways was that a mathematically stable system does not necessarily have a desirable dynamic response. Parameter accuracy, damping, and feedback control are all essential considerations in aircraft control system design.

## References

1. R. C. Nelson, *Flight Stability and Automatic Control*, 2nd ed., McGraw-Hill, 1998.

2. Wolfram Research, *Boeing737800*, Aircraft Library, Wolfram System Modeler.

3. I. Kaminer et al., *Design of Integrated Pitch Axis for Autopilot/Autothrottle and Integrated Lateral Axis for Autopilot/Yaw Damper for NASA TSRV Airplane Using Integral LQG Methodology*, NASA CR-4268, 1990.

4. MAE 3260 Group Final Report, *Pitch Perfect*, Cornell University, Fall 2026.
