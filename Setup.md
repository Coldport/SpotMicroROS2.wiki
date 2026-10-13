# Setup

## Run `setup.sh`

```
./setup.sh
```

This sets up the venv and Python dependencies and the GPIO/I2C group permissions. It also
installs:

- the lidar's udev rule (`/dev/rplidar`), see [[LiDAR]]
- `ros-jazzy-realsense2-camera`, `ros-jazzy-usb-cam` and the camera udev rule, see [[Camera]]
- `python3-smbus2` for the IMU, see [[IMU]]
- `ros-jazzy-foxglove-bridge` as a systemd service, see [[Viewing with Foxglove]]
- `ros-jazzy-nav2-map-server`, which slam_toolbox needs to save maps
- Mosquitto (open on the LAN, port 1883), `spotmicro-deck.service` and
  `spotmicro-wifi-provision.service` (with BlueZ), see [[Steam Deck App]]
- `xauth` / `x11-apps` for X11 forwarding (below)

You can run it again at any time. Read its output for manual follow-up steps. For example, it
tells you to open a new terminal if it had to change your group membership.

## Build

```
source /opt/ros/jazzy/setup.bash
colcon build
source install/setup.bash
```

`setup.sh` also adds the workspace to `~/.bashrc`, so new terminals source it automatically.

> **Note:** `ros2 run` and `ros2 launch` always use the system `python3`, not the repo's `.venv`.
> Node dependencies have to be system packages. That's why the IMU driver uses `python3-smbus2`
> instead of Adafruit's Blinka stack.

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
