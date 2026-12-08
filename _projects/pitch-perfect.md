---
layout: default
title: Pitch Perfect — Boeing 737-800 Pitch Dynamics
permalink: /projects/pitch-perfect/
image: /assets/images/pitch-perfect-response.svg
---

# Pitch Perfect: Boeing 737-800 Pitch Dynamics and Feedback Control

**MAE 3260 — System Dynamics | Cornell University | Fall 2026**  
**My role:** Longitudinal dynamics modeling and validation

## Project Overview

Our group investigated how feedback control can improve the pitch response of a Boeing 737-800 near steady, level cruise. I developed the mathematical model that my teammates used for open-loop analysis and feedback controller design. The project connects aircraft flight dynamics with differential equations, state-space modeling, transfer functions, stability analysis, and feedback control.

## My Contribution

I derived the linearized longitudinal equations of motion using Newton's second law and first-order aerodynamic stability derivatives. I implemented the resulting four-state model in MATLAB, using elevator deflection as the input and pitch angle as the output. I also evaluated the model's stability, controllability, observability, and sensitivity to uncertain aerodynamic parameters.

### Flight condition and assumptions

| Parameter | Value |
|---|---:|
| Cruise altitude | 35,000 ft (10,668 m) |
| Mach number | 0.78 |
| Trim airspeed | 231.3 m/s |
| Aircraft mass | 66,361 kg |
| Pitch moment of inertia | 3,394,953 kg·m² |
| Wing reference area | 124.6 m² |
| Air density | 0.3796 kg/m³ |

I assumed small perturbations about trim, a rigid aircraft, flat Earth, constant thrust, stability axes, and decoupled lateral-directional dynamics. The tail-to-free-stream dynamic pressure ratio was assumed to be 1.0 because a sourced value was unavailable.

### Mathematical model

The states are **u** (forward velocity perturbation), **w** (vertical velocity perturbation), **q** (pitch rate), and **θ** (pitch angle). Positive elevator deflection, δe, corresponds to trailing-edge-down motion.

The governing linearized equations are:

<pre style="overflow-x:auto;white-space:pre;">du/dt = Xu u + Xw w − g θ
dw/dt = Zu u + Zw w + U₀ q + Zδ δe
dq/dt = (Mu + Mẇ Zu)u + (Mw + Mẇ Zw)w
        + (Mq + Mẇ U₀)q + (Mδ + Mẇ Zδ)δe
dθ/dt = q</pre>

The equations account for the pitching moment associated with delayed downwash at the horizontal tail. I also included a compressibility correction in the speed-dependent lift derivative at Mach 0.78.

I expressed the equations in state-space form, ẋ = Ax + Bδe and y = Cx + Dδe:

<pre style="overflow-x:auto;white-space:pre;">x = [u, w, q, θ]ᵀ

    [ Xu          Xw          0          −g ]
A = [ Zu          Zw          U₀          0 ]
    [ Mu+MẇZu     Mw+MẇZw     Mq+MẇU₀     0 ]
    [ 0           0           1           0 ]

B = [0, Zδ, Mδ+MẇZδ, 0]ᵀ
C = [0, 0, 0, 1]
D = 0</pre>

The MATLAB function `pitch_model.m` supplies the matrices to the team's open-loop and feedback analyses. The associated `run_pitch_model.m` script performs model checks and generates response plots.

### Elevator-to-pitch transfer function

<div style="overflow-x:auto;text-align:center;padding:1rem 0;">
<span style="display:inline-block;white-space:nowrap;">Θ(s)/Δe(s) = <span style="display:inline-flex;flex-direction:column;vertical-align:middle;text-align:center;"><span style="border-bottom:1px solid currentColor;padding:0.25rem;">−2.613s² − 0.8066s − 0.01479</span><span style="padding:0.25rem;">s⁴ + 0.9046s³ + 2.371s² + 0.01610s + 0.01412</span></span></span>
</div>

## Results and Validation

The model exhibited two characteristic longitudinal modes:

| Metric | Short period | Phugoid |
|---|---:|---:|
| Natural frequency (rad/s) | 1.537 | 0.0773 |
| Damping ratio | 0.293 | 0.029 |
| Oscillation period (s) | 4.28 | 81.3 |

All four eigenvalues are in the left half-plane, so the modeled aircraft is asymptotically stable. Both the controllability and observability matrices have rank four. An independent Python reconstruction reported agreement with the state-space A and B matrices to approximately 4 × 10⁻¹⁶. The short-period natural frequency also agrees within 4% with a published NASA 737 model at the same Mach number and altitude.

![Open-loop response to a positive one-degree elevator step]({{ '/assets/images/pitch-perfect-response.svg' | relative_url }})

*Figure 1. Full response and first 10 seconds, reconstructed from the rounded transfer-function coefficients in our final report. These plots are not the original MATLAB figure exports.*

A positive 1° elevator step causes an initial nose-down response followed by a slowly decaying phugoid oscillation. The predicted steady-state pitch change is approximately −1.048°. Although the system is stable, its weak phugoid damping leads to a prolonged oscillatory response.

## Group Outcome

My teammates used the model to analyze the open-loop dynamics and design a filtered PID pitch controller. In the group's simulations, the PID controller achieved a 10.9 s settling time, 14.0% overshoot, and zero steady-state error for a constant pitch command. It reduced the peak response to a sustained equivalent elevator disturbance by approximately 94.7% relative to open loop. These are results of the group controller analysis, rather than my individual controller design.

## Takeaways and Limitations

This project helped me understand how aerodynamic forces and moments translate into a dynamic model that can be used for controller design. It also showed that mathematical stability alone does not guarantee a desirable transient response.

The model is only valid near the selected trim condition. It omits actuator dynamics, thrust changes, and structural flexibility, and several aerodynamic coefficients remain insufficiently sourced. For example, changing the assumed tail efficiency from 1.0 to 0.8 reduces short-period damping from 0.293 to 0.258. The NASA reference model has substantially stronger phugoid damping (0.387 compared with 0.029). These differences highlight the importance of parameter validation. Pitch regulation alone does not guarantee altitude holding.

## References

1. R. C. Nelson, *Flight Stability and Automatic Control*, 2nd ed., McGraw-Hill, 1998.
2. Wolfram Research, “Boeing737800,” Aircraft library, Wolfram System Modeler.
3. I. Kaminer et al., NASA CR-4268, *Design of integrated pitch axis for autopilot/autothrottle and integrated lateral axis for autopilot/yaw damper for NASA TSRV airplane using integral LQG methodology*, 1990.
4. MAE 3260 team final report, *Pitch Perfect*, Cornell University, Fall 2026.
