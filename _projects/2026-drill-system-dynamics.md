---
layout: project
title: "System Dynamics of a Ryobi Drill"
date: 2026-12-07
image: /assets/images/drill.jpg
permalink: /projects/drill-system-dynamics/
description: "Disassembly, open-loop modeling, and dynamic analysis of a corded drill for MAE 3260."
---

**Course:** MAE 3260 – System Dynamics, Cornell University  
**Semester:** Fall 2026  
**Team:** Jonathan Wan, Olivia Mei, and Skyler Walcoff

## Project Overview

For our final System Dynamics group project, we disassembled and analyzed a Ryobi D45CK corded drill to understand how its electrical and mechanical components work together. We selected the drill because it is a tool we frequently use on engineering project teams and wanted to better understand how its control inputs affect the output speed and torque.

<figure style="margin: 1.5rem auto; max-width: 100%;">
  <div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 12px;">
    <div style="flex: 1 1 200px; max-width: 270px; min-width: 0; text-align: center;">
      <img src="{{ '/assets/images/drill.jpg' | relative_url }}" alt="Ryobi drill before disassembly" style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
    </div>
    <div style="flex: 1 1 200px; max-width: 270px; min-width: 0; text-align: center;">
      <img src="{{ '/assets/images/disassembled.jpg' | relative_url }}" alt="Drill with its housing removed" style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
    </div>
  </div>
  <figcaption style="text-align: center; font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">The drill before (left) and after (right) removal of the outer housing.</figcaption>
</figure>

## My Contribution

My primary responsibility was developing the system block diagram and mathematical model. I identified the inputs, disturbance, and output, derived the governing rotational equation, and used it to determine the transfer functions and steady-state behavior of the drill.

## Experimental Characterization

Our team disassembled and reassembled the drill to examine the universal motor, trigger switch, planetary gearbox, and adjustable slip clutch. We used slow-motion video of a marked bit to estimate the chuck speed and determined a gear reduction ratio of approximately 28.4:1. Our measured output speed was 125 RPM, corresponding to an estimated motor speed of 3,550 RPM.

The operator's manual lists a no-load speed range of 0–1,000 RPM. The difference between this specification and our measured speed highlights the need to verify the video timing and test conditions before using the measurement to calibrate the model.

## Open-Loop System Model

The drill has three user-controlled inputs:

- **Trigger displacement:** Controls the magnitude of the motor command.
- **Forward/reverse selection:** Determines the direction of rotation.
- **Clutch torque setting:** Determines the maximum torque transmitted through the clutch.

External resistance from drilling or fastening is represented by a disturbance torque. The output is the angular velocity of the chuck. The drill is modeled as an open-loop system because it does not actively measure chuck speed and adjust its motor command to maintain a reference speed.

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/block-diagram.png' | relative_url }}" alt="Open-loop drill system block diagram" style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Open-loop block diagram showing the control inputs, disturbance torque, and output angular velocity.</figcaption>
</figure>

### Governing Equations

I approximated the controller, motor, and gearbox as a single torque-producing subsystem. The clutch is modeled as a signed torque saturation, and the chuck is represented using equivalent rotational inertia and viscous damping.

**Motor/Gearbox Torque**

τ<sub>m</sub>(t) = ηNK<sub>m</sub>Sx(t)

**Clutch Torque**

τ<sub>c</sub>(t) = S min(ηNK<sub>m</sub>x(t), τ<sub>max</sub>)

**Rotational Dynamics**

J(dω/dt) = τ<sub>c</sub> − τ<sub>d</sub> − bω

Where:

- x(t): Normalized trigger displacement
- S: Forward/reverse direction (+1 or −1)
- τ<sub>max</sub>: Clutch torque limit
- N: Gear reduction ratio
- η: Gearbox efficiency
- K<sub>m</sub>: Effective motor torque gain
- J: Equivalent rotational inertia
- b: Rotational damping coefficient
- τ<sub>d</sub>: Disturbance torque
- ω: Output angular velocity

### Transfer Functions

For a fixed direction, an engaged unsaturated clutch, and zero initial conditions, the simplified model becomes linear. I applied the Laplace transform to determine the response to trigger displacement and disturbance torque separately.

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 16px; margin: 1.5rem auto; max-width: 100%;">
  <figure style="flex: 1 1 200px; max-width: 270px; min-width: 0; margin: 0; text-align: center;">
    <img src="{{ '/assets/images/trigger-transfer-function.png' | relative_url }}" alt="Trigger-to-speed transfer function" style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
    <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.5rem;">Trigger-to-speed transfer function.</figcaption>
  </figure>
  <figure style="flex: 1 1 200px; max-width: 270px; min-width: 0; margin: 0; text-align: center;">
    <img src="{{ '/assets/images/disturbance-transfer-function.png' | relative_url }}" alt="Disturbance-to-speed transfer function" style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
    <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.5rem;">Disturbance-to-speed transfer function.</figcaption>
  </figure>
</div>

Both transfer functions share the pole `s = −b/J` and mechanical time constant `J/b`. The negative disturbance gain explains how an opposing load reduces the chuck speed. The model predicts a stable first-order mechanical response for positive inertia and damping; electrical dynamics are neglected in this approximation.

### Steady-State Response

Setting angular acceleration equal to zero gives the steady-state speed for constant inputs and an unsaturated clutch.

<figure style="margin: 1.5rem auto; max-width: 440px; text-align: center;">
  <img src="{{ '/assets/images/steady-state.png' | relative_url }}" alt="Steady-state angular velocity equation" style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Steady-state angular velocity.</figcaption>
</figure>

The result shows how trigger displacement and disturbance torque influence the final speed. An increased opposing load reduces the speed, while the clutch limits the torque available to overcome that load. Once the clutch slips, the linear transfer function is no longer applicable.

## Group Results

Our group also investigated direction reversal and the adjustable clutch using simulations. The clutch was represented as a mechanical saturation nonlinearity, rather than an active feedback loop. The more detailed electromechanical model was linearized to examine its poles and stability at different loading conditions.

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/clutch-simulation.png' | relative_url }}" alt="Simulated torque and speed at different clutch settings" style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Team simulation comparing the effects of different clutch settings and drill mode.</figcaption>
</figure>

## Key Takeaways

- Translated a physical electromechanical system into a block diagram and a governing differential equation.
- Derived transfer functions and identified the relationship between inertia, damping, and the mechanical time constant.
- Used steady-state analysis to explain the effects of user inputs and external disturbances.
- Recognized the limitations of a linear model when the mechanical clutch saturates.

This project helped me connect concepts from System Dynamics to a familiar mechanical tool and better understand the importance of modeling assumptions and experimental validation.

## Reference

Ryobi Technologies, Inc., *3/8 in. Drill-Driver D45CK Operator’s Manual*, manual no. 983000-473, Mar. 2004. [Operator's manual](https://manualzilla.com/doc/7433444/ryobi-d45ck-operator-s-manual).
