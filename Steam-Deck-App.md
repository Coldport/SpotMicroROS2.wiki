# Steam Deck App

`steamdeck_app/` is a native Rust + SDL2 app for the Steam Deck. It has no Python and no runtime to
install, and it works in Gaming Mode.

- The main display is the robot's camera, with status readouts and a SLAM **minimap** in the
  lower-left corner.
- **L2 cycles the main view:** camera → depth → lidar → map.
- The top bar shows the link, the robot, the gait state (`Gait off` / `Disarmed` / `ARMED`), and
  which camera the robot has.
- It sends the Deck's controller input back to the robot. See [[Deck Controls]].

## How it talks to the robot

```
Steam Deck app ──MQTT──► Mosquitto broker (on the robot) ◄──► deck_bridge ◄──► ROS 2
```

![Architecture](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/architecture.png)

The Deck doesn't run ROS. Everything goes through an MQTT broker on the robot, and `deck_bridge`
(in `spot_micro_deck`) converts between MQTT and ROS topics. All topics and payloads are defined in
`src/spot_micro_deck/spot_micro_deck/protocol.py`. Camera and lidar subscriptions, and depth
colourising, only run while a Deck is connected and showing that view.

## Settings menu (Start ☰)

D-pad ↑↓ selects a setting, ←→ changes it (hold to repeat), and A toggles switches. Changes reach
the robot immediately. A toast confirms each change, or says why it was refused (for example,
switching gait while walking). The robot sends the list
(`src/spot_micro_deck/spot_micro_deck/settings.py`), so new parameters don't need an app update.

| Section | Settings |
|---|---|
| **Walk** | gait (crawl/trot), speed, step rate, stride, strafe stride, foot lift, turn rate, max reach, deadzone, settle speed |
| **Body** | height, R1/L1 height rate, front/rear foot placement, stance width |
| **Balance** | body sway, side-to-side / front-back sway, max sway, four-feet-down time, sway overlap |
| **Leveling** | IMU leveling, gain, max correction, roll/pitch trim, walking stabilisation and its tuning |
| **Sentry** | pose limits, tracking speed, tracking deadband |
| **Video** | frame cap, depth JPEG quality, depth colour range |
| **Audio** | robot mic, mic gain |
| **Map** | save map, load saved map, see [[Maps and Auto Nav]] |
| **Robot** | shut down robot |

Gait settings are `gait_node` parameters (`ros2 param set /gait_node <name> <value>` also works).
Changes made from the Deck are also written to `src/spot_micro_move/config/move_params.yaml`, so
they're used on the next launch. Gait rows are greyed out while the gait node isn't running.

## Robot side

`./setup.sh` installs Mosquitto (open to the LAN on port 1883) and the Python MQTT library. To
check the bridge from the robot:

```
mosquitto_sub -h localhost -t 'spotmicro/#' -v | cut -c1-120
ros2 topic echo /spotmicro_deck/joy
```

### Starting on boot

![Boot and mode flow](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/boot_flow.png)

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
> streams **and send controller input, and the gait node now drives real servos.** Enable a
> password: the steps are in `src/spot_micro_deck/config/mosquitto-spotmicro.conf`, and both
> `deck_params.yaml` and the app accept a username and password.

## Wi-Fi setup over Bluetooth

If the Deck can't reach the robot, the "Connecting to …" screen offers **X: set it up over
Bluetooth**. The app finds the robot by its Bluetooth name (`SpotMicro`), pairs without a PIN, and
asks for the robot's Wi-Fi.

- If they're on the same network, the app uses the IP the robot reports.
- If not, it sends the Deck's network name and password. These come from NetworkManager, or from
  `~/.config/spotmicro-deck/wifi` (SSID on line 1, password on line 2). The robot joins that
  network, and the app saves the robot's new IP and restarts.

On the robot, `spotmicro-wifi-provision.service` runs `spot_micro_deck/wifi_provision.py` as root
(it needs BlueZ, which `setup.sh` installs). It adds joined networks to
`/etc/netplan/60-spotmicro-wifi.yaml`, and removes a network again if joining fails, so a wrong
password can't leave the robot offline. New devices can only pair within 10 minutes of boot or
while the robot has no Wi-Fi. A Deck that's already paired can connect at any time.

## Installing the app on the Deck

The Deck is x86_64, so a build made on the Pi (aarch64) won't run on it. Building on the Deck
itself doesn't work out of the box either: SteamOS has no C compiler, `pkg-config` or SDL2 headers,
and its root filesystem is read-only. Cross-compile on the Pi (or any Linux machine) instead.

### Day to day: `deploy.sh`

```
cd steamdeck_app
./deploy.sh                        # build if src/ or assets/ changed, then package
./deploy.sh --push                 # ...and install on deck@192.168.1.192 (asks for the ssh password)
./deploy.sh --push deck@<ip>       # a different Deck; --rebuild forces a build
```

It keeps the Deck's SDL2 in `~/.cache/spotmicro-deck/` after fetching it once. It produces one
self-contained installer, `steamdeck_app/dist/spotmicro-deck-setup.sh` (plus a `.sha256`). `dist/`
is tracked in git, so commit it after a deploy you want to keep.

To reinstall without building (a new Deck, or after a SteamOS reset), copy that file over and run
`bash spotmicro-deck-setup.sh [robot-ip]`. If you leave out the IP, it keeps the robot address
already set. It also updates `~/Documents/steamdeck_app/spotmicro-deck` if a Steam shortcut points
there. It's safe to run while the app is open; the new build is used on the next launch.

### Under the hood: `cross_build_x86_64.sh`

This script downloads Zig (checksum-verified, cached in `~/.cache/spotmicro-zig`) to use as the
linker, and links against a copy of the Deck's own SDL2:

```
ssh deck@<deck-ip> 'cat /usr/lib/libSDL2-2.0.so.0' > libSDL2-2.0.so.0
cd steamdeck_app && ./cross_build_x86_64.sh ../libSDL2-2.0.so.0
# -> target/x86_64-unknown-linux-gnu/release/spotmicro-deck
```

Alternatives: `.github/workflows/steamdeck-app.yml` builds on push (untested), or run
`steamdeck_app/build.sh` on an x86_64 PC with Rust and `libsdl2-dev`.

### Manual install and adding it to Steam

Copy `spotmicro-deck` and `install_on_deck.sh` to the Deck. In a Desktop Mode terminal, run
`./install_on_deck.sh <robot-ip>`. Then in Steam: **Games → Add a Non-Steam Game to My Library →
SpotMicro**. If L2 does nothing, set the game's controller layout to a **Gamepad** template, not
Keyboard/Mouse.

### Which robot it connects to

The app looks for the robot address in this order:

1. `--host` in Launch Options
2. `$SPOTDECK_HOST`
3. `~/.config/spotmicro-deck/host`
4. `spotmicro.local`, which may not resolve from the Deck, so an IP is safer

Other options: `--port`, `--user`, `--password`, `--prefix`, `--windowed`. `--demo-nav` shows the
auto-nav view with a simulated robot. Until it connects, the app shows why (broker unreachable plus
the error, or robot offline).

## Wi-Fi bandwidth

Video needs roughly 6–7 Mbps. That worked over 2.4 GHz in testing, but it's close to the limit. If
video stutters, use 5 GHz, or lower `video_max_fps` / `jpeg_quality` in `deck_params.yaml`. Wi-Fi
power saving on the Deck can also add lag.
