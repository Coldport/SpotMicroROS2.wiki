# Setup

This page installs the **robot** side. The Steam Deck side is on [[Installing the Deck App]].

![Installation at a glance](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/install_flow.png)

![What's on the robot](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/robot_side.png)

## What you need

| Part | Notes |
|---|---|
| Raspberry Pi 5 | 4 GB or more, with a good USB-C supply (the lidar draws a lot over USB, see [[LiDAR]]) |
| microSD card | 32 GB or more |
| PCA9685 + 12 servos | wired to the Pi's I2C bus (SDA/SCL, 3.3 V logic) |
| BNO055 IMU | on the same I2C bus, see [[IMU]] |
| RPLIDAR A2M12 | USB |
| Camera | RealSense D405 or any UVC USB webcam, see [[Camera]] |
| Network | Wi-Fi that the Steam Deck can also reach (5 GHz is best for video) |

## 1. Install Ubuntu and ROS 2 Jazzy

1. Use **Raspberry Pi Imager** to flash **Ubuntu Server 24.04 LTS (64-bit)** for the Pi 5. In
   the imager's settings, set the hostname (`spotmicro` is the name the app tries by default),
   your user, your Wi-Fi, and turn on SSH.
2. Boot the Pi and SSH in with `ssh <user>@spotmicro.local`, or use its IP from your router.
3. Install ROS 2 Jazzy with the official guide,
   [Ubuntu (deb packages)](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).
   `ros-jazzy-ros-base` is enough, because the robot doesn't need the desktop tools.
4. Check that I2C is on: `ls /dev/i2c-1` should list the device.

## 2. Get the code

```bash
sudo apt install -y git
git clone https://github.com/Coldport/SpotMicroROS2.git
cd SpotMicroROS2
```

## 3. Run `setup.sh`

```bash
./setup.sh
```

It asks for your sudo password and takes a few minutes. You can run it again at any time, for
example after pulling new code. It sets up the venv, the Python dependencies and the GPIO/I2C group
permissions. It also installs:

- the lidar's udev rule (`/dev/rplidar`), see [[LiDAR]]
- `ros-jazzy-realsense2-camera`, `ros-jazzy-usb-cam` and the camera udev rule, see [[Camera]]
- `python3-smbus2` for the IMU, see [[IMU]]
- slam_toolbox, `ros-jazzy-nav2-map-server` (needed to save maps) and xacro
- `ros-jazzy-foxglove-bridge` as a systemd service, see [[Viewing with Foxglove]]
- the Mosquitto MQTT broker (open on the LAN, port 1883) and `spotmicro-deck.service`, which
  starts the Deck bridge on boot, see [[Steam Deck App]]
- BlueZ and `spotmicro-wifi-provision.service`, for
  [Wi-Fi setup over Bluetooth](Steam-Deck-App#wi-fi-setup-over-bluetooth)
- `xauth` / `x11-apps` for X11 forwarding (below)

Read the end of its output. If it added you to a group (`dialout`, `i2c`, `video`, `audio`), **log
out and back in** before you run anything that uses the hardware.

## 4. Build

```bash
source /opt/ros/jazzy/setup.bash
colcon build
source install/setup.bash
```

`setup.sh` also adds the workspace to `~/.bashrc`, so new terminals source it automatically.

> **Note:** `ros2 run` and `ros2 launch` always use the system `python3`, not the repo's `.venv`.
> Node dependencies have to be system packages. That's why the IMU driver uses `python3-smbus2`
> instead of Adafruit's Blinka stack.

## 5. Reboot and check

```bash
sudo reboot
```

When the Pi is back up:

```bash
systemctl is-active mosquitto spotmicro-deck spotmicro-wifi-provision   # all should say "active"
ip -4 addr show wlan0 | grep inet                                        # the robot's IP, for the Deck
```

At this point no sensors are running and nothing moves. The robot waits for the Deck. To test the
sensors by hand instead, run `ros2 launch spot_micro_bringup robot.launch.py`, which starts sensing
and SLAM only and never moves (see [[Bringup and SLAM]]).

## 6. Calibrate the servos (once)

Before the first walk, put the robot on a stand and calibrate each joint from the app's
[Tune screen](Steam-Deck-App#tune--calibrate-back-grips), or with the older
[calibration mode](Robot-Modes#servo-calibration). The calibration is saved to
`config/servo_calibration.yaml`.

## Next

Install the app on the Deck: [[Installing the Deck App]].

## Running GUI scripts (Tkinter) over SSH / VSCode Remote-SSH

Scripts like `Test _and_calib/Servo_calib.py` open a Tkinter window. Over SSH without X11
forwarding they fail with:

```
_tkinter.TclError: no display name and no $DISPLAY environment variable
```

`setup.sh` installs the Pi-side pieces. You also need to set up the **local** machine you connect
from:

1. **Run an X server locally.**
   - Linux: built in.
   - macOS: [XQuartz](https://www.xquartz.org/).
   - Windows: [VcXsrv](https://sourceforge.net/projects/vcxsrv/) (or WSLg), set to allow connections.
2. **Enable X11 forwarding in your SSH config.** In VSCode: *Remote-SSH: Open SSH Configuration
   File*. Add the two `ForwardX11` lines to the Pi's existing `Host` block. Don't create a second
   block.
   ```
   Host SpotMicro
       HostName 192.168.x.x
       User r
       ForwardX11 yes
       ForwardX11Trusted yes
   ```
3. **Force a clean reconnect.** In VSCode: *Remote-SSH: Kill VS Code Server on Host...*, then
   reconnect.
4. **Verify.** `echo $DISPLAY` in a new remote terminal should print something like
   `localhost:10.0`.

RViz needs real OpenGL, which plain X11 forwarding usually can't provide. Use
[[Viewing with Foxglove]] instead.
