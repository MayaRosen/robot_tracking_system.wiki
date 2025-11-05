
# Codebase Overview

This document explains what each file and function in the provided codebase does, and how the system works overall.

---

# Big-picture flow

- **`main.py`**: entrypoint - creates a `RobotController` and runs it.  
- **`RobotController.py`**: boots the Unitree channels, subscribes to UWB state, wires button handling, then hands control to `RobotMotionExecutor` to actually move the robot for a fixed duration. The program can be safely stopped either by pressing **Ctrl + C** in the terminal or the **M button** on the UWB remote (referred to as the *X-button* in the Unitree SDK).  
<img width="227" height="356" alt="image" src="https://github.com/user-attachments/assets/f6ed519a-ab23-4e63-84f9-9344ec41047b" />

- **`UwbStateManager.py`**: keeps the latest UWB remote state (distance, yaw, buttons, etc.) so anyone can read it safely.  
- **`UwbButtonMonitor.py`**: listens to UWB messages and triggers a shutdown callback that safely shuts down the system when the **X button** (labeled **M** on the UWB remote) is pressed.
- **`RobotMotionExecutor.py`**: orchestrates motion + obstacle avoidance and runs a parallel vision thread that snaps photos and triggers a wave when a person is detected. Uses `MovementController` for speed/turn calculations.  
- **`MovementController.py`**: pure logic for translating UWB state into linear/rotational speeds and basic “front/back” relation.  
- **`capture_image.py`**: grabs a single frame from the Go2 camera and saves it.  
- **`object_detection.py`**: runs MobileNet-SSD on the saved frame and returns a set of detected labels (e.g., "person").

---

# Runtime lifecycle

1. **Start:** `main.py` → `RobotController.run()` sets up UWB subscription and constructs `RobotMotionExecutor`.  
2. **UWB streaming:** every incoming message updates `UwbStateManager.remote_state`; button monitor checks for X-press.  
3. **Motion loop:** executor runs for 90s, computing movement.  
4. **Parallel vision:** detection thread every 2s, triggers wave on `"person"`.  
5. **Shutdown:** timeout, Ctrl-C, or X-button all trigger `cleanup()`.

---

# File-by-file breakdown

## `main.py`
- **What it does:** program launcher.  
- **Key code:** constructs `RobotController()` and calls `run()`. This keeps the entrypoint separate from control logic.

## `RobotController.py`
- **Class `RobotController`**
  - **`__init__`**: builds a shared `UwbStateManager`, placeholders for the robot executor, and a `UwbButtonMonitor` wired to `signal_handler`.  
  - **`signal_handler(signum=None, frame=None)`**: on interrupt, calls `robot.cleanup()` if running, then exits.  
  - **`run()`**:
    1. Initializes Unitree channels via `ChannelFactoryInitialize(0)`.  
    2. Subscribes to `"rt/uwbstate"` messages using `ChannelSubscriber`.  
    3. Creates `RobotMotionExecutor` with the shared state and registers the SIGINT handler.  
    4. Calls `move_based_on_remote(duration=90.0)` to drive the robot loop for ~90 seconds.

## `uwb_state_manager.py`
- **Class `UwbStateManager`**
  - **`__init__`**: creates a default `UwbState_` message with zeros for everything.  
  - **`update_state(msg)`**: replaces `remote_state` with the latest UWB packet.

## `uwb_button_monitor.py`
- **Class `UwbButtonMonitor`**
  - **`__init__`**: remembers the state manager, the shutdown callback, and last seen button bitmask.  
  - **`get_callback()`** → returns `uwb_callback(msg)`:
    - Updates the shared UWB state.  
    - Computes which button bits changed.  
    - Checks the X-button bit (This is the button 'M' shown on the UWB remote). When pressed, creates a thread that invokes shutdown and force-exits.

## `robot_motion_executer.py`
- **Class `RobotMotionExecutor`**
  - **`__init__`**: sets up `MovementController`, `SportClient`, `ObstaclesAvoidClient`.  
  - **`move_based_on_remote(duration)`**:
    - Enables obstacle avoidance.  
    - Creates a detection thread that takes pictures, runs detection, and reacts if `"person"` is seen.
      This can also be included to many other objects supported by MobileNet-SSD.  
    - Main loop computes movement via `MovementController` and commands Move.  
    - Stops after `duration`, joins the detection thread, then calls `cleanup()`.  
  - **`cleanup()`**: stops movement, disables obstacle avoidance, and logs.

## `movement_controller.py`
- **Class `MovementController`**
  - **`get_relative_position()`**: compares robot vs remote yaw → `"front"` or `"back"`.  
  - **`compute_movement(initial_yaw, ...)`**:
    - Reads distance, orientation, yaw from UWB.  
    - Linear speed rule: maintain a standoff distance.  
    - Angular speed rule: rotate back to initial yaw if error exceeds threshold.  
    - Returns `(linear_speed, angular_speed, current_yaw)`.

## `capture_image.py`
- **`take_picture(filename)`**: initializes camera client, saves one image, returns success/failure.

## `object_detection.py`
- **`detect_objects(image_path)`**:
  - Loads the image.  
  - Runs MobileNet-SSD.  
  - Returns a set of detected labels with confidence > 0.5.

---

# Notable behaviors & extension points

- **Object-Oriented Design:**  
  - The codebase is organized around **classes** (`RobotController`, `RobotMotionExecutor`, `MovementController`, `UwbStateManager`, `UwbButtonMonitor`), which encapsulate related state and behavior.  
  - **Encapsulation:** each class manages its own internal state (e.g., `UwbStateManager` hides the raw UWB message handling behind `update_state`).  
  - **Single Responsibility Principle:** each class has a focused purpose movement logic, state management, button handling, image capture, etc. making the system modular.  
  - **Extensibility:** adding new sensors, movement strategies, or detection behaviors is straightforward by extending or composing new classes without rewriting existing ones.
- **Threading:** detection runs in its own thread with a stop flag.  
---
**Continue Reading:** [Next: Future Development Suggestions ➡️](Future-Development-Suggestions)
