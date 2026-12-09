
# Inspire-Hand-control-using-CV
This project visualizes and controls the Inspire Hand robotic model using: ROS 2 Humble (RViz2 visualization), MediaPipe (webcam hand tracking), PyBullet (physics-based simulation control)

It supports:
- Interactive RViz finger control
- Real-time webcam → robot hand mapping
- PyBullet simulation of Inspire Hand URDF

## Download the zip file here - https://wormhole.app/bbbyEW#nW2Jp5qx55gmSl0BB1OnJQ

---

## Preview

### RViz2 Visualization
Inspire Hand rendered with interactive joint sliders.

### PyBullet Simulation
Physics-based robotic hand controlled via webcam hand tracking.

---

## Project Structure
```text
ros2_inspirehand/
├── assets/
│   ├── inspire_hand_right.urdf
│   └── meshes/
│
├── pybullet_hand/
│   ├── hand_tracking.py
│   ├── pybullet_control.py
│   └── utils.py
│
├── src/
│   ├── dex-urdf/
│   └── inspire_hand_description/
│
├── requirements.txt
├── venv/                 # Python virtual environment
│
├── build/                # ROS2 build files
├── install/              # ROS2 install space
└── log/                  # ROS2 logs

```

---

## Requirements

| Component | Version |
| --- | --- |
| OS | Ubuntu 22.04 |
| ROS | ROS 2 Humble |
| Python | 3.10 |
| Simulator | PyBullet |
| CV | OpenCV + MediaPipe |

---

## 1. ROS 2 RViz Setup (Visualisation) and installation

### Install dependencies

#### 1.1 Clone repository

```bash
git clone [https://github.com/YOUR_USERNAME/ros2_inspirehand.git](https://github.com/YOUR_USERNAME/ros2_inspirehand.git)
cd ros2_inspirehand

```

```bash
sudo apt update
sudo apt install -y \
  ros-humble-joint-state-publisher-gui \
  ros-humble-robot-state-publisher \
  ros-humble-rviz2 \
  ros-humble-xacro \
  ros-humble-urdf

```

---

### Build workspace

```bash
cd ~/ros2_inspirehand
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash

```

---

### Run RViz visualization

```bash
ros2 launch inspire_hand_description display.launch.py

```

> [!TIP]
> **If robot or sliders do not appear in RViz:**
> 1. Open RViz
> 2. Click **Add** → **RobotModel**
> 3. Set **Fixed Frame**: `base_link`
> 4. Set **Description Topic**: `/robot_description`
> 
> 

---

### 🖱️ Joint Control (RViz)

Use Joint State Publisher GUI to:

* Open/close fingers
* Move thumb joints
* Test kinematics interactively

---

## 2. Webcam → PyBullet Control

Run simulation:

```bash
cd pybullet_hand
python3 pybullet_control.py

```

### Features:

* MediaPipe hand tracking
* Finger joint angle extraction
* Real-time robot control in simulation

---

## Notes & Fixes

### Mesh format fix (.obj conversion)
PyBullet can struggle to read or correctly calculate collisions for complex high-poly meshes natively stored in .dae (Collada) or .stl formats, which are common in ROS 2 packages.

If you encounter visualization glitches, missing hand parts, or broken physics inside PyBullet, convert the original hand meshes to .obj format and ensure your local URDF paths point to the new .obj files under assets/meshes/.

#### STEP 1 — Install minimal converter tools

Inside your venv:

> pip install trimesh pygltflib

Install assimp:

> sudo apt install assimp-utils -y

#### STEP 2 — Convert GLB → OBJ

Go to visual mesh folder:

> cd ~/ros2_inspirehand/src/inspire_hand_description/urdf/meshes/visual

Run:

> for f in *.glb; do
>     assimp export "$f" "${f%.glb}.obj"
> done

#### STEP 3 — Verify conversion
> ls *.obj

You should now see:

right_base_link.obj
right_index_proximal.obj


#### STEP 4 — Replace .glb with .obj in URDF

Go:

> cd ~/ros2_inspirehand/src/inspire_hand_description/urdf

Run:

> sed -i 's/\.glb/\.obj/g' inspire_hand_right.urdf

#### STEP 5 — Run PyBullet
> cd ~/ros2_inspirehand/pybullet_hand
> python pybullet_control.py

###  Mesh path issues

Ensure URDF uses:

```xml
package://inspire_hand_description/urdf/meshes/...

```



### Clean rebuild

If ROS build breaks:

```bash
rm -rf build install log
colcon build --symlink-install
source install/setup.bash

```

---

## Credits

This project uses the Inspire Hand model from DexSuite:

* [DexSuite dex-urdf repository](https://github.com/dexsuite/dex-urdf)

In particular, Inspire Hand URDF & meshes:

* [Inspire Hand URDF Assets](https://github.com/dexsuite/dex-urdf/tree/main/robots/hands/inspire_hand)

*All credit goes to the original authors of the DexSuite project.*

```

```


A flowchart of the project from Gitdiagram
<img width="5412" height="4713" alt="diagram (1)" src="https://github.com/user-attachments/assets/76cd073f-1119-49fe-903d-72a9259b1958" />

