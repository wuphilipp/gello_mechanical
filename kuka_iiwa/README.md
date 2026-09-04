# KUKA iiwa Kinematic Clone

This folder contains the mechanical design of a leader manipulator that replicates the kinematic structure of the **KUKA iiwa**. The clone is intended for manual robot control: the operator moves its links, and the measured actuator positions are used as target joint angles for the corresponding joints of the KUKA iiwa.

The design has seven revolute axes and a separate gripper actuator. The joint arrangement and link proportions reproduce the kinematic layout of the original manipulator.

![Assembly overview](images/assembly.jpg)
*Component sequence from the base to the gripper: Base, L1–L6, and Gripper.*

---

## Design Variants

The repository contains two versions of the clone:

- `Dynamixel_MX28` — a version using **Dynamixel MX-28** servo actuators;
- `Dynamixel_XL330` — a more compact version using **Dynamixel XL330** servo actuators.

Each version includes:

- SolidWorks source models and an assembly in the `SOLIDWORKS` folder;
- individual parts in STEP format in the `STEP` folder.

![Assembled MX-28 version](images/leader_mx28.jpg)
*Example of a fully assembled kinematic clone using Dynamixel MX-28 actuators.*

---

## Structure

The manipulator is assembled sequentially from the base to the gripper:

1. `base` — the fixed base and the first axis;
2. `l1`–`l6` — the links that form the remaining six axes;
3. `gripper_servo`, `gripper_static`, and `gripper_finger` — the gripper actuator, body, and fingers.

The actuators are mounted directly inside the printed parts. The cables are routed along the links and connect the servo actuators in a daisy chain. Leave enough cable slack at every joint to allow unrestricted movement.

Mechanical limiters prevent some links from rotating too far and damaging the wiring. Each limiter must be installed so that its screw contacts the designated stop surfaces.

![Limiter installation](images/limiter.jpg)
*Example of a mechanical limiter installed on the MX-28 version.*

---

## General Assembly Procedure

1. Print or manufacture the parts for the selected version using the STEP models.
2. Secure the first actuator inside the base.
3. Install links `l1`–`l6` in sequence, preserving the joint order and orientation shown in the assembly overview.
4. Install the mechanical limiters and check the permitted range of motion of each joint.
5. Assemble the gripper and attach it to the final link.
6. Route and connect the Dynamixel cables.
7. Assign a unique ID to every actuator in order from the base to the gripper, and verify the direction of rotation of each axis.

> Before switching on the power, manually check that every joint moves freely. The parts must not collide, and the cables must not become stretched or trapped between moving components.

---

## Note

This is a prototype intended for research and teleoperation development. The user is responsible for print quality, secure fastening, electrical connections, and safe operation of the device.
