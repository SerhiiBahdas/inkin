# Arm Joint Kinematics Reconstruction Pipeline

**Status:** *Proof of Concept / Alpha*

## Overview
This project investigates the feasibility of reconstructing **joint angle motion** (Inverse Kinematics) solely from **endpoint trajectories** recorded from a human arm.

The pipeline uses **computer vision (MediaPipe)** as a convenient **proxy** to generate a 3D endpoint dataset from a video. This dataset is then "regressed" onto a constrained **4-DOF physical arm model** simulated in **MuJoCo**.

The core objective is to demonstrate that a physics-based simulation can successfully **infer** the internal joint angles (shoulder rotation and elbow flexion) using **only** the trajectory of the wrist endpoint.

### Visual Demonstration: Input vs. Reconstruction
*These visualizations are for motion comparison; synchronization issues noted below are present.*

| Input Video (Endpoint Trajectories) | Reconstructed Motion (Inferred Joint Angles) |
| :---: | :---: |
| <img src="input_demo.gif" width="100%"> | <img src="arm_motion_sync.gif" width="100%"> |

## Pipeline Architecture

The simulation pipeline consists of three main stages:

1.  **Motion Capture (Trajectory Generation):**
    * **Input:** Raw video footage (e.g., `IMG_596...`).
    * **Tooling:** [MediaPipe Pose](https://developers.google.com/mediapipe/solutions/vision/pose) is used for **rapid 3D coordinate estimation**—serving as a **shortcut for high-fidelity motion tracking data**.
    * **Data:** Extracts 3D coordinates for the **`RIGHT_WRIST`** (the target endpoint) and the **`RIGHT_SHOULDER`** (necessary to establish the coordinate system's origin).
    * **Output:** A time-series DataFrame of the wrist trajectory, expressed relative to the shoulder.

2.  **Physical Simulation Setup:**
    * **Engine:** [MuJoCo](https://mujoco.org/) (Multi-Joint dynamics with Contact).
    * **Model:** A simplified **4-DOF** arm model: 3 DoF for the shoulder and 1 DoF for the elbow.
    * **Constraints:** The model enforces physical limits, ensuring the reconstructed poses are biomechanically possible.

3.  **Kinematic Reconstruction (The Inverse Problem):**
    * The system uses an optimization approach to solve the Inverse Kinematics (IK) problem.
    * **Target:** The solver minimizes the error *only* between the simulated hand endpoint and the recorded hand trajectory.
    * **Inference:** The 4-DOF joint angles are determined based on the physical model's calculated effort to match the hand's motion. MuJoCo's solver handles this **redundant problem** efficiently.

## Outcomes and Feasibility

* **Feasibility Confirmed:** This repository successfully demonstrates that reconstructing the internal joint motion of a 4-DOF system is possible using only the trajectory of the main endpoint (the wrist), provided a reference (shoulder) is available.
* **Rapid Prototyping:** Using MediaPipe provides a fast, accessible method to generate the necessary endpoint trajectory data, validating the core IK reconstruction logic without relying on external motion capture systems.

## Limitations

This codebase is currently a **rough draft** intended to prove feasibility quickly. Users should be aware of the following significant limitations:

### 1. Time Synchronization & Visual Placement
* **The Problem:** The video frame rate and the MuJoCo physics timestep are not synchronized precisely, leading to visible temporal errors in the comparison.
* **Current State:** The side-by-side video placement is used for a general visual comparison of motion paths, **not** a frame-accurate evaluation.
* **Future Work:** A robust interpolation and time-matching filter is required to achieve accurate synchronization.

### 2. Data Source Proxy
* **The Problem:** The endpoint trajectories are derived from computer vision (MediaPipe) and contain inherent noise and occasional landmark drift.
* **Impact:** While successful in demonstrating feasibility, the ultimate accuracy of the reconstructed joint angles is limited by the quality of the input data.

### 3. Resampling Pipeline
* **Status:** The current script performs basic frame matching but lacks a sophisticated resampling filter to properly condition the input data for the physics solver, potentially introducing noise in the calculated joint velocities and accelerations.

## Installation

### Prerequisites
* Python 3.8+
* Jupyter Notebook