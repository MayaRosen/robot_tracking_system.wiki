# Key Features

In this project, several advanced technologies were integrated to enable the robot to operate in a way that is intelligent, safe, and interactive.  
Below are the main features of the project.  

---

## UWB Tracking – The Heart of the System  

One of the central components of the project is the use of **UWB (Ultra Wide Band)** tracking, which allows the robot to walk alongside the user in a smart, accurate, and reliable manner.  

UWB is a wireless communication technology primarily used for precise position and distance measurement. It works by transmitting short pulses across a wide frequency band, allowing it to calculate the distance and direction between two devices with centimeter-level accuracy.  

The major advantage of UWB is its ability to function even without direct line-of-sight. In other words, it works even if there is a wall, piece of furniture, or another object between the robot and the user. This makes it particularly suitable for use indoors or in crowded environments.  

In the system we developed, the user wears a small **UWB remote tag** on their body, while the robot is equipped with a matching receiver. Once the robot starts tracking, it begins receiving real-time data from the tag, including:  

- The distance between the user and the robot  
- The angle and orientation of the user relative to the robot  

Using this information, the robot calculates its optimal position relative to the user and adjusts its movement accordingly. This creates the effect of close and intuitive companionship, similar to how a dog walks beside its owner.  
<img width="357" height="445" alt="image" src="https://github.com/user-attachments/assets/6e77f9e0-a244-4b28-8076-91311ba017ff" />
<img width="350" height="400" alt="image" src="https://github.com/user-attachments/assets/99285cdd-8e43-497b-8391-46655fa410df" />


---

## Obstacle Avoidance in the Robot’s Environment  

For the purpose of maintaining safety, the robot was also equipped with a **real-time obstacle avoidance mechanism**, provided by Unitree and activated through the SDK.  

This enables the robot to identify obstacles in its path and stop when approaching one, preventing collisions and allowing safe navigation.  

The system operates using a combination of the front camera and sensors, primarily a **LiDAR sensor** that scans the environment in 360 degrees. The scan produces a 3D map of the robot’s surroundings, allowing it to detect in real time:  

- Objects located in the walking path  
- Walls, doors, furniture, or other barriers  

<img width="436" height="324" alt="image" src="https://github.com/user-attachments/assets/3c7ff7b5-557c-41d2-bb66-7d8fafe080a9" />

---

## Human Recognition via Camera  

In addition to UWB tracking, we integrated a **visual recognition system** capable of detecting people using the robot’s onboard camera.  

For this purpose, we employed the **MobileNetSSD model**, which allows lightweight and effective real-time object detection. The model identifies a wide range of objects, including “person”, which is exactly the category needed for this project.  

<img width="436" height="324" alt="image" src="https://github.com/user-attachments/assets/5ea391ef-48c1-45fe-ac39-0ce39fea2f46" />

---

## Emergency Stop  

For safety control, we added an **emergency stop function** to the UWB remote held by the user. By pressing the **M button** on the remote, the robot **immediately** halts in any situation.  

This feature was implemented to enable a rapid response in the event of danger, malfunction, or any unexpected scenario, and serves as a **critical safety layer** for the user.  
<img width="250" height="300" alt="image" src="https://github.com/user-attachments/assets/0b356df5-05f6-4292-9c1e-3be7c332113c" />
<img src="https://github.com/user-attachments/assets/394e199e-dd5b-46e6-8ef3-30b6cc57f7da" width="250" height="300">



For implementation details, see the [FollowController class](../blob/main/follow_movement/uwb_button_monitor.py#L45-L130).




---
**Continue Reading:** [Next: System Operation ➡️](System-Operation)
