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
"""
GeoTwin — Physics-Informed CO2 Storage Simulator

Educational prototype:
- 2D reservoir pressure diffusion
- Simplified CO2 plume visualization
- CSV export and plots

The model is illustrative and is not validated for field use.
"""

import csv
import numpy as np
import matplotlib.pyplot as plt

# Illustrative reservoir parameters
N = 81
YEARS = 20
REPORT_YEARS = [1, 5, 10, 15, 20]

PRESSURE_DIFFUSIVITY = 8.0  # grid_cells^2/year
SOURCE_STRENGTH = 0.025     # illustrative pressure source
PLUME_SPREAD = 2.0          # grid_cells/sqrt(year)
PLUME_SPEED = 0.35          # grid_cells/year
MAX_SATURATION = 0.65


def laplacian(field):
    """Calculate a 2D Laplacian with zero-flux boundaries."""
    padded = np.pad(field, 1, mode="edge")

    return (
        padded[1:-1, 2:]
        + padded[1:-1, :-2]
        + padded[2:, 1:-1]
        + padded[:-2, 1:-1]
        - 4 * field
    )


def simulate_pressure():
    """Simulate pressure propagation using a diffusion equation."""
    pressure = np.zeros((N, N))
    center = N // 2

    source = np.zeros_like(pressure)
    source[center, center] = SOURCE_STRENGTH

    dt = 0.20 / (4 * PRESSURE_DIFFUSIVITY)
    steps = int(YEARS / dt)

    snapshots = {}
    report_steps = {
        round(year / dt): year for year in REPORT_YEARS
    }

    for step in range(1, steps + 1):
        pressure += dt * (
            PRESSURE_DIFFUSIVITY * laplacian(pressure) + source
        )

        if step in report_steps:
            year = report_steps[step]
            snapshots[year] = pressure.copy()

    return snapshots


def simulate_plume(year):
    """Create a simplified Gaussian CO2 plume visualization."""
    x = np.arange(N)
    y = np.arange(N)
    X, Y = np.meshgrid(x, y)

    center = N // 2
    spread = max(1.0, PLUME_SPREAD * np.sqrt(year))
    plume_y = center + PLUME_SPEED * year

    distance_squared = (
        (X - center) ** 2 + (Y - plume_y) ** 2
    )

    saturation = MAX_SATURATION * np.exp(
        -distance_squared / (2 * spread ** 2)
    )

    return np.clip(saturation, 0, 1)


def main():
    pressure_snapshots = simulate_pressure()

    # Save time-series results
    with open("geotwin_results.csv", "w", newline="") as file:
        writer = csv.writer(file)
        writer.writerow([
            "year",
            "max_pressure_change_model_units",
            "max_illustrative_plume_saturation"
        ])

        for year in REPORT_YEARS:
            pressure = pressure_snapshots[year]
            plume = simulate_plume(year)

            writer.writerow([
                year,
                float(np.max(pressure)),
                float(np.max(plume))
            ])

    # Plot final pressure and plume maps
    final_pressure = pressure_snapshots[YEARS]
    final_plume = simulate_plume(YEARS)

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    pressure_plot = axes[0].imshow(
        final_pressure,
        origin="lower",
        cmap="inferno"
    )
    axes[0].set_title(f"Pressure Change — Year {YEARS}")
    axes[0].set_xlabel("Grid cell")
    axes[0].set_ylabel("Grid cell")
    fig.colorbar(pressure_plot, ax=axes[0])

    plume_plot = axes[1].imshow(
        final_plume,
        origin="lower",
        cmap="viridis",
        vmin=0,
        vmax=MAX_SATURATION
    )
    axes[1].set_title(f"Illustrative CO2 Plume — Year {YEARS}")
    axes[1].set_xlabel("Grid cell")
    axes[1].set_ylabel("Grid cell")
    fig.colorbar(plume_plot, ax=axes[1])

    plt.tight_layout()
    plt.savefig("geotwin_simulation.png", dpi=200)
    plt.show()

    print("Simulation completed.")
    print("Created: geotwin_results.csv")
    print("Created: geotwin_simulation.png")


if __name__ == "__main__":
    main()