# Steam Deck App

`steamdeck_app/` is the native Rust + SDL2 app you drive the robot with. It shows the robot's
camera, depth, lidar and SLAM map, sends the Deck's controls back, and has menus for the robot's
live settings, tuning and calibration. To install it, see [[Installing the Deck App]].

- [The main screen](#the-main-screen)
- [Views](#views-l2--r2)
- [Starting, arming and driving](#starting-arming-and-driving)
- [Settings menu](#settings-menu-start-)
- [Controls screen](#controls-screen-view)
- [Tune & calibrate](#tune--calibrate-back-grips)
- [Auto nav and sentry](#auto-nav-and-sentry)
- [Connecting](#connecting) and [Wi-Fi setup over Bluetooth](#wi-fi-setup-over-bluetooth)
- [Robot side](#robot-side): how it talks to the robot, starting on boot, mic, shutting down, security

## The main screen

![The main screen, annotated](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_main_annotated.png)

1. **View tabs.** L2 / R2 move between Camera, Depth, Lidar and Map.
2. **Camera pill.** Which camera the robot has (USB webcam or RealSense). Grey if none.
3. **Gait pill.** `Gait off` (stack not running), `Disarmed` (running, servos limp), or `ARMED`.
   Mode pills such as `SENTRY` or `AUTO NAV` appear next to it.
4. **Robot + Link.** **Link** is the MQTT connection to the robot's broker. **Robot** means the
   robot's `deck_bridge` is answering. Both green = ready. A **Mic** pill shows while robot audio
   is playing.
5. **Status card.** An artificial horizon from the IMU, then roll / pitch / heading, the SLAM
   position, the nearest lidar return and its bearing, lidar and IMU rates, the Pi's temperature
   and load, the map size and age, and uptime.
6. **Minimap.** The live SLAM map with the robot as an arrow.
7. **Hint bar.** The buttons that matter right now. It changes with the mode (for example in
   sentry or calibration).
8. **Controller card.** Your sticks and triggers as the robot receives them. "No controller"
   means the app sees no gamepad; check the Steam controller layout.

Toasts (small pop-ups near the bottom) confirm each change or say why something was refused.

## Views (L2 / R2)

R2 goes to the next view, L2 to the previous one. In calibration mode the triggers pick the joint
instead, and in auto nav they zoom the map.

| Camera | Depth |
|---|---|
| ![Camera](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_camera.png) | ![Depth](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_depth.png) |
| The robot's camera, about 15 fps. | Colourised depth from a RealSense D405. With a plain webcam the app says there's no depth, and R2 skips this view. |

| Lidar | Map |
|---|---|
| ![Lidar](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_lidar.png) | ![Map](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_map.png) |
| The raw 360° scan around the robot, front up, with 1 m rings. Colour shows distance. | The full SLAM map, built as the robot moves. Save and load it from **☰ → Map**. |

The robot only streams what you're looking at. Camera and lidar subscriptions, and depth
colourising, only run while a Deck shows that view.

## Starting, arming and driving

![Leg names and stick directions](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/robot_top.png)

1. **Power on the robot.** On boot it starts only the Deck bridge: no sensors, nothing moves.
2. **Open the app.** Link and Robot turn green. The Gait pill says `Gait off`.
3. **Hold L1 + R1 for 3 s.** The robot starts its stack: lidar, IMU, camera, SLAM and the gait
   node. Video and the map appear, and the pill changes to `Disarmed`. Hold the chord again to
   stop the stack.
4. **Hold L3 + R3 (click both sticks) for 3 s** to **arm**. The legs power up one by one and the
   robot stands. The pill turns red: `ARMED`.
5. **Walk.** Left stick walks and strafes, right stick turns. Hold R1 / L1 to raise / lower the
   body. Let go of the sticks and it settles into a stand.
6. **B** at any time is the emergency stop: the servos go limp. Re-arm with L3 + R3. Losing the
   Deck's connection also makes the robot go limp.

Modes and tricks (sentry, auto nav, calibration, X tricks) are on [[Robot Modes]] and
[[Deck Controls]].

![Boot and mode flow](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/boot_flow.png)

## Settings menu (Start ☰)

![Settings menu](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_settings.png)

**☰** opens the drawer on the right, and **☰** again closes it. While it is open, the D-pad and A
only work the menu and are not sent to the robot.

| Button | Does |
|---|---|
| D-pad ↑ ↓ | select a row (wraps around) |
| D-pad ← → | change a number or option (hold to repeat) |
| A | flip a switch, cycle an option, or press a button row |

Changes reach the robot immediately. A value shows in yellow until the robot confirms it, and a
toast confirms or explains a refusal (for example, switching gait while walking). The text under
the list explains the selected row and its range. Button rows like **Shut down robot** or
**Wi-Fi setup over Bluetooth** need **A twice within 3 s**, so they can't be pressed by accident.

The robot sends the list (`src/spot_micro_deck/spot_micro_deck/settings.py`), so new parameters
don't need an app update. The app adds its own **Connection** section at the end, which is there
even when no robot is connected.

| Section | Settings |
|---|---|
| **Walk** | gait (crawl / crawl8 / trot), speed, step rate, stride, strafe stride, foot lift, turn rate, max reach, deadzone, settle speed |
| **Body** | height, R1/L1 height rate, front/rear foot placement, stance width |
| **Balance** | body sway, side-to-side / front-back sway, max sway, four-feet-down time, sway overlap |
| **Leveling** | IMU leveling, gain, max correction, roll/pitch trim, walking stabilisation and its tuning |
| **Sentry** | pose limits, tracking speed, tracking deadband |
| **Video** | frame cap, depth JPEG quality, depth colour range |
| **Audio** | robot mic, mic gain |
| **Map** | save map, load saved map, see [[Maps and Auto Nav]] |
| **Robot** | shut down robot |
| **Connection** | Wi-Fi setup over Bluetooth (the app's own row) |

Gait settings are `gait_node` parameters (`ros2 param set /gait_node <name> <value>` also works).
Changes made from the Deck are also written to `src/spot_micro_move/config/move_params.yaml`, so
they're used on the next launch. Gait rows are greyed out while the gait node isn't running.

## Controls screen (View)

![Controls screen](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_controls.png)

The **View** button (the small one left of the screen) shows every control and trick on one
screen. Press View again to close it. **A** on this screen opens the Tune screen, for Decks whose
back grips don't reach the app.

## Tune & calibrate (back grips)

Any **back grip** (L4, R4, L5, R5) opens the Tune screen, and pressing one again closes it. While
it is open, the robot only receives B (e-stop), L3+R3 (arm) and L1/R1 (stack / height). The
sticks only reach it during an autotune run, so touching a stick stops the run.

![Tune & calibrate](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_tune_home.png)

Pick a page with the D-pad and **A**. **Y** goes back.

### Auto-tune walking

![Auto-tune](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_tune_auto.png)

The robot walks a short test course: 1 m forward and back, two steps left and right, then half a
turn each way. It compares what it meant to do with what the IMU and lidar measured, and adjusts
odometry scale, body sway, turn sign and rate, and a straight-walking trim.

1. Put it on flat floor with about 1.4 m clear in front. The stack must be running (L1+R1) and
   the robot armed (L3+R3).
2. Press **A** to start. A again stops it. A stick, a tilt past the limit, or an obstacle closer
   than the safety distance also stops it.
3. The right column lists every change, old → new, as it is applied live.
4. At the end, **A keeps** the changes (saved to `move_params.yaml`), and **X reverts** them all.

### Calibrate servos

![Servo calibration](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_tune_servo.png)

Two-point calibration, one joint at a time. **Put the robot on a stand first** and arm it, then
press A to start. The grid has one cell per leg (Front left, Front right, Rear left, Rear right)
and joint (Hip, Thigh, Knee); the leg names are on the [top-view picture](#starting-arming-and-driving).

1. D-pad to a joint. It moves to its test angle. Press **A** to work on it.
2. **↑ ↓** move the joint. **← →** set the angle it *really* sits at (measure it).
3. **A** records a point. Record two points at different angles.
4. **X** applies the fit from the two points (offset and degrees-per-degree). **Y** goes back.
   On the grid, **X** clears a joint's points.
5. **Y** on the grid saves everything to `config/servo_calibration.yaml`.

The older in-mode calibration (Y + D-pad ↑) is described on [[Robot Modes]].

## Auto nav and sentry

### Auto nav (A A, armed)

![Auto nav](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_nav.png)

The screen becomes the map, with an `AUTO NAV` pill. Move the cursor with the right stick and
press **A**, or tap a spot on the touchscreen, and the robot plans a path and walks there. **X**
stops it, **Y** sets where the robot is on the map, ↑ / ↓ change speed, and L1/R1 and L2/R2
rotate and zoom. A A again leaves. Details: [[Maps and Auto Nav]].

### Sentry (Y Y, armed)

The feet stay planted and the sticks tilt and twist the body (`SENTRY` pill). On the camera
view, **tap or drag a box** on the touchscreen (or D-pad + A) to make the robot track that object
with its body. **X** stops tracking. Details: [Robot Modes → Sentry](Robot-Modes#sentry).

## Connecting

The app connects to the MQTT broker on the robot. Until it does, it says why in the middle of the
screen: the broker can't be reached (with the error), or the robot's bridge is offline. The
address comes from Launch Options, `~/.config/spotmicro-deck/host`, or `spotmicro.local`; see
[Which robot it connects to](Installing-the-Deck-App#which-robot-it-connects-to).

![Not connected](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_disconnected.png)

## Wi-Fi setup over Bluetooth

When the Deck and robot are on different Wi-Fi networks, or you don't know the robot's address,
the Deck can set it up over Bluetooth. It is in the settings menu, so it works **whether or not
the app is connected**, and it needs two presses so it can't start by accident:

1. Press **☰**. Scroll to the bottom, to **Connection → Wi-Fi setup over Bluetooth**. When
   nothing is connected it's the only row.
2. Press **A**, then **A again** within 3 s.
3. Progress shows in the middle of the screen. When it is done, the app saves the robot's IP and
   reconnects to it.

![Connection row in the settings menu](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_connection_menu.png)

![Wi-Fi setup over Bluetooth](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/wifi_bluetooth.png)

What happens:

- The app finds the robot by its Bluetooth name (`SpotMicro`) and pairs without a PIN.
- The robot reports its current Wi-Fi network and IP.
- **Same network as the Deck:** the app uses that IP. If it was already connected, you just get a
  ✓ toast and nothing changes.
- **Different network:** the app sends the Deck's network name and password. These come from
  NetworkManager, or from `~/.config/spotmicro-deck/wifi` (SSID on line 1, password on line 2).
  The robot joins it, and the app saves its new IP and reconnects to it (the app keeps running). If the robot was connected and
  armed, it goes limp when the old connection drops.

On the robot, `spotmicro-wifi-provision.service` runs `spot_micro_deck/wifi_provision.py` as root
(it needs BlueZ, which `setup.sh` installs). It adds joined networks to
`/etc/netplan/60-spotmicro-wifi.yaml` and removes a network again if joining fails, so a wrong
password can't leave the robot offline. **A new Deck can only pair within 10 minutes of the
robot booting, or while the robot has no Wi-Fi.** A Deck that has paired once can run the setup at
any time.

## Robot side

### How it talks to the robot

```
Steam Deck app ──MQTT──► Mosquitto broker (on the robot) ◄──► deck_bridge ◄──► ROS 2
```

![Architecture](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/architecture.png)

The Deck doesn't run ROS. Everything goes through an MQTT broker on the robot, and `deck_bridge`
(in `spot_micro_deck`) converts between MQTT and ROS topics. All topics and payloads are defined in
`src/spot_micro_deck/spot_micro_deck/protocol.py`.

`./setup.sh` installs Mosquitto (open to the LAN on port 1883) and the Python MQTT library. To
check the bridge from the robot:

```
mosquitto_sub -h localhost -t 'spotmicro/#' -v | cut -c1-120
ros2 topic echo /spotmicro_deck/joy
```

### Starting on boot

`setup.sh` installs and enables `spotmicro-deck.service`. On boot it runs `deck.launch.py`, which
starts `deck_bridge` and `stack_launcher`. It starts **no sensors and nothing that moves.**

With the Deck connected, **hold L1 + R1 for 3 s.** `stack_launcher` then runs
`full_stack.launch.py`: lidar, IMU, camera, SLAM and the gait node (disarmed). Hold the chord
again to stop it.

- Letting go of either button resets the 3 s. Holding past 3 s doesn't launch twice.
- It refuses to start if a `robot.launch.py` is already running, such as one you started by hand.
  The reason is logged in the journal.
- It only stops a stack it started itself. A hand-started one needs Ctrl-C.
- Stopping sends SIGINT, so the lidar motor stops cleanly. If the stack is stuck, it sends SIGTERM
  after 20 s and SIGKILL 5 s after that. The bridge keeps running.
- `robot.launch.py` doesn't start a second bridge while one is running. Two bridges would keep
  kicking each other off the broker, because they share a fixed client id.
- `sudo systemctl restart spotmicro-deck` also shuts down a Deck-launched stack cleanly.
- Logs: `journalctl -u spotmicro-deck -f`.

### Robot mic

**☰ → Audio → Robot mic** plays the webcam's microphone (the Anker C200's) on the Deck, as 16 kHz
mono mu-law (~130 kbit/s). **Mic gain** boosts a quiet mic. A "Mic" pill shows in the top bar
while audio is coming in. The bridge records with `ffmpeg`, so it needs the `audio` group. The
service unit adds it (`SupplementaryGroups=audio`). If your unit predates that line, run
`setup.sh` again. `audio_device` in `deck_params.yaml` selects a different mic (`auto` = first
USB mic).

### Shutting down

**☰ → Robot → Shut down robot**, then **A twice** within 3 s. The bridge runs
`sudo -n systemctl poweroff`, so its user needs passwordless sudo. It refuses while the robot is
armed, because the robot would drop. Disarm with L3+R3 first. Wait until the Pi's green LED stops
blinking (~20 s) before cutting power.

### Security

> ⚠️ `setup.sh` sets the broker to `allow_anonymous true`. Anyone on your network can watch the
> streams **and send controller input, and the gait node drives real servos.** Enable a
> password: the steps are in `src/spot_micro_deck/config/mosquitto-spotmicro.conf`, and both
> `deck_params.yaml` and the app (`--user` / `--password`) accept a username and password.

## Installing the app on the Deck

Moved to its own page: [[Installing the Deck App]].

## Wi-Fi bandwidth

Video needs roughly 6–7 Mbps. That worked over 2.4 GHz in testing, but it's close to the limit. If
video stutters, use 5 GHz, or lower `video_max_fps` / `jpeg_quality` in `deck_params.yaml`. Wi-Fi
power saving on the Deck can also add lag.
