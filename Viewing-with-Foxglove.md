# Viewing with Foxglove

[Foxglove](https://foxglove.dev) is a web app that renders ROS data in your browser over a
WebSocket. It doesn't need X11 or OpenGL on the Pi. It's the easiest way to look at the scan,
camera, IMU and map.

## The bridge service

`./setup.sh` installs `ros-jazzy-foxglove-bridge` as a systemd service
(`systemd/foxglove-bridge.service`). It starts on boot, restarts if it crashes, sources ROS and
this workspace, and listens on **port 8765**.

```
sudo systemctl status foxglove-bridge
sudo systemctl restart foxglove-bridge     # pick up a fresh colcon build
sudo journalctl -u foxglove-bridge -f
sudo systemctl disable --now foxglove-bridge
```

The bridge only relays topics that already exist. It doesn't start any drivers, so launch the
stack first ([[Bringup and SLAM]]).

## Connecting

1. Open <https://app.foxglove.dev> in Chrome.
2. Click **Open connection** → **Foxglove WebSocket** → `ws://<pi-ip>:8765` (`hostname -I` on the
   Pi gives the IP).

## Useful panels

| What | Panel | Topic / setting |
|---|---|---|
| Lidar | 3D | `/scan`, fixed frame `laser` |
| Map | 3D | display frame `map`, plus `/map`, `/scan`, `/tf` |
| Colour camera | Image | `/spotmicro_cam/d405/color/image_raw/compressed` (or `/spotmicro_cam/usb/image_raw/compressed`) |
| Depth | Image / 3D | see [[Camera#viewing-depth]] |
| IMU | Raw Messages / Plot | `/spotmicro_imu/imu/data` |
