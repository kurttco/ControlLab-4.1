# ControlLab-4.1

# SO101 PID Tuning (MuJoCo) + Trajectory Export

This repository contains a MuJoCo simulation + joint-space torque PID controller for the SO101 arm.
It runs the required scenario:

1) start pose → zero pose  
2) hold  
3) return to start pose  
4) hold again  

Disturbances (sinus + noise + impulses) remain active during the entire run.

The code supports evaluating controller families:
- P
- PD
- PI
- PID

and sweeping multiple gain combinations per family.

---

## Folder Structure

- `model/`  
  Contains MuJoCo XML model files (e.g., `scene_urdf.xml`).

- `results/`  
  Auto-generated after running sweeps. Contains logs + plots.

- `run_mujoco_simulation.py`  
  Runs a single demo sequence with the PID loop (viewer optional).

- `run_pid_sweep.py`  
  Batch experiment runner: runs multiple gain combos and saves CSV logs + plots.

- `so101_control.py`  
  PID controller + perturbation generator + MuJoCo torque helpers.

- `so101_mujoco_pid_utils.py`  
  PID control loop functions (`move_to_pose_pid`, `hold_position_pid`).

- `so101_mujoco_utils2.py`  
  Model utilities and optional realtime Dash plotter.

- `so101_experiment_logger.py`  
  CSV + matplotlib logging utilities (auto-saves plots).

---

## Requirements

- Python >= 3.10  
- MuJoCo >= 3.1.0

Dependencies are listed in `pyproject.toml`:
- mujoco
- numpy
- scipy
- pandas
- matplotlib
- dash
- plotly

---

## Installation (no conda environment required)

From the repository root:

```bash
python -m pip install --user "mujoco>=3.1.0" numpy scipy pandas matplotlib dash plotly
