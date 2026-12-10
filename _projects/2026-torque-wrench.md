---
layout: project
title: "Torque Wrench Design"
description: "MAE 3270 | Materials selection, beam calculations, and finite element analysis"
technologies: [MATLAB, ANSYS Mechanical, Ansys Granta]
image: /assets/images/torque-wrench/cad-cover.png
imagealt: "Isometric CAD model of the beam-style torque wrench"
permalink: /projects/torque-wrench/
---

**Cornell University · MAE 3270 · Fall 2026**

**Jonathan Wan**

**Jason Yang**

## 5.1 The baseline design

### 5.1.1 Results

**1. Hand calculations**

The baseline uses M42 steel with a load arm L = 16.00 in, a 0.45 in bending width h, a 0.50 in out-of-plane thickness b, and Young’s modulus E = 32.0 × 10⁶ psi. At 600 in-lbf, the transverse force is F = T/L = 37.5 lbf.

Using I = bh³/12 = 0.003797 in⁴ and c = h/2 = 0.225 in, the maximum nominal bending stress is Tc/I = 35.56 ksi. The load-point deflection is FL³/(3EI) = 0.421 in.

**2. Finite element results**

The ANSYS baseline plot gives a maximum principal stress of 258.59 MPa (37.51 ksi). It occurs near the drive-to-handle transition.

**Baseline FEM load-point deflection:** Pending.

<!-- Add the original model’s lateral deformation at the load application point in inches, then complete the displacement comparison below. -->

### 5.1.2 Questions

**1. How do the maximum normal stresses compare?**

The FEM peak is 1.95 ksi higher than the nominal beam result, an increase of 5.5%. The beam calculation assumes a constant rectangular section, while the FEM model includes the three-dimensional transition near the drive where the peak occurs. The local change in cross section and the nearby restraint can account for the higher stress.

**2. How do the displacements compare?**

The beam model predicts 0.421 in in the load direction. Once the baseline FEM displacement is available, calculate the percent difference as 100 × (δFEM − 0.4214 in)/(0.4214 in). The beam model idealizes the arm as a uniform cantilever. The modeled head stiffness and the exact locations of the clamp and applied load can affect the displacement comparison.

## 5.2 Improved design

### 5.2.1 Results

**1. Dimensioned CAD model**

The revised design increases the load arm from 16 to 25 in while keeping the 0.45 × 0.50 in rectangular handle section. The drawing shows a nominal 3/8 in square drive (0.38 in rounded), four 0.10 in corner radii, a 0.38 in head radius, a 0.50 in in-plane transition radius, a 0.30 in drive-base fillet radius, and a 1.20 in overall head height.

<figure style="margin: 1.5rem auto; max-width: 540px; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench/dimensioned-cad.png' | relative_url }}" alt="Dimensioned top and side views of the torque wrench" style="display: block; width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="margin-top: 0.5rem; font-style: italic;">Figure 1. Dimensioned top and side views of the improved wrench. Dimensions are in inches.</figcaption>
</figure>

**2. Material and mechanical properties**

The improved design uses AISI 4340 steel tempered at 540 °C. The project MATLAB inputs give E = 30.9 × 10⁶ psi, ν = 0.29, yield strength = 140 ksi, plane-strain fracture toughness KIC = 33.7 ksi√in, and fatigue strength = 75 ksi at 100,000 fully reversed cycles (R = −1). The density used is 0.285 lb/in³. The archived ANSYS model uses the same modulus and ν = 0.295.

**3. Loading and boundary conditions**

The ANSYS model applies a 24.0 lbf transverse force in the global Z direction, distributed across the end face at X = 25.00 in. That load represents 600 in-lbf about the drive. The model fixes the upper 0.40 in of the drive and uses 3,376 quadratic tetrahedral solid elements.

<figure style="margin: 1.5rem auto; max-width: 760px; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench/loading-and-support.png' | relative_url }}" alt="Fixed drive and a lateral 24 lbf force at the end of the 25-inch handle" style="display: block; width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="margin-top: 0.5rem; font-style: italic;">Figure 2. Loading and fixed-support schematic at rated torque.</figcaption>
</figure>

**4. Maximum normal stress contour**

The maximum principal stress contour shows a peak tensile normal stress of 48.22 ksi near the handle-to-head transition. The longitudinal normal-stress result (global X) peaks at 47.89 ksi. At the handle probe near the transition (node 334), the longitudinal stress is 35.01 ksi, within 1.5% of the nominal beam prediction of 35.56 ksi.

<figure style="margin: 1.5rem auto; max-width: 700px; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench/maximum-principal-stress.png' | relative_url }}" alt="ANSYS maximum principal stress contour with a peak of 48,222 psi near the handle-to-head transition" style="display: block; width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="margin-top: 0.5rem; font-style: italic;">Figure 3. ANSYS maximum principal stress contour for the improved design, in psi.</figcaption>
</figure>

**5. FEM summary and design checks**

The FEM load-point deflection in the load direction is 1.1211 in, which exceeds the 1.00 in requirement and is 5.2% above the hand prediction of 1.0654 in. The FEM torque sensitivity is 1.1211 in ÷ 600 in-lbf = 0.001869 in/(in-lbf). The peak von Mises stress is 62.98 ksi near the drive base.

<figure style="margin: 1.5rem auto; max-width: 760px; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench/load-point-deflection.png' | relative_url }}" alt="ANSYS directional deformation contour with 1.1211 inches at the load point" style="display: block; width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="margin-top: 0.5rem; font-style: italic;">Figure 4. ANSYS directional deformation in the load direction, in inches.</figcaption>
</figure>

Yield — The hand safety factor is 3.94. Using the FEM von Mises peak, the safety factor is 140/62.98 = 2.22, above the required 2.00.

Crack growth — The hand safety factor is 2.39. With a 0.04 in crack and geometry factor Y = 1.12, the FEM peak tensile principal stress gives KI = 1.12 × 48.22 × √(π × 0.04) = 19.15 ksi√in and a safety factor of 33.7/19.15 = 1.76, below the required 2.00. This is a screening estimate for a crack oriented to open in the peak tensile stress field.

Fatigue — The nominal hand safety factor is 2.11. A conservative local screen using the peak von Mises stress as the equivalent alternating stress under fully reversed loading gives 75/62.98 = 1.19, below the required 1.50. The stress field at the drive base would need further evaluation to establish the fatigue margin.

The improved design meets the deflection and yield targets in the FEM assessment. The local fracture and fatigue checks show where further iteration is needed. The handle-to-head transition and drive-base fillet are candidates for reducing local stress while retaining the deflection of the long handle.

**6. Weight, material cost, and environmental factors**

The solid in improvedWrench7.stp has a volume of 5.894 in³, giving an estimated weight of 1.68 lb at 0.285 lb/in³. At $0.889/lb, the estimated raw material cost is $1.49 before stock waste, machining, and heat treatment. The straight-handle estimate in the MATLAB script is 1.60 lb and $1.43. The material record used in the script lists the steel as recyclable, its freshwater corrosion resistance as acceptable, and its machining speed as 42 surface ft/min.

### 5.2.2 Reflection

**1. What other factors would you consider before manufacturing and selling it?**

I would compare stock availability, machining time, and heat-treatment cost at the expected production volume. I would also look at coolant and coating waste, worker exposure during manufacturing, and whether the tool could be repaired or recycled. For the user, I would check grip comfort, rounded edges, scale readability, corrosion protection, and what happens if the wrench is overloaded.

**2. What would you need to learn to fully design, cost, and manufacture it?**

I would start by defining the intended users, required torque accuracy, duty cycle, and exposure to water or dirt. I would then need to learn how to specify drive and indicator tolerances, select a manufacturing and heat-treatment sequence, and build a cost estimate from stock, labor, tooling, and inspection. I would also plan calibration, proof-load, and fatigue tests for the finished wrench.

**3. Where would you find the knowledge and skills you need?**

I would review the CAD and drawings with machinists, toolmakers, and quality engineers, and ask material suppliers for property data for the actual heat-treated stock. I would consult applicable torque-tool standards and observe how a calibration lab tests an existing wrench. I would then build a prototype and measure its deflection and repeatability under known loads, using the results to revise the model.

**4. Why does lifelong learning matter, and how would you practice it?**

Mechanical design projects draw on specialties that one engineer cannot master all at once, and both manufacturing methods and analysis tools change over time. I would take on work outside my strongest areas, ask specialists to review unfamiliar decisions, and keep notes on assumptions that testing confirms or overturns. That would help me carry what I learn into the next design.

## Source material

- MAE 3270 · Last HW, Design Project · §§2–5
- Materials Final Project Images · CAD and ANSYS screenshots
- finalmaterials.m · Material inputs and analytical model
- Final Materials Portfolio Writeup · Reflection notes
