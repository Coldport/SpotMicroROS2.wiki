# Installing the Deck App

The app is one native program, `spotmicro-deck` (Rust + SDL2). It needs no Python or runtime on
the Deck and works in Gaming Mode. Set up the robot first ([[Setup]]).

![Installation at a glance](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/install_flow.png)

There are two ways to install it:

| Route | When to use it |
|---|---|
| **A. Prebuilt installer.** Copy `steamdeck_app/dist/spotmicro-deck-setup.sh` to the Deck and run it. | First install, a new Deck, or after a SteamOS reset. No build tools needed. |
| **B. Build and push.** Run `./deploy.sh --push` on the Pi. | You changed the app's code, or want the latest build. |

Both routes end with the same files on the Deck, so you can switch between them later.

## Before you start: on the Deck

You need a terminal on the Deck for route A, and SSH for route B.

1. Hold the **power button → Switch to Desktop**.
2. Open **Konsole** (application launcher → System → Konsole).
3. If you have never set a password for the `deck` user, set one now. Type `passwd` and choose a
   password. `sudo` and SSH both need it.
4. **Route B only:** turn on SSH and find the Deck's IP.
   ```bash
   sudo systemctl enable --now sshd
   ip -4 addr show wlan0 | grep inet        # e.g. 192.168.1.192
   ```
5. Note the **robot's IP** (from the robot: `ip -4 addr show wlan0`). If you don't know it yet,
   leave it out. You can find it later with [Wi-Fi setup over Bluetooth](Steam-Deck-App#wi-fi-setup-over-bluetooth).

## Route A: prebuilt installer

The repo already contains a ready installer, `steamdeck_app/dist/spotmicro-deck-setup.sh`. It
holds the program and its install script in one file.

1. Get the file onto the Deck. Any of these works:
   - download it from GitHub in the Deck's browser (open the file, then **Download raw file**), or
   - copy it with a USB stick, or
   - from the Pi: `scp steamdeck_app/dist/spotmicro-deck-setup.sh deck@<deck-ip>:~/`
2. In Konsole, in the folder where the file is:
   ```bash
   bash spotmicro-deck-setup.sh 192.168.1.185      # your robot's IP
   ```
   It installs the app to `~/spotmicro-deck`, saves the robot address in
   `~/.config/spotmicro-deck/host`, and adds a SpotMicro launcher to the application menu.
   If you leave out the IP, it keeps the address already saved. On a first install that is the
   default built into the installer (`192.168.1.185`).
3. Continue with [Add it to Steam](#add-it-to-steam).

## Route B: build on the Pi and push

The Deck is x86_64 and the Pi is aarch64, so the app is **cross-compiled** on the Pi. (Building
on the Deck doesn't work out of the box: SteamOS has no compiler or SDL2 headers, and its system
partition is read-only.) Any x86_64 or aarch64 Linux PC works too.

1. Install Rust on the build machine, once:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   source ~/.cargo/env
   ```
   The build script adds the `x86_64-unknown-linux-gnu` target itself. It also downloads Zig
   (checksum-verified, cached in `~/.cache/spotmicro-zig`) to use as the linker.
2. Build, package and install:
   ```bash
   cd SpotMicroROS2/steamdeck_app
   ./deploy.sh --push deck@192.168.1.192          # your Deck's IP
   ```
   It asks for the Deck's password (the one you set with `passwd`) once or twice. The first
   time, it copies the Deck's own `libSDL2` to link against and caches it in
   `~/.cache/spotmicro-deck/`. Then it builds, writes `dist/spotmicro-deck-setup.sh`, copies it
   to the Deck and runs it there.
   - `ROBOT_HOST=<robot-ip> ./deploy.sh --push ...` sets the robot address on a first install.
   - `./deploy.sh` without `--push` only builds and packages. It skips the build if `src/` and
     `assets/` haven't changed. `--rebuild` forces a build.
   - `dist/` is tracked in git. Commit it after a deploy you want others (and route A) to get.
3. Continue with [Add it to Steam](#add-it-to-steam).

Under the hood `deploy.sh` calls `cross_build_x86_64.sh`, which you can also run by hand:

```bash
ssh deck@<deck-ip> 'cat /usr/lib/libSDL2-2.0.so.0' > libSDL2-2.0.so.0
./cross_build_x86_64.sh ../libSDL2-2.0.so.0
# -> target/x86_64-unknown-linux-gnu/release/spotmicro-deck
```

Alternatives: `steamdeck_app/build.sh` on an x86_64 PC with Rust and `libsdl2-dev`, or the
`.github/workflows/steamdeck-app.yml` workflow (untested).

## Add it to Steam

Do this once, in Desktop Mode:

1. Open **Steam**, then **Games → Add a Non-Steam Game to My Library…**
2. Tick **SpotMicro** and press **Add Selected Programs**.
3. In the library, open SpotMicro's **⚙ → Properties → Controller** and choose a **Gamepad**
   layout (for example "Gamepad with Joystick Trackpad"). With a Keyboard/Mouse layout the
   triggers and the back grips don't reach the app.
4. Optional: in **Properties → Launch Options**, add `--host <robot-ip>` to pin the robot
   address there.
5. Optional: the repo ships Steam artwork in `steamdeck_app/assets/steam/` (cover, hero, logo,
   icon). Set it with **right-click → Manage → Set custom artwork**.
6. Switch back to Gaming Mode (desktop shortcut **Return to Gaming Mode**).

## First launch

1. Make sure the robot is on and on the same Wi-Fi as the Deck.
2. Start **SpotMicro** from the library. Within a few seconds the **Link** and **Robot** pills in
   the top-right turn green.
3. If it says **Connecting to …** instead, either the address is wrong or the two are on
   different networks. Press **☰** and run **Connection → Wi-Fi setup over Bluetooth**
   (A, then A again). See [Wi-Fi setup over Bluetooth](Steam-Deck-App#wi-fi-setup-over-bluetooth).

![Not connected](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/app_disconnected.png)

From here, [[Steam Deck App]] explains the screen and every menu, and [[Deck Controls]] lists
every button.

## Updating

- **Route A:** copy the new `spotmicro-deck-setup.sh` over and run `bash spotmicro-deck-setup.sh`
  again (no IP needed; the saved address is kept).
- **Route B:** `./deploy.sh --push deck@<deck-ip>` again.

It is safe to update while the app is open. The new build is used the next time it starts. The
installer also updates `~/Documents/steamdeck_app/spotmicro-deck` if an older Steam shortcut
points there.

## Which robot it connects to

The app looks for the robot address in this order:

1. `--host HOST[:PORT]` in Launch Options
2. the `SPOTDECK_HOST` environment variable
3. `~/.config/spotmicro-deck/host`, written by the installer and by Wi-Fi setup over Bluetooth
4. `spotmicro.local`. This may not resolve from the Deck, so an IP is safer.

Other options: `--port`, `--user` / `--password` (if the broker has a password, see
[Security](Steam-Deck-App#security)), `--prefix`, `--windowed`. `--demo-nav` shows the auto-nav
view with a simulated robot, without connecting to anything. `--bt-setup` starts Wi-Fi setup over Bluetooth at launch, which is
handy for testing it from a terminal.

## Taking screenshots

The app can save a PNG of itself, which is how the pictures on this wiki were made:

```bash
SDL_VIDEODRIVER=offscreen ./spotmicro-deck --host <robot-ip> --view lidar --screenshot lidar.png
```

`--view color|depth|lidar|map`, `--menu`, `--controls` and `--tune home|auto|servo` pick the
screen. `--screenshot-after N` waits N seconds first (default 8).

## Problems

| Symptom | Fix |
|---|---|
| `ssh: connect to host … port 22: Connection refused` | `sudo systemctl enable --now sshd` on the Deck. |
| `Permission denied (publickey,password)` | Set a password with `passwd` on the Deck first. |
| SpotMicro isn't in the "Add a Non-Steam Game" list | Run the installer again, then restart Steam. |
| L2/R2 or the back grips do nothing | Set the controller layout to a **Gamepad** template. |
| Stuck on "Connecting to …" | Wrong address or a different network. Use Wi-Fi setup over Bluetooth, or fix `~/.config/spotmicro-deck/host`. |
| "Robot offline" | The broker is reachable but `deck_bridge` isn't running: `journalctl -u spotmicro-deck -f` on the robot. |
| Bluetooth setup: "No SpotMicro found" | A new Deck can only pair in the robot's first 10 minutes after boot, or while it has no Wi-Fi. Reboot the robot and try again. |
