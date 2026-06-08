# Map My World — RTAB-Map SLAM

A mobile robot that builds a 2D/3D map of a simulated Gazebo world using
[RTAB-Map](http://introlab.github.io/rtabmap/) (Real-Time Appearance-Based
Mapping). Part of the Udacity Robotics Software Engineer Nanodegree.

The robot carries a **RGB-D camera** (Kinect-style) and a **Hokuyo laser
scanner**, and a differential-drive base. RTAB-Map fuses the RGB-D and laser
data with wheel odometry to perform graph-based SLAM with loop-closure
detection, producing an occupancy grid and a pose graph stored in a SQLite
database (`rtabmap.db`).

## Package layout

```
my_robot/
├── launch/
│   ├── world.launch              # Gazebo world + robot spawn + RViz
│   ├── robot_description.launch  # robot_state_publisher / joint_state_publisher
│   ├── mapping.launch            # RTAB-Map SLAM node
│   └── amcl.launch               # (from the prior localization project)
├── urdf/
│   ├── my_robot.xacro            # robot links/joints (base, wheels, camera, hokuyo)
│   └── my_robot.gazebo           # Gazebo plugins: diff-drive, RGB-D camera, laser
├── world/
│   └── MyWorld.world             # the Gazebo environment to map
├── meshes/hokuyo.dae
├── config/                       # costmap / planner params (navigation)
└── maps/                         # occupancy grid from the prior project
```

## Prerequisites

- Ubuntu 20.04 + **ROS Noetic** (`ros-noetic-desktop-full` already includes
  Gazebo, RViz, xacro and the robot/joint state publishers).

### Dependencies

| Package | Provides | Install |
|---------|----------|---------|
| `ros-noetic-gazebo-ros` | Gazebo + ROS plugins (diff-drive, camera, laser) | `sudo apt install ros-noetic-gazebo-ros` |
| `ros-noetic-xacro` | URDF macro processing | `sudo apt install ros-noetic-xacro` |
| `ros-noetic-robot-state-publisher` | publishes robot TF from URDF | `sudo apt install ros-noetic-robot-state-publisher` |
| `ros-noetic-joint-state-publisher` | publishes joint states | `sudo apt install ros-noetic-joint-state-publisher` |
| `ros-noetic-rviz` | visualization | `sudo apt install ros-noetic-rviz` |
| `ros-noetic-rtabmap-ros` | RTAB-Map SLAM node | `sudo apt install ros-noetic-rtabmap-ros` |
| `ros-noetic-teleop-twist-keyboard` | keyboard teleop for driving | `sudo apt install ros-noetic-teleop-twist-keyboard` |

Install them all at once:

```bash
sudo apt update
sudo apt install ros-noetic-gazebo-ros ros-noetic-xacro \
  ros-noetic-robot-state-publisher ros-noetic-joint-state-publisher \
  ros-noetic-rviz ros-noetic-rtabmap-ros ros-noetic-teleop-twist-keyboard
```

Or let `rosdep` resolve everything declared in `package.xml` automatically:

```bash
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
```

## Build

Clone into a catkin workspace's `src/` and build:

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## Run — build a map

Open three terminals, each sourced with `source ~/catkin_ws/devel/setup.bash`.

```bash
# Terminal 1 — Gazebo world + robot + RViz
roslaunch my_robot world.launch

# Terminal 2 — RTAB-Map SLAM (writes to ~/.ros/rtabmap.db)
roslaunch my_robot mapping.launch

# Terminal 3 — drive the robot to explore the world
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

**Drive slowly, with gentle turns**, and revisit areas to trigger loop
closures. The map only grows while the robot is moving (the launch sets
`Mem/NotLinkedNodesKept=false`, so stationary frames are discarded).

### Verify the data pipeline (if RTAB-Map warns "Did not receive data")

RTAB-Map needs all of these publishing **and** a valid `odom → base_footprint`
TF before it adds nodes:

```bash
rostopic hz /scan                       # ~40 Hz  (Hokuyo laser)
rostopic hz /camera/rgb/image_raw       # ~20 Hz
rostopic hz /camera/depth/image_raw     # ~20 Hz
rosrun tf tf_echo odom base_footprint   # prints an updating transform
```

## Inspect the resulting map

```bash
rtabmap-databaseViewer ~/.ros/rtabmap.db
```

In the dialog that appears, click **Yes** to use the database parameters. The
**Graph view** shows the 2D occupancy grid, trajectory and loop-closure links;
the **Constraints view** shows the 3D pose graph and point cloud.

## Key conventions (must match across files)

`mapping.launch` hard-codes the frame and topic names RTAB-Map subscribes to,
so the robot description must match them exactly:

| Used by RTAB-Map        | Provided by                                   |
|-------------------------|-----------------------------------------------|
| `base_footprint` frame  | base link in `my_robot.xacro`; `robotBaseFrame` in diff-drive plugin |
| `odom` frame            | diff-drive plugin (`odometryFrame`)           |
| `/scan`                 | Hokuyo plugin `topicName` in `my_robot.gazebo`|
| `/camera/rgb/image_raw`, `/camera/depth/image_raw`, `/camera/rgb/camera_info` | RGB-D (`libgazebo_ros_openni_kinect.so`) plugin |
| `camera_link` / `camera_link_optical` | camera links/joint in `my_robot.xacro` |

## Notes

- The mapping database is written to `~/.ros/rtabmap.db` (relative
  `database_path` in `mapping.launch`); `--delete_db_on_start` wipes it at each
  launch, so back it up before re-running if you want to keep a map.
- A sudden warp/rotation of the map is usually a **false loop closure** or an
  **odometry jump** from fast motion — drive slowly to avoid it.
