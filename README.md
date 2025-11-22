# Arm Joint Kinematics Reconstruction Pipeline

**Status:** *Proof of Concept / Alpha*

## Overview
This project investigates the feasibility of reconstructing **joint angle motion** (Inverse Kinematics) solely from **endpoint trajectories** recorded from a human arm.

The pipeline takes raw video input of hand/arm motion (here, extraction of 3D endpoint positions using computer vision is used to generate an endpoint dataset), and "regresses" these trajectories onto a constrained 4-DOF physical model (simulated in MuJoCo).

### Visual Demo
<div align="center">
  <table>
    <tr>
      <td align="center"><b>Input Video (Endpoint)</b></td>
      <td align="center"><b>Reconstructed Motion (Simulation)</b></td>
    </tr>
    <tr>
      <td align="center"><img src="input_demo.gif" width="100%"></td>
      <td align="center"><img src="arm_motion_sync.gif" width="100%"></td>
    </tr>
  </table>
</div>

## Pipeline Architecture

The simulation pipeline consists of three main stages:

1.  **Motion Capture (Endpoint Extraction):**
    * **Input:** Raw video footage (e.g., `IMG_596...`).
    * **Tooling:** [MediaPipe Pose](https://developers.google.com/mediapipe/solutions/vision/pose) is used to detect anatomical landmarks frame-by-frame.
    * **Data:** Extracts 3D coordinates for the `RIGHT_SHOULDER` (reference for coordinate system) and `RIGHT_WRIST`.
    * **Output:** A time-series DataFrame of endpoint trajectory.

2.  **Physical Simulation Setup:**
    * **Engine:** [MuJoCo](https://mujoco.org/) (Multi-Joint dynamics with Contact).
    * **Model:**
        * **Shoulder:** 3 DoF (Ball joint equivalent).
        * **Elbow:** 1 DoF (Hinge joint).
    * **Constraints:** The model enforces physical limits to ensure reconstructed poses are biomechanically plausible.

3.  **Kinematic Reconstruction (Regression):**
    * The system uses an optimization approach to solving the Inverse Kinematics (IK) problem.
    * It minimizes the error between the *observed* endpoint (from video) and the *simulated* endpoint (from the MuJoCo model) to solve for the necessary joint angles.

## Outcomes

* **Feasibility Confirmed:** The results clearly demonstrate that a 4-DOF kinematic chain can be accurately reconstructed using only sparse endpoint data (spatial motion of the wrist[endpoint]) and a reference (spatial location of the shoulder joint).
* **Physics-Informed Solves:** Unlike pure geometric IK, using a MuJoCo simulation ensures that the resulting joint angles respect the kinematic constraints of the arm model.

## Limitations

This codebase is currently a **rough draft** intended to prove feasibility. Users should be aware of the following significant limitations:

### 1. Time Synchronization & Frame Rate Matching
* **The Problem:** The video records at a variable or specific frame rate (e.g., ~30 or 60 fps), while the simulation typically runs at a fixed, higher physics timestep.
* **Current State:** The alignment between video timestamps and simulation time is currently approximate.
* **Impact:** This results in "jitter" or drift in the reconstructed motion, as the solver may try to match a pose to a slightly incorrect time moment.

### 2. Resampling Pipeline
* **The Problem:** Direct mapping of video frames to simulation steps is insufficient.
* **Status:** The current script performs basic matching but lacks a sophisticated resampling filter, leading to potential noise in the velocity/acceleration derivatives.

## Installation

### Prerequisites
* Python 3.8+
* Jupyter Notebook