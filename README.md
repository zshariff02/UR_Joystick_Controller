# UR Joystick Controller

A real time joystick controller for Universal Robots arms using the RTDE interface. Connects a USB gamepad directly to a UR robot and translates joystick input into live Cartesian tool movements via moveL commands.

Built and tested with a physical UR robot at Olympus Controls.

---

## What this does

When you plug in a joystick and run this script, you get direct real time control of a UR robot arm in Cartesian space:

Left stick X axis moves the tool left and right. Left stick Y axis moves the tool forward and backward. The robot reads joystick input at 20 Hz and executes incremental moveL commands, meaning the tool always moves in a straight line regardless of current joint configuration. A deadzone threshold filters out joystick drift so the robot does not move unintentionally when the stick is resting.

On startup the robot moves to a configurable neutral home pose. On shutdown (Ctrl+C) it automatically returns to home and cleanly disconnects.

---

## Hardware requirements

A Universal Robots arm (UR3, UR5, UR5e, UR10, UR10e, or UR16e) with RTDE enabled. A USB joystick or gamepad. A machine on the same network as the robot.

---

## Software requirements

Python 3.8 or higher. Install dependencies with:

```bash
pip install pygame ur-rtde
```

The ur-rtde library requires the robot to be running UR software 5.1 or higher with RTDE enabled (it is enabled by default on all modern UR controllers).

---

## Configuration

Open the script and update these values at the top before running:

```python
ROBOT_IP = "192.168.0.2"      # IP address of your UR robot
STEP_SIZE = 0.01               # distance per joystick step in metres (1 cm default)
SPEED = 0.1                    # tool speed in m/s
ACCEL = 0.1                    # tool acceleration in m/s^2
THRESHOLD = 0.3                # joystick deadzone (0.0 to 1.0)
NEUTRAL_POSE = [0.3, 0.0, 0.3, 3.14, 0, 0]  # safe home pose [x, y, z, rx, ry, rz]
```

To find your robot IP: on the UR teach pendant go to Settings, then System, then Network.

To find a safe neutral pose: jog the robot to a safe position using the teach pendant, then read the TCP pose from the RTDE receive interface or the pendant display.

---

## Usage

```bash
python ur_joystick_controller.py
```

The script will:

1. Detect and connect to your joystick
2. Connect to the robot via RTDE
3. Move to the neutral home pose
4. Begin joystick control at 20 Hz

To stop, press Ctrl+C. The robot will return to home and disconnect cleanly.

---

## Controls

| Input | Action |
|-------|--------|
| Left stick X | Move tool left and right |
| Left stick Y | Move tool forward and backward |
| Ctrl+C | Return to home and exit |

Additional axes can be mapped to Z (vertical) and tool rotation by extending the main loop following the same pattern.

---

## Safety notes

Always test with reduced speed (SPEED = 0.05 or lower) when running for the first time. Make sure NEUTRAL_POSE is set to a known safe position with no obstacles in the reachable workspace. Keep one hand near the teach pendant emergency stop when testing new configurations. The script does not currently enforce workspace limits, so the robot will attempt to reach any pose the joystick commands.

---

## How it works

The script uses two RTDE interfaces. RTDEControlInterface sends motion commands to the robot. RTDEReceiveInterface reads the current TCP pose back in real time.

On each loop iteration the script reads the joystick axis values, applies the deadzone threshold, computes a target pose by adding a small Cartesian offset to the current pose, and sends a synchronous moveL command. The 0.05 second sleep gives a 20 Hz control loop.

moveL moves the tool tip in a straight line in Cartesian space, which is the correct motion type for most tool positioning tasks. It handles the inverse kinematics internally so you do not need to think about joint angles.

---

## Extending this project

Map additional joystick axes to Z axis (vertical) and tool rotation (rx, ry, rz). Add workspace limit enforcement to prevent the robot from leaving a safe bounding box. Add a button mapping to toggle between fast and slow speed modes. Integrate with a camera to overlay the current TCP pose on a video feed. Port the RTDE communication to ROS2 for integration with MoveIt2 and Gazebo.

---

## Files

```
ur_joystick_controller/
    ur_joystick_controller.py    main controller script
    README.md                    this file
```

---

## Dependencies

| Library | Purpose |
|---------|---------|
| pygame | joystick input reading |
| ur-rtde | RTDE communication with UR robots |

---

## Background

Written during hands on work with UR robots at Olympus Controls. Demonstrates real hardware robot control, RTDE protocol usage, real time control loop design, and Cartesian space motion planning. Relevant to robotics engineering roles in industrial and medical automation.

---

## License

MIT
