# Bringup and SLAM

`src/spot_micro_bringup` starts the whole sensing stack with one command. It **does not start the
gait controller and never moves the robot.**

```
source /opt/ros/jazzy/setup.bash
colcon build
source install/setup.bash
ros2 launch spot_micro_bringup robot.launch.py
```

It runs `robot_state_publisher` (URDF), the [[LiDAR]], [[IMU]], [[Camera]], `scan_gate`,
`slam_toolbox`, and a static `odom → base_link`.

| Argument | Default | Effect |
|---|---|---|
| `lidar` / `imu` / `camera` / `slam` | `true` | turn a piece off |
| `serial_port` | `/dev/rplidar` | lidar port |
| `camera_type` | auto | `realsense` or `usb` |
| `static_odom` | `true` | publish a static identity `odom → base_link`. Set `false` when gait_node runs. |
| `deck` | auto | start a `deck_bridge` (off when one is already running) |

### Launch files that include the gait node

| Launch file | Contents |
|---|---|
| `spot_micro_bringup/robot.launch.py` | sensing only |
| `spot_micro_move/move.launch.py` | `gait_node`, `nav_node`, `track_node` only |
| `spot_micro_deck/full_stack.launch.py` | both (`static_odom:=false`). This is what the Deck's **L1+R1** starts. |

`gait_node` opens the PCA9685 I2C bus as soon as it starts. It has no dry-run mode, but it stays
**disarmed** until the Deck holds L3+R3. See [[Robot Modes]].

## TF tree

![TF tree](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/tf_tree.png)

`base_link` is the body centre. Sensor mounting offsets are in one labelled block near the top of
the "Sensors" section of `spot_micro_description/urdf/spot_micro.urdf.xacro`. Values marked
`MEASURE` are estimates. Check them on the robot, since they decide where `/scan` and the camera
sit relative to the body.

## Odometry

- **Sensing only (`static_odom:=true`):** `odom → base_link` is a static identity, so slam_toolbox
  builds the map from scan matching alone. That works for slow, smooth movement, such as carrying
  the robot, but drifts if you move it quickly. `config/slam_toolbox.yaml` sets
  `minimum_travel_distance` / `minimum_travel_heading` to 0. Otherwise, with odom never moving,
  slam_toolbox would never process a scan after the first.
- **With gait_node:** it broadcasts `odom → base_link` on every control tick. Heading comes from
  the IMU. Position is dead-reckoned from the commanded stride, times `odom_scale`. To calibrate
  `odom_scale`, walk a measured distance.

`scan_gate` only passes scans to SLAM while all four feet are down (gait_node's stable flag), so a
lifted leg tipping the body doesn't smear the map. Without gait_node it passes every scan.

## Viewing and saving the map

In Foxglove, add a **3D** panel with display frame `map`, and enable `/map`, `/scan` and `/tf`.
`/map` is latched and only republishes when it changes, so `ros2 topic hz /map` shows nothing.
Check it with:

```
ros2 topic echo --once /map --qos-durability transient_local --field info
```

Save a map by hand (writes `.pgm` + `.yaml`):

```
ros2 service call /slam_toolbox/save_map slam_toolbox/srv/SaveMap "{name: {data: '/home/r/my_map'}}"
```

`result=0` means it worked. `result=255` usually means `ros-jazzy-nav2-map-server` is missing
(`setup.sh` installs it). The Deck can also save and load maps, including the pose graph. See
[[Maps and Auto Nav]].
