# System Operation

This section describes how to prepare the robot for operation and how to run the project code on the **Unitree Go2** robot. It includes detailed steps for setup, initial connection, and code execution.  

---

## Preparing the Robot for Operation  

1. Insert the battery securely into the robot until it locks into place.  
2. Place the robot on the ground while it is still powered off, with its legs and arms spread out and stable on the floor.  
<img width="372" height="191" alt="all legs on ground" src="https://github.com/user-attachments/assets/778fa284-e9e6-4978-9130-cc7698fe7be9" />

3. Press the power button briefly, followed by a long press, to turn the robot on.  
4. The robot will begin to stand up, stand next to it and be prepared to stabilize it if necessary in order to prevent it from falling.  

---

## Activating the UWB Remote  

1. Press the power button briefly, followed by a long press, to turn on the **UWB remote**.  
<img width="254" height="308" alt="image" src="https://github.com/user-attachments/assets/7d9edbe4-2223-428b-8c46-cd8897eb8a4d" />

2. Attach the remote securely to the **right side of your body**,  preferably to a firm belt or an external pocket.  
3. Ensure that the remote is fixed firmly to the outfit so it does not rotate or shift during walking or running. This is important for maintaining accurate tracking.  
<img width="89" height="177" alt="image" src="https://github.com/user-attachments/assets/af9372fc-557e-40ca-8152-bfecf48ff4a1" />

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
1. Insert the Wi-Fi dongle into the robot’s USB port, as displayed in this image.
  
<img width="303" height="167" alt="image" src="https://github.com/user-attachments/assets/3a13d544-6ee5-44bb-8d1d-7054765b0a77" />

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

> **Note:** When the Wi-Fi dongle is connected, the robot takes control of the computer’s network connection.  
> To stay connected to the internet while also maintaining the robot connection, you’ll need to plug in an additional Wi-Fi dongle or use another network adapter.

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

### 🔍 Verifying the Connection  

You can confirm that your computer is successfully communicating with the robot using one of the following methods:  

---

#### ✅ 1. Ping the Robot  
Open your terminal (Command Prompt on Windows or Terminal on macOS/Linux) and run:  
```bash
ping 10.42.0.1
```

---

## Transferring the Code to the Robot  

# 📁 Transferring the Project’s Code to the Robot

After connecting to the robot, the next step is to transfer your project code from **GitHub** to the **robot’s onboard computer**.  
Because the robot does **not have an internet connection**, you’ll need to manually copy and paste the files through VS Code.  

---

## 🧩 Step 1: Download the Project from GitHub to Your Computer
1. On your computer, go to the project’s GitHub page:  
   [https://github.com/MayaRosen/robot_tracking_system](https://github.com/MayaRosen/robot_tracking_system)  
2. Click the green **Code** button → select **Download ZIP**.  
3. Extract the ZIP file to a convenient location on your computer (for example, `Documents/robot_tracking_system`).  
4. You now have the complete project locally.

---

## 🧭 Step 2: Create a Directory on the Robot
Since the robot doesn’t have internet access, you’ll first create a folder where the project will be stored.  
1. Open your **VS Code Remote SSH connection** or a terminal connected to the robot.  
2. Navigate to the desired location (for example, the home directory):  
   ```bash
   cd ~
   ```  
3. Create a new directory for the project:  
   ```bash
   mkdir robot_tracking_system
   ```  
4. Move into that directory:  
   ```bash
   cd robot_tracking_system
   ```

---

## 💻 Step 3: Manually Copy the Files Using VS Code
Because you can’t clone or download files directly on the robot, you’ll manually copy them from your computer:  
1. Open **two VS Code windows or tabs**:  
   - One with your **local project folder** (on your computer).  
   - One connected to the **robot’s remote folder** (`robot_tracking_system`).  
2. On your computer’s side, open each file (for example, `main.py`, `uwb_controller.py`, etc.).  
3. On the robot’s side, **create a new file** with the same name (right-click → *New File*).  
4. Copy all the content from the local file and **paste it into the new file** on the robot.  
5. Save the file.  

---

## ✅ Done!
Your project code is now successfully transferred to the robot’s onboard computer — even without an internet connection.  
You’re ready to continue to the next step and run the code directly on the robot.
 

---

## Setting the Starting Position  

Before running the code, set the initial position from which the robot will learn the reference angle:  

- Stand behind the robot, on its left side.  
- Maintain a fixed distance and angle, as shown in the reference image.  
- Your angle and position will serve as the reference point from which the robot begins to follow you therefore it is important to stand correctly.  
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
