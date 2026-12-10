---
layout: project
title: "Torque Wrench Design and Finite Element Analysis"
date: 2026-12-09
image: /assets/images/torque-wrench-cad.png
permalink: /projects/torque-wrench/
description: "Material selection, analytical stress calculations, and finite element analysis of a beam-style torque wrench for MAE 3270."
---

**Course:** MAE 3270, Cornell University  
**Semester:** Fall 2026  
**Author:** Jonathan Wan  
**Collaborators:** [If applicable]

## Project Overview

The objective of this project was to design a 3/8-inch drive beam-style torque wrench rated for 600 in-lbf while maximizing elastic deflection and satisfying strength, fracture, and fatigue requirements.

| Design requirement | Target |
|---|---:|
| Rated torque | 600 in-lbf |
| Load point deflection | ≥ 1 in |
| Strength safety factor | ≥ 2.0 |
| Fracture safety factor | ≥ 2.0 |
| Fatigue stress safety factor | ≥ 1.5 |
| Fatigue life (fully reversed) | 100,000 cycles |
| Assumed crack depth | 0.04 in |

## 1. Baseline Design

### 1.1 Results

The baseline design uses M42 steel with a 16-inch load arm, 0.45-inch width, and 0.50-inch thickness.

#### Hand Calculations

```text
F = T/L
I = bh³/12
σ = 6T/(bh²)
δ = 4TL²/(Ebh³)
```

| Parameter | Hand Calculations | FEM |
|---|---:|---:|
| Maximum normal stress (psi) | 35,556 | [Insert] |
| Load point deflection (in) | 0.4214 | [Insert] |

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/torque-baseline-stress.png' | relative_url }}" alt="Baseline maximum principal stress distribution." style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Figure 1: Baseline maximum principal stress distribution.</figcaption>
</figure>

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/torque-baseline-deformation.png' | relative_url }}" alt="Baseline directional deformation." style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Figure 2: Baseline directional deformation.</figcaption>
</figure>

### 1.2 Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

[Insert comparison, including the localized stress concentration and longitudinal handle stress if measured.]

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

[Insert comparison.]

## 2. Improved Design

### 2.1 Results

#### CAD Model and Design Iterations

[Describe final geometry and changes made to improve deflection and reduce fillet stresses.]

| Dimension | Final value |
|---|---:|
| Load arm (in) | [Insert] |
| Handle width (in) | [Insert] |
| Handle thickness (in) | [Insert] |
| Fillet radius (in) | [Insert] |
| Square drive (in) | 0.375 |

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench-cad.png' | relative_url }}" alt="Dimensioned CAD model of the improved torque wrench." style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Figure 3: Dimensioned CAD model of the improved torque wrench.</figcaption>
</figure>

#### Material Selection

AISI 4340 alloy steel was selected as the candidate material for the improved design.

| Material property | Verified value |
|---|---:|
| Heat treatment | [Insert] |
| Young's modulus (psi) | [Insert] |
| Poisson's ratio | [Insert] |
| Yield strength (psi) | [Insert] |
| Fracture toughness (ksi√in) | [Insert] |
| Fatigue strength at 100,000 cycles, R = -1 (psi) | [Insert] |
| Density (lb/in³) | [Insert] |

#### Loading and Boundary Conditions

A lateral force of F = 600/L lbf was applied at the load point. [Confirm fixed support region and final force.]

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench-boundary.png' | relative_url }}" alt="Applied force and fixed support." style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Figure 4: Applied force and fixed support.</figcaption>
</figure>

#### Stress and Deformation Results

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench-principal.png' | relative_url }}" alt="Maximum principal stress distribution." style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Figure 5: Maximum principal stress distribution.</figcaption>
</figure>

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench-equivalent.png' | relative_url }}" alt="Equivalent von Mises stress distribution." style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Figure 6: Equivalent von Mises stress distribution.</figcaption>
</figure>

<figure style="margin: 1.5rem auto; max-width: 100%; text-align: center;">
  <img src="{{ '/assets/images/torque-wrench-deformation.png' | relative_url }}" alt="Directional deformation at the load point." style="display: block; width: 100%; max-width: 100%; height: auto; margin: 0 auto;">
  <figcaption style="font-style: italic; font-size: 0.9em; margin-top: 0.6rem;">Figure 7: Directional deformation at the load point.</figcaption>
</figure>

| Parameter | Hand Calculations | FEM |
|---|---:|---:|
| Maximum normal stress (psi) | [Insert] | 53,000 |
| Maximum equivalent stress (psi) | — | 70,000 |
| Load point deflection (in) | [Insert] | [Insert] |
| Handle longitudinal stress at probe (psi) | [Insert] | [Insert] |

#### Safety Factor Calculations

```text
Xo = Sy / σVM
XK = KIC / (1.12 σ1 √(πa))
XS = Sf / σa
Sensitivity = δ / T
```

| Criterion | Required | Calculated | Status |
|---|---:|---:|---|
| Yield safety factor | 2.0 | [Insert] | [Insert] |
| Fracture safety factor | 2.0 | [Insert] | [Insert] |
| Fatigue stress safety factor | 1.5 | [Insert] | [Insert] |
| Load point deflection (in) | 1.0 | [Insert] | [Insert] |

[Discuss mesh sensitivity, assumptions in the fracture and fatigue calculations, and any unmet requirements.]

#### Economic and Environmental Considerations

| Parameter | Result |
|---|---|
| Weight (lb) | [Insert] |
| Material price ($/lb) | [Insert] |
| Estimated material cost ($) | [Insert] |
| Recyclability | [Insert] |
| Machinability | [Insert] |
| Corrosion resistance | [Insert] |

### 2.2 Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

[Insert response.]

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

[Insert response.]

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

[Insert response.]

**4. Why is lifelong learning essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

[Insert response.]

## References

- MAE 3270, Fall 2026, Last HW Design Project.
- Ansys Granta: [Insert material record and heat treatment.]
