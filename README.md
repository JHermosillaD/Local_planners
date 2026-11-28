# Local Trajectory Planners for Differential-Drive Robots

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=flat-square&logo=jupyter&logoColor=white)

Self-contained Python implementations of **Model Predictive Path Integral (MPPI)** and **Dynamic Window Approach (DWA)** local trajectory planners for non-holonomic differential-drive mobile robots navigating 2D obstacle environments.

---

## Simulation Previews

| Model Predictive Path Integral (MPPI) | Dynamic Window Approach (DWA) |
| :---: | :---: |
| ![MPPI Differential Drive](media/mppi.gif) | ![DWA Differential Drive](media/dwa.gif) |

---

## Included Implementations

- **`mppi_differential_drive.ipynb` (`MPPIControllerForDifferentialDrive`):** Sampling-based receding-horizon trajectory optimization rolling out candidate velocity sequences and weighting rollouts for obstacle-free goal tracking.
- **`dwa_differential_drive.ipynb` (`DWAControllerForDifferentialDrive`):** Velocity-space search over dynamically reachable linear and angular speeds subject to robot kinematic limits and obstacle clearance.
- **`DifferentialDriveRobot` Simulation Environment:** Configurable wheel base, chassis footprint, linear/angular velocity bounds, circular obstacle layouts, and `Matplotlib` trajectory/rollout animation.

*(Algorithmic steps and mathematical formulations are documented directly inside each notebook.*

---

## Repository Structure

```text
Local_planners/
├── dwa_differential_drive.ipynb     # DWA controller, robot model & 2D simulation
├── mppi_differential_drive.ipynb    # MPPI controller, rollout sampling & 2D simulation
└── media/
    ├── dwa.gif                      # Animated DWA trajectory rollout
    └── mppi.gif                     # Animated MPPI trajectory rollout
```

---

Open either `mppi_differential_drive.ipynb` or `dwa_differential_drive.ipynb` and run all cells to execute the controller and generate the trajectory animation.
