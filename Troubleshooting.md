# Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `_tkinter.TclError: no display name and no $DISPLAY` | X11 forwarding isn't set up. See [[Setup#running-gui-scripts-tkinter-over-ssh--vscode-remote-ssh]]. |
| RViz: `Failed to create an OpenGL context` | X11 forwarding can't provide GLX. Use [[Viewing with Foxglove]], or RViz over VNC ([[LiDAR#viewing]]). |
| Lidar motor spins then stops, `Can not start scan: 80008002!` | The Pi 5 USB current limit. See [[LiDAR#power-motor-spins-then-stops-can-not-start-scan-80008002]]. |
| Lidar suddenly stops while the stack is running | A second `robot.launch.py` started or exited. Each `sllidar_node` stops the motor on shutdown. Run one stack only. |
| D405: `Frames didn't arrived within 5 seconds` | The infrared streams are enabled with a mismatched profile. See [[Camera#notes-on-configcamera_paramsyaml]]. |
| `rs-enumerate-devices` prints `Mipi device ... Permission denied` | Harmless: librealsense probes the Pi's own video nodes. Joining the `video` group (`setup.sh` does this; log in again) silences it. Meanwhile, filter it with `2>&1 \| grep -v "Mipi device\|get_dev_capabilities"`. |
| Depth looks like noise in Foxglove | Raw 16-bit depth. Use `colorize_depth:=true` or the point cloud. See [[Camera#viewing-depth]]. |
| `[16UC1] is not a color format` | You subscribed to `depth/.../compressed` with colourising off. Use `/compressedDepth`. |
| `ros2 topic hz /map` shows nothing | `/map` is latched and only republishes on change. Use `ros2 topic echo --once /map --qos-durability transient_local --field info`. |
| `save_map` returns `result=255` | `ros-jazzy-nav2-map-server` is missing. |
| slam_toolbox never updates past the first scan | Static odom with non-zero travel thresholds. See [[Bringup and SLAM#odometry]]. |
| Two `deck_bridge`s keep disconnecting | They share a fixed MQTT client id. Run one bridge only. |
| L1+R1 doesn't start the stack | A `robot.launch.py` is already running. Check `journalctl -u spotmicro-deck -f`. |
| L2 / R2 or the back grips do nothing in Gaming Mode | Set the game's controller layout to a Gamepad template. |
| App stuck on "Connecting to …" | Wrong address or different Wi-Fi. ☰ → Connection → Wi-Fi setup over Bluetooth (A twice), see [[Installing the Deck App#problems]]. |
| Bluetooth setup: "No SpotMicro found" | A new Deck can only pair in the robot's first 10 minutes after boot, or while it has no Wi-Fi. Reboot the robot and retry. |
| Video stutters | Use 5 GHz Wi-Fi, lower `video_max_fps` / `jpeg_quality`, or turn off Wi-Fi power saving on the Deck. |
| No robot mic audio | The bridge user needs the `audio` group. Run `setup.sh` again so the service unit gets `SupplementaryGroups=audio`. |
| "Shut down robot" is refused | The robot is armed. Disarm with L3+R3 first. |
| Auto nav turns the wrong way / IMU correction turns the wrong way | Flip `cmd_vel_turn_sign` in `move_params.yaml`. |
| Roll and pitch swapped or flipped | Run IMU axis calibration (Y + D-pad ←). See [[IMU]]. |
