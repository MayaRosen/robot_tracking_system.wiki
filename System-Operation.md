# System Operation

This section describes how to prepare the robot for operation and how to run the project code on the **Unitree Go2** robot. It includes detailed steps for setup, initial connection, and code execution.  

---

## Preparing the Robot for Operation  

1. Insert the battery securely into the robot until it locks into place.  
2. Place the robot on the ground while it is still powered off, with its legs and arms spread out and stable on the floor.  
3. Press the power button briefly, followed by a long press, to turn the robot on.  
4. The robot will begin to stand up, stand next to it and be prepared to stabilize it if necessary in order to prevent it from falling.  

---

## Activating the UWB Remote  

1. Press the power button briefly, followed by a long press, to turn on the **UWB remote**.  
2. Attach the remote securely to the **right side of your body**,  preferably to a firm belt or an external pocket.  
3. Ensure that the remote is fixed firmly so it does not rotate or shift during walking or running. This is important for maintaining accurate tracking.  

---

## Running the Code on the Robot – Initial Connection  

The following steps explain how to connect to the Unitree Go2 robot’s onboard computer and run the project code.  
The process applies whether this is the **first time** or a **regular connection**.  
Connection to the robot can be made either via **Wi-Fi** or through an **Ethernet cable**.  

---

### Connecting the Robot to the Network  

🔌 **Option A: Ethernet Cable Connection**  
1. Connect the Ethernet cable from your computer to the robot.  
2. The robot’s IP address is:  
   ```
   192.168.123.18
   ```  

📶 **Option B: Wi-Fi Dongle Connection**  
1. Insert the Wi-Fi dongle into the robot’s USB port.  
2. On your computer, connect to the wireless network:  
   ```
   DroneBlocks-Go2-001
   ```  
3. If required, the Wi-Fi password is:  
   ```
   00000000
   ```  
4. The robot’s IP address via Wi-Fi is:  
   ```
   10.42.0.1
   ```  

---

### Initial Connection via VS Code (First Time Setup)  

If this is your first time connecting to the robot using VS Code:  

1. Open the **Command Palette**:  
   ```
   Ctrl + Shift + P
   ```  
2. Select:  
   ```
   Remote-SSH: Add New SSH Host...
   ```  
3. Enter the SSH address according to your connection method:  
   - `unitree@192.168.123.18` (Ethernet)  
   - `unitree@10.42.0.1` (Wi-Fi)  
4. Confirm adding the host to the config file (`~/.ssh/config` if prompted).  
5. Open the **Command Palette** again:  
   ```
   Ctrl + Shift + P
   ```  
6. Select:  
   ```
   Remote-SSH: Connect to Host
   ```  
7. Choose the host you added (the robot’s IP address).  

---

### Logging into the Robot’s Computer  

- You will be asked for a password — enter:  
  ```
  123
  ```  
- Next, you will be asked to choose the ROS version:  
  ```
  Please choose ROS version:
  1. Foxy
  2. Humble
  ```  
  Select option **1** (Foxy).  

After this step, you are connected to the robot’s onboard computer.  

---

## Transferring the Code to the Robot  

Transfer the project’s code folder from your computer to the robot.  

---

## Setting the Starting Position  

Before running the code, set the initial position from which the robot will learn the reference angle:  

- Stand behind the robot, on its left side.  
- Maintain a fixed distance and angle, as shown in the reference image.  
- Your angle and position will serve as the reference point from which the robot begins to follow you — therefore it is important to stand correctly.  
<img width="500" height="500" alt="illustration_initial_positioning" src="https://github.com/user-attachments/assets/1e4a70c7-ef9b-47ae-912e-2a5eaebeab31" />



---

## Running the Code  

1. In **VS Code** or via **SSH**, navigate to the code folder.  
2. Run the main file:  
   ```bash
   python3 main.py
   ```
---
**Continue Reading:** [Next: Algorithm Design ➡️](Algorithm-Design)
