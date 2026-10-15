# SpotMicroROS2 wiki

SpotMicroROS2 runs a SpotMicro quadruped on a Raspberry Pi 5 with ROS 2 Jazzy. The robot has a
RPLIDAR A2M12, a BNO055 IMU, and either an Intel RealSense D405 or a plain USB webcam. You drive
it from a Steam Deck app that talks to the robot over MQTT.

![What's on the robot](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/robot_side.png)

**New here?** Set up the robot with [[Setup]], install the app with [[Installing the Deck App]],
then read [[Steam Deck App]] to learn the screen and the controls.

![System architecture](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/architecture.png)

## Pages

**Getting started**
- [[Setup]]: installing Ubuntu, ROS 2 and the robot code, step by step
- [[Bringup and SLAM]]: the sensing stack, the TF tree, odometry and mapping
- [[Viewing with Foxglove]]: looking at the scan, camera, IMU and map from a browser

**Sensors**
- [[LiDAR]]: RPLIDAR A2M12 driver, udev rule and USB power
- [[Camera]]: RealSense D405 or USB webcam, topics, and depth quirks
- [[IMU]]: BNO055 wiring, topics, zeroing and axis calibration

**Steam Deck**
- [[Installing the Deck App]]: getting the app onto the Deck and into Steam
- [[Steam Deck App]]: a tour of the app: views, menus, tuning, Wi-Fi setup, and the robot side
- [[Deck Controls]]: every button, and the `/spotmicro_deck/joy` mapping
- [[Robot Modes]]: arming, walking, sentry, servo calibration, stabilisation and tricks
- [[Maps and Auto Nav]]: saving and loading maps, and walking to a goal

**Reference**
- [[Troubleshooting]]: known errors and fixes
- [[Testing Status]]: what has and hasn't been tested on real hardware

## Repository layout

| Path | What it is |
|---|---|
| `src/spot_micro_bringup` | `robot.launch.py`: the whole sensing stack (no motion) |
| `src/spot_micro_move` | `gait_node`, `nav_node`, `track_node`, `scan_gate`, tricks |
| `src/spot_micro_deck` | `deck_bridge` (MQTT ⇄ ROS), `stack_launcher`, Wi-Fi provisioning |
| `src/spot_micro_imu` | BNO055 driver node |
| `src/spot_micro_camera` | camera detection + RealSense / `usb_cam` launch |
| `src/sllidar_ros2` | Slamtec's lidar driver, vendored as source |
| `spot_micro_ik/` | standalone IK + servo calibration library (no ROS) |
| `spot_micro_description/` | URDF / xacro |
| `config/` | `servo_calibration.yaml`, `spot_micro_config.yaml` (geometry) |
| `steamdeck_app/` | the Rust + SDL2 Steam Deck app |
| `systemd/` | service units installed by `setup.sh` |
| `Test _and_calib/` | original Tkinter servo calibration and IK test scripts |
