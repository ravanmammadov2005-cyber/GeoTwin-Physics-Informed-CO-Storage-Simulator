# GeoTwin — Physics-Informed CO₂ Storage Simulator

A compact Python project for exploring pressure propagation and CO₂ plume migration during geological carbon storage.

## Overview

GeoTwin combines a simplified reservoir-pressure diffusion model with a reduced-order CO₂ plume model. It visualizes how injection-related pressure changes spread through a reservoir and how an illustrative CO₂ plume may evolve over time.

The project is inspired by current research on physics-informed modeling and digital twins for geological CO₂ storage.

## Features

- 2D transient pressure simulation
- Illustrative CO₂ plume evolution
- Pressure and plume visualizations
- Configurable injection and reservoir parameters
- CSV export of pressure and plume indicators

## Model

Pressure is modeled using a simplified diffusion equation:

`∂p/∂t = D∇²p + q`

where `p` is pressure change, `D` is an assumed pressure-diffusion coefficient, and `q` represents the injection source.

The plume is represented by a simplified moving Gaussian distribution. It is a visualization proxy—not a multiphase-flow solution.

## Run

Install Python 3 and the required packages:

```bash
pip install numpy matplotlibGeoTwin is a Python-based project that simulates reservoir pressure changes and illustrates CO₂ plume migration during geological storage. It uses simplified physics-based models to visualize injection effects and explore reservoir behavior over time.