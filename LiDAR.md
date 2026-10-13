# LiDAR (RPLIDAR A2M12)

`src/sllidar_ros2` is Slamtec's official ROS 2 driver, vendored as source because there's no apt
package. It supports the A1/A2/A3/S1/S2/S3/C1/T1. This robot uses the **A2M12** at its default
**256000** baud.

`./setup.sh` installs the driver's udev rule. The lidar then always appears at
**`/dev/rplidar`**, whichever `/dev/ttyUSBx` it enumerates as.

## Build and launch on its own

[[Bringup and SLAM]] starts the lidar automatically. To run it by itself:

```
source /opt/ros/jazzy/setup.bash
colcon build --packages-select sllidar_ros2
source install/setup.bash
ros2 launch sllidar_ros2 sllidar_a2m12_launch.py serial_port:=/dev/rplidar
```

Sanity checks:

```
ls -l /dev/rplidar          # the udev rule matched
ros2 topic echo /scan       # scan data is publishing
```

## Power: motor spins, then stops (`Can not start scan: 80008002!`)

`80008002` is `SL_RESULT_OPERATION_TIMEOUT`. If it shows up right after the motor starts and the
motor then stalls, the USB port isn't supplying enough current. A **Raspberry Pi 5 limits total
USB current to 600 mA** unless it detects a 5V/5A USB-PD supply at boot. The A2M12's motor can
draw more than that on its own.

With the official 27 W (5V/5A) supply, force the 1.6 A limit in `/boot/firmware/config.txt`, then
reboot:

```
usb_max_current_enable=1
```

> ⚠️ Only do this with a supply that's actually rated for 5V/5A. With a weaker supply the whole Pi
> can brown out. If you're not sure, use a powered USB hub for the lidar.

## Orientation

The URDF's `lidar_yaw` assumes the scan's 0° points at the robot's front. To check it, put an
object straight ahead and confirm it shows up straight ahead in Foxglove. The Deck's lidar view
makes the same assumption. See [[Bringup and SLAM#tf-tree]].

## Viewing

- **Foxglove** (recommended): a **3D** panel on `/scan`, fixed frame `laser`. See
  [[Viewing with Foxglove]].
- **RViz2 over VNC** (slower, uses the upstream RViz config):
  ```
  sudo apt-get install tigervnc-standalone-server tigervnc-common openbox
  vncpasswd
  vncserver :1 -localhost yes -geometry 1280x800
  # on your machine:
  ssh -L 5901:localhost:5901 <user>@<pi-ip>    # then a VNC viewer -> localhost:5901
  # on the Pi:
  DISPLAY=:1 ros2 launch sllidar_ros2 view_sllidar_a2m12_launch.py serial_port:=/dev/rplidar
  ```

> **Don't run two stacks at once.** Each `sllidar_node` stops the lidar motor when it shuts down.
> A second `robot.launch.py`, even one that fails to start, can stop the lidar for the first.
