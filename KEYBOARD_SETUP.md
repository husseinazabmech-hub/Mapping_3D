# M4 combined simulation + perception
Stop old Gazebo worlds and ROS bridges before launching. This package contains the supplied simulation and perception code, with keyboard support added to ground_drive.py and robot.py. It is for simulation only.

## Setup (Ubuntu 24.04, Jazzy, Harmonic)
Extract the ZIP into your Ubuntu home directory, yielding ~/M4_Combined.
If dependencies are absent, install:
```
sudo apt update
sudo apt install python3-venv python3-colcon-common-extensions python3-gz-transport13 python3-gz-msgs10 ros-jazzy-ros-gz ros-jazzy-cv-bridge ros-jazzy-message-filters ros-jazzy-sensor-msgs-py
source /opt/ros/jazzy/setup.bash
python3 -m venv --system-site-packages ~/m4_perception_venv
source ~/m4_perception_venv/bin/activate
python -m pip install 'numpy<2' ultralytics
cd ~/M4_Combined
python /usr/bin/colcon build --symlink-install
```
If the gz Python packages are not found, configure the OSRF package source as described in src/gazebo_object_perception/README.md. Existing suitable virtual environments may be reused. Model weights are bundled. Install dependencies only if needed.

## Terminal 1: simulation and full ROS bridge
```
source /opt/ros/jazzy/setup.bash
source ~/M4_Combined/install/setup.bash
ros2 launch car_drone_sim sim.launch.py world:=apartment
```
## Terminal 2: keyboard
```
cd ~/M4_Combined/src/car_drone_joint_test
python3 ground_drive.py
```
Hold arrows/WASD to move; Q/E arc or strafe; R/F climb/descend; 2 unfolds, T takes off to ~1 m, G lands and disarms, 1 folds, Space stops/levels, X exits. Key-repeat timeout is 0.6 s. Do not use another controller at the same time. Takeoff/landing only in clear flat areas; flight controller uses simulation truth and landing height relative to arming location. Exiting airborne requests level/height hold, not position hold or landing. Keep terminal focused. No collision avoidance is added.
## Terminal 3: perception (do not launch a second simulation)
```
source /opt/ros/jazzy/setup.bash
source ~/m4_perception_venv/bin/activate
source ~/M4_Combined/install/setup.bash
ros2 launch gazebo_object_perception perception.launch.py
```
## Terminal 4: verification
```
source /opt/ros/jazzy/setup.bash
source ~/M4_Combined/install/setup.bash
ros2 topic list
ros2 topic hz /perception/points
ros2 topic echo /perception/objects --once --full-length
```
Python syntax, key mapping, wheel kinematics and original perception geometry unit tests passed offline. ROS/Gazebo are not installed in the editing environment; live ground/flight/perception integration must be tested on your machine. The supplied simulation uses RGB-D, not separate stereo images; do not assume it supports stereo RTAB-Map input unchanged. If plugin load errors occur see original README for rebuilding plugins.
