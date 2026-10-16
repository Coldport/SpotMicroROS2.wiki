# Deck Controls

![Steam Deck controls](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/deck_controls.png)

## Global

| Input | Action |
|---|---|
| **R2 / L2** | next / previous view: camera → depth → lidar → map |
| **Start ☰** | settings menu (D-pad ↑↓ select, ←→ change, A toggle), see [[Steam Deck App]] |
| **View** | show every control and trick on one screen |
| **L4 / R4 / L5 / R5** (back grips) | Tune & calibrate screen: auto-tune and servo calibration |
| **☰ → Connection → Wi-Fi setup over Bluetooth**, A × 2 | put the robot on the Deck's Wi-Fi, connected or not ([details](Steam-Deck-App#wi-fi-setup-over-bluetooth)) |
| **☰ → App → Exit app**, A × 2 | close the app and return to Steam (the robot stays on and stops moving) |
| **L1 + R1** held 3 s | start / stop the robot stack ([[Steam Deck App#starting-on-boot]]) |
| **L3 + R3** held 3 s | **arm / disarm** the gait node ([[Robot Modes]]) |
| **B** | e-stop: go limp (disarm) |
| **Y + D-pad ↓** held 1 s | zero the IMU ([[IMU]]) |
| **Y + D-pad ←** held 1 s | IMU axis calibration ([[IMU]]) |

X no longer starts the Bluetooth Wi-Fi setup. It is only a menu row now, so it can't be started
by accident while you use X for tricks.

Keyboard equivalents in the app (for testing on a PC): Tab/Space = R2, Backspace = L2, M = menu,
H = controls screen, T = Tune screen, arrows and Enter, X = X, Y/P = Y, Esc quits.

## Armed, walk mode

| Input | Action |
|---|---|
| left stick | walk forward/back and strafe |
| right stick X | turn |
| R1 / L1 (hold) | raise / lower the body |
| sticks centred | settle into a stand at the current height |
| **Y Y** | sentry mode |
| **Y + D-pad ↑** held 3 s | servo calibration mode |
| **A A** | auto nav ([[Maps and Auto Nav]]) |
| **X** (tap 1–3×, or hold + D-pad) | tricks |

Sentry, calibration and trick controls are on [[Robot Modes]]. Auto-nav controls are on
[[Maps and Auto Nav]].

## What the robot receives: `/spotmicro_deck/joy`

Every button is published as **`/spotmicro_deck/joy`** (`sensor_msgs/Joy`, ~30 Hz, frame `deck`).
If the Deck disconnects or goes quiet for 0.5 s, it publishes all zeros.
`/spotmicro_deck/connected` (`std_msgs/Bool`) says whether a Deck is connected.

| `axes[i]` | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| | left X | left Y | right X | right Y | L2 | R2 |

Sticks range from −1 to 1, with **left and up positive** (the ROS convention). Triggers range from
0 to 1, where 0 is released. This is *not* the inverted −1..1 of ROS's xbox joy driver.

| `buttons[i]` | | `buttons[i]` | |
|---|---|---|---|
| 0 | a | 11 | dpad_up |
| 1 | b | 12 | dpad_down |
| 2 | x | 13 | dpad_left |
| 3 | y | 14 | dpad_right |
| 4 | l1 | 15 | paddle1 (R4) |
| 5 | r1 | 16 | paddle2 (L4) |
| 6 | back | 17 | paddle3 (R5) |
| 7 | start | 18 | paddle4 (L5) |
| 8 | guide | 19 | l2 (digital) |
| 9 | l3 | 20 | r2 (digital) |
| 10 | r3 | | |

The paddles are the Deck's back buttons. SDL's P1/P2 are the right/left upper ones (R4/L4), and
P3/P4 are the right/left lower ones (R5/L5). The names match
`src/spot_micro_deck/spot_micro_deck/protocol.py`.
