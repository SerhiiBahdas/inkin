# Arm Joint Kinematics Reconstruction Pipeline

**Status:** *Proof of Concept / Alpha*

## Overview
This repository implements a standard **Inverse Kinematics (IK)** pipeline to calculate arm joint angles from motion trajectories.

The objective is to take a Cartesian path in 3D space (wrist trajectory) and a reference frame (shoulder position) and use a constrained physical model to solve for the joint configurations required to achieve that motion.

## Pipeline Architecture

The workflow converts raw video input into simulation data through three steps:

### 1. Trajectory Extraction (Data Utility)
* **Goal:** Obtain 3D coordinates for the **Wrist (Target)** and **Shoulder (Reference Frame)**.
* **Method:** This implementation uses **MediaPipe Pose** as a shortcut to extract these coordinates from standard 2D video.
    * *Note: While this project uses Computer Vision for convenience to generate the dataset, the IK pipeline is agnostic and accepts any high-fidelity coordinate data (e.g., MoCap).*

### 2. Physical Simulation (MuJoCo)
* **Model:** A 4-DOF arm model consisting of:
    * **Shoulder:** 3 DOF (Ball joint equivalent).
    * **Elbow:** 1 DOF (Hinge joint).
* **Constraint Solver:** The MuJoCo physics engine handles the IK calculations. This ensures the resolved joint angles respect mechanical limits (preventing the arm from bending backwards or entering self-collision).

## Visual Demonstration

**1. Input Data (Visualized)**
<br>
*The pipeline extracts the wrist position relative to the shoulder from the source video.*
<br>
<img src="input_demo.gif" width="400">

<br>

**2. Output Reconstruction (Simulation)**
<br>
*The MuJoCo model solves the joint angles required to follow that trajectory.*
<br>
<img src="arm_motion_sync.gif" width="400">

## Implementation Details

* **Reference Frame:** The system does not rely solely on the endpoint. It calculates the vector between the `RIGHT_SHOULDER` and `RIGHT_WRIST` to isolate arm motion from general body sway or camera movement.
* **Redundancy Resolution:** The human arm is kinematically redundant (7+ DOF). This pipeline maps the motion onto a simplified 4-DOF chain, utilizing the physics engine to resolve the redundancy through damping and joint limits.

## Known Limitations

* **Time Synchronization:** The input video and the simulation output are displayed separately because they are not perfectly time-synced. The simulation runs on a fixed physics timestep (1kHz), while the video frame rate varies.
* **Resampling:** The current trajectory injection lacks a sophisticated resampling filter. This can lead to noise in the velocity derivatives if the input data (from MediaPipe) is jittery.

## Installation

### Prerequisites
* Python 3.8+
* Jupyter Notebook / Google Colab
* `mujoco`
* `mediapipe`
* `opencv-python`