# Laminar Separation Under the Effects of Uncertainty Factors

**SD7003 Airfoil | Large Eddy Simulation | OpenFOAM**

## Overview

This work investigates the influence of freestream turbulence and surface roughness on laminar separation over an SD7003 airfoil at a Reynolds number of \(Re = 6 \times 10^4\).

The simulations were performed using wall-resolved Large Eddy Simulation (LES) in OpenFOAM. Smooth-wing cases at 4° and 6° angle of attack were used as reference configurations for the two investigations.

The study considers:

- The effect of freestream turbulence at 6° angle of attack.
- The effect of surface roughness at 4° angle of attack.

The objective was to examine how these disturbances affect the separation bubble, transition and reattachment process.

## Computational Setup

- Solver: OpenFOAM
- Approach: Wall-resolved LES
- Subgrid-scale model: WALE
- Airfoil: SD7003
- Reynolds number: \(6 \times 10^4\)
- Mesh size: Approximately 39.5 million cells

## Investigations

### Freestream Turbulence — 6° AoA

Two inflow conditions were considered:

| Case | Turbulence intensity | Length scale |
|---|---:|---:|
| 1 | 1.2% | 0.14c |
| 2 | 1.7% | 0.07c |

Synthetic turbulence was introduced through controlled volumetric forcing.

### Surface Roughness — 4° AoA

Three roughness configurations were considered:

| Case | Roughness height | Wavelength |
|---|---:|---:|
| 1 | \(h^+ = 1\) | \(0.05c\) |
| 2 | \(h^+ = 2\) | \(0.2c\) |
| 3 | \(h^+ = 4\) | \(0.2c\) |

The roughness was introduced through geometric deformation of the airfoil surface and the adjacent mesh.

## Main Observations

Both freestream turbulence and surface roughness advanced transition and shortened the laminar separation bubble compared with their respective smooth-wing reference cases.

The response to freestream turbulence varied between the two inflow conditions. In contrast, the three roughness configurations showed broadly similar transition and reattachment behaviour.

The results also showed that the influence of upstream disturbances becomes less pronounced downstream of reattachment.

## Repository Structure

- `methodology/` — Computational setup and numerical methods.
- `results/` — Baseline flow, freestream turbulence and surface roughness.
- `images/` — Selected simulation visualisations and plots.
- `publication/` — Related conference publication.

## Publication

**Laminar Separation on an Airfoil with Perturbation of Outer and Inner Boundary Conditions**

Eike Tangermann, Anuhya Jagadeesha and Markus Klein — ICAS 2026.

[Read the paper — ICAS 2026](https://www.icas.org/icas_archive/icas2026/data/preview/icas2026_0368.htm)
