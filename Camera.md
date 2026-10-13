# Camera (RealSense D405 or a USB webcam)

`src/spot_micro_camera` detects which camera is plugged in and starts the matching driver:

| Plugged in | Driver | Topics | Depth |
|---|---|---|---|
| RealSense D405 | `realsense2_camera` | `/spotmicro_cam/d405/...` | yes |
| any USB (UVC) webcam | `usb_cam` | `/spotmicro_cam/usb/image_raw` (+ `/compressed`) | no |

- Detection only reads sysfs (`spot_micro_camera/detect.py`), so it never touches a running
  driver. Run `python3 -m spot_micro_camera.detect` to see what it finds.
- If both cameras are plugged in, the RealSense is used.
- `camera_type:=realsense|usb` forces one (on `camera.launch.py` or `robot.launch.py`).
  `video_device:=/dev/videoN` picks the webcam device.
- If no camera is plugged in, no driver starts.

`deck_bridge` streams whichever camera is running. The Deck's top bar shows `D405 · depth` or
`USB · <model>`. With a webcam the Depth view is skipped, and the app says why.

## USB webcam

Settings are in `config/usb_cam_params.yaml`: 640x480 YUYV at 30 fps. The MJPEG modes crashed
`usb_cam` (segfault) on the Anker C200. The webcam's microphone can be streamed to the Deck, see
[[Steam Deck App#robot-mic]].

## RealSense D405

`./setup.sh` installs `ros-jazzy-realsense2-camera` (with `librealsense2` and the `rs-*` tools) and
a udev rule, so the camera works without sudo. Plug it into a **USB 3** (blue) port.

```
ros2 launch spot_micro_camera camera.launch.py
```

| Launch argument | Effect |
|---|---|
| `serial_no:=<serial>` | open a specific camera (`rs-enumerate-devices -s`) |
| `pointcloud:=true` | also publish a coloured point cloud (~9% CPU on the Pi 5) |
| `colorize_depth:=true` | publish depth as a colour-mapped `rgb8` image instead of raw mm. **For viewing only.** |

Topics under `/spotmicro_cam/d405/`:

| Topic | Type |
|---|---|
| `color/image_raw` (+ `/compressed`) | `sensor_msgs/Image` RGB8 |
| `depth/image_rect_raw` (+ `/compressedDepth`) | `sensor_msgs/Image` 16UC1 mm (`rgb8` if colourised) |
| `color/camera_info`, `depth/camera_info` | `sensor_msgs/CameraInfo` |
| `depth/color/points` (`pointcloud:=true`) | `sensor_msgs/PointCloud2` |

TF frames are prefixed `d405_` (`d405_link`, `d405_color_optical_frame`, ...).

```
rs-enumerate-devices -s                                         # lists "RealSense D405"
ros2 topic hz /spotmicro_cam/d405/color/image_raw/compressed    # ~30 Hz
```

### Notes on `config/camera_params.yaml`

- **Colour and depth come from the same sensor.** The D405 has no separate RGB camera, so the
  setting is `depth_module.color_profile`, not `rgb_camera.color_profile`. All streams share one
  resolution.
- **640x480 @ 30 fps.** The camera also supports 848x480 up to 90 fps and 1280x720 up to 30 fps
  (`rs-enumerate-devices -c`).
- **Infrared streams are disabled on purpose.** By default the driver opens Infra 1/2 at 848x480.
  That conflicts with the 640x480 profile and you get *no frames at all*
  (`Frames didn't arrived within 5 seconds`). If you enable them, set a matching
  `depth_module.infra_profile`.
- **The point cloud filter is called `pointcloud__neon_` on ARM.** On the Pi, the documented
  `pointcloud.enable` is silently ignored. `camera.launch.py` sets both names.

### Viewing depth

Raw depth is 16-bit millimetres. The data is correct, but some viewers render it badly (in
Foxglove it looks like noise). Either:

- launch with `colorize_depth:=true` and use an Image panel on `depth/image_rect_raw`. The range
  and colour scheme are the driver's `colorizer.min_distance` / `max_distance` / `color_scheme`.
  Or:
- launch with `pointcloud:=true` and use a 3D panel on `depth/color/points`.

Don't subscribe to `depth/image_rect_raw/compressed` with colourising off. JPEG can't encode
16-bit, and you'll get `[16UC1] is not a color format`. Use `/compressedDepth` for raw depth.

Colour feed: see [[Viewing with Foxglove]].
