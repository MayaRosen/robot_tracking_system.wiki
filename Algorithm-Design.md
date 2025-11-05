# Algorithm Design
In this section, we explain the considerations behind our design choices and why we selected certain technologies and methods over others.
 
Our system combines **orientation**, **yaw**, and **distance** to continuously determine both the **direction** and the **angle** the robot should move to maintain alignment with the person holding the remote.  

---

## Why We Chose UWB Technology

At the beginning of the project, we considered using the robot’s camera to detect and track the person, and we even tested the option of attaching a higher‑quality camera that could also rotate and detect movement from the side. However, after a practical evaluation of the alternatives, we decided to go with **UWB** (Ultra‑Wideband) technology for several reasons:

- **The controller already exists:** The Unitree Go2 robot ships with a UWB remote that is ready to use, so there was no need to add new hardware.
- **Tracking from behind as well:** With a camera, the robot only sees what is in front of it. If the user moves behind the robot, it might lose them. In contrast, UWB enables detection from any direction, even when there is no direct line of sight.
- **Works at night:** Cameras struggle in low‑light conditions, whereas UWB is completely unaffected by light or darkness and therefore remains stable at any hour.
- **Reliability and safety:** When objects obscure the person, a camera may fail to recognize them and respond unpredictably. With UWB, the robot continues to track accurately even if there is a wall, a piece of furniture, or another person between them, which improves safety and stability.

In the end, choosing UWB allowed us to build a system that is **simpler, more reliable, and safer**, tailored to everyday environments with many variables, where the robot must remain fully under control.

---

## First Attempt

In the initial stage of system development, we attempted to measure the angle and distance between the robot and the remote at a given moment, and then have the robot maintain those values over time. For example, if the robot initially detected that the angle to the remote was 45°, it was required to continuously adjust itself to keep that same angle. For example, if the current measurement indicated 50°, it would rotate back by 5° to return to 45°.

This approach was not stable because the measured angle at each power‑up of the robot was not identical. Each time the robot restarted, the **yaw** value began from a different baseline, so absolute angle values were not reliable over time. As a result, commands to hold a fixed angle did not produce the expected outcome, and the robot could not precisely re‑align to the original state.

Therefore, we switched to a **relative** calculation. At the start of the run, the robot measures the initial angle between itself and the remote and stores it as a reference point. Subsequently, at each measurement it checks how much the current angle differs from that stored initial angle and applies a correction accordingly. If, for example, it detects a 5° deviation to the right relative to the starting point, it rotates 5° to the left. In this way, the adjustment is always made according to the **relative difference** between the current state and the initial state, rather than an absolute value that may vary between runs.

This method copes much better with changes in yaw values between different starts of the robot and enables more accurate maintenance of direction and distance relative to the remote.

---


## Determining the Direction of Motion

To determine whether the robot should move forward or backward, we first defined the desired behavior goal: the robot should maintain a **constant distance of approximately 0.5 meters** from the person holding the remote. To achieve this, we conducted a series of experiments with the remote system and identified that the **orientation** parameter serves as a reliable indicator of the remote’s relative position with respect to the robot. During testing we found that when **orientation** is **greater than 2**, the remote is located **behind** the robot, whereas when **orientation** is **less than or equal to 2**, the remote is **in front** of it.

Based on this finding, we defined the robot’s behavior as follows: when **orientation ≤ 2** (i.e., the remote is in front), the robot is encouraged to move forward consistently, in order to maintain its position ahead of the person holding the remote. Conversely, when **orientation > 2** (i.e., the remote is behind), the behavior becomes conditional on the distance between the robot and the remote. In that case, if the robot is at the desired distance of approximately **0.5 meters**, no movement is needed. If the distance is **greater** than required, the robot **steps backward** to get closer. If the distance is **smaller** than required, the robot **moves forward** to increase the gap.

We found that using **orientation** is preferable to directly using the **yaw** parameter, because orientation is a **relative measure** of the robot’s direction of motion and does not depend on absolute reference values that change with every system restart.

This approach allows for more precise control of the robot’s behavior, while maintaining position and dynamically adapting to the remote’s location and heading in real time.


| **Condition** | **Interpretation** | **Robot Action** | **Goal / Behavior** |
|----------------|--------------------|------------------|----------------------|
| `orientation ≤ 2` | Remote is **in front** of the robot | ➡️ **Move forward** | Maintain position ahead of the person holding the remote |
| `orientation > 2` and `distance ≈ 0.5 m` | Remote is **behind**, at desired distance | ✅ **Stay still** | Maintain 0.5 m gap |
| `orientation > 2` and `distance > 0.5 m` | Remote is **behind** and **too far** | ⬅️ **Step backward** | Reduce distance to 0.5 m |
| `orientation > 2` and `distance < 0.5 m` | Remote is **behind** and **too close** | ➡️ **Move forward** | Increase distance to 0.5 m |


---

## Determining the Movement Angle

During the control experiments for the robot’s motion, we needed to establish how it should respond to changes in the angle between its current position and the angle measured at the start of the run (the reference point). In real‑time data analysis, we observed that the **difference** between the current angle (**current_yaw**) and the initial angle (**initial_yaw**) represents the **required rotation direction**.

Specifically, when the difference is **positive** - that is, **current_yaw > initial_yaw** - it means the robot has drifted **to the left** relative to the reference point, and it should rotate **to the right** to converge back to the path. Conversely, when the difference is **negative** - **current_yaw < initial_yaw** - the robot has drifted **to the right**, and a **left** correction is required.

This understanding allowed us to simplify the decision‑making mechanism to a single condition: if the angle difference is **greater than zero**, **turn right**; if it is **less than zero**, **turn left**. This approach made the rotation system stable and precise, and it does not depend on absolute yaw values; instead, it relies solely on a relative calculation, which remains consistent across runs of the system.

By combining **orientation**, **yaw**, and **distance**, we calculated the precise angle and distance toward which the robot should move at any given moment.

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/ae85094d-e645-45c5-96cf-32ad8c5120b7" />
<img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/d14fab92-ac81-43a8-bfef-015473bdd775" />



---

## Image Capture Intervals

In addition, as part of the robot’s dynamic behavior, we implemented a periodic image‑capture mechanism with a **two‑second interval**. This interval was chosen after testing and evaluating various rates. When the intervals between captures were **shorter**, the robot tended to detect objects (in our case a person) **too frequently** and respond **continuously**, which harmed behavioral stability. On the other hand, **longer** intervals led to delayed responses when a new object appeared in the field of view. Therefore, an interval of **two seconds** was found to be **optimal**: it enables a relatively quick response to the appearance of relevant objects while maintaining restraint and a **stable behavior** that is neither aggressive nor overly noisy.

This approach combines effective visual monitoring with measured movement, tailoring the robot’s responses to environmental conditions in a gradual and balanced manner.

## Why MobileNetSSD?

To choose the most suitable object detection model, we compared different options and considered both accuracy and efficiency.
We examined several well‑known object‑detection models, including:

- **YOLO (You Only Look Once)** - very fast and accurate, but it requires a powerful GPU or a computer with advanced processing capabilities. Since the model runs on the robot’s onboard computer, we decided not to use this option, which is less suitable for hardware‑constrained robots.
- **Faster R‑CNN** - very accurate, but extremely heavy and quite slow on small computers, making it unsuitable for real‑time processing on the robot.

In light of these considerations, **MobileNetSSD** was chosen for the following advantages:

- **Fast and lightweight** - runs smoothly on the robot’s computer, even without a GPU.
- **Ready to use** - no retraining is required. The model already includes the categories we need. We started with detecting a person but it can also be expanded in the future to dogs, cats, etc. 
- **Simple integration** - supported directly in OpenCV, which makes it easy to integrate into the existing code without adding external libraries or writing complex code.

---
**Continue Reading:** [Next: Code Overview ➡️](Code-Overview)