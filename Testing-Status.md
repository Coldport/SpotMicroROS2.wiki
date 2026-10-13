# Testing Status

## Tested

**On the Pi** with the real lidar, IMU, D405 and SLAM running:

- the robot side end to end over MQTT: streams, view switching, joystick → `/joy`, and the
  last-will message that sends neutral input on disconnect
- the app's rendering of all four views and its not-connected screens, using SDL's dummy video
  driver and screenshots
- L2, stick and button logic and wire parsing, in unit tests (`cargo test`,
  `pytest src/spot_micro_deck/test`)

**On a real Steam Deck** (SteamOS 3.8, Desktop Mode, Wi-Fi), against the running robot stack:

- the x86_64 binary starts and SDL2 finds the controller
- L2 cycles all four views
- the app receives about 20 fps of camera or depth video, plus the map, scan and status

That run used the dummy video driver, so the output was checked with screenshots, not on the
Deck's screen.

## Not tested

- Gaming Mode itself and Steam Input layouts
- physical L2 and paddle presses (input was scripted)
- the GitHub workflow that builds the app
- the app's on-screen rendering on the Deck's GPU

Expect to adjust things the first time you try them.
