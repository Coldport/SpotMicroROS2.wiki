# Robot Modes

![Boot and mode flow](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/boot_flow.png)

## Arming

`gait_node` (in `spot_micro_move`) opens the PCA9685 I2C bus as soon as it starts. It has **no
dry-run mode**, but it starts **disarmed**: no servo is commanded.

- **Arm:** hold **L3 + R3** (click both sticks) for 3 s. The legs power up one at a time
  (`arm_leg_stagger_s`, 0.4 s apart) to limit the current surge. A small jiggle confirms arming.
- **Disarm** (servos go limp): hold L3 + R3 again, press **B**, lose the Deck connection, or let
  `/joy` go quiet for longer than `joy_timeout_s`. After any of these you need the full 3 s hold to
  arm again.

The Deck's top bar shows `ARMED` while the servos are driven.

## Walk

Once armed, the sticks drive the robot directly: left stick to walk and strafe, right stick X to
turn. Centring the sticks lowers each foot to a stand at no more than `settle_speed` mm/s. Hold
R1 / L1 to raise / lower the body.

- **Crawl** (default) lifts one leg at a time (RL → FL → RR → FR), so three feet are always down.
  Before each lift, the body slides toward the middle of the three planted feet.
- **Trot** moves diagonal pairs. You can only switch gait while the robot isn't walking.

All parameters are in `src/spot_micro_move/config/move_params.yaml` and are documented in the
docstring at the top of `gait_node.py`. Most can be changed live from the Deck's settings menu.

### Walking stabilisation (IMU)

With **IMU leveling** and **Stabilise while walking** both on (the default), the robot uses the IMU
while walking:

- a fast tilt correction on the planted feet, from tilt and gyro rate
- the body leans away from the side it's tipping toward
- the steps slow down when it tips a lot
- with the turn stick centred, it holds the IMU heading so it walks straight

If it corrects in the wrong direction, flip `cmd_vel_turn_sign` (shared with auto nav). The
parameters are `walk_*` in `move_params.yaml`.

## Sentry

Double-tap **Y** to enter sentry (double-tap again to leave). The feet stay planted and the sticks
pose the body:

| Input | Effect |
|---|---|
| left stick X | roll |
| left stick Y | pitch |
| right stick X | yaw |
| R1 / L1 | height |

The pose limits are under *Sentry* in the settings menu.

**Object tracking:** on the camera view, drag a box around something (a tap makes a box the size
of the reticle). Or move the reticle with the **D-pad** and press **A**. `track_node` (OpenCV CSRT,
`config/track_params.yaml`) follows the object in the colour stream, and the body yaws and pitches
to keep it centred, within the sentry limits. Roll stays on the left stick. If it loses the target,
the body holds still while it keeps searching for 5 s. **X** stops tracking, and leaving sentry
stops it too. *Tracking speed* and *Tracking deadband* are under *Sentry* in the settings menu.

## Servo calibration

Hold **Y + D-pad ↑** for 3 s to enter calibration (hold again to leave). Every foot goes to the IK
`calib_pose` (default `0, 0, 120`: feet under the shoulders, the pose the offsets were verified
at), with no stance, trim or leveling applied.

| Input | Effect |
|---|---|
| L1 / R1 | select leg |
| L2 / R2 | select joint (L2 doesn't change the view in this mode) |
| D-pad ↑ / ↓ | offset ±1° |
| D-pad → / ← | offset ±0.25° (hold to repeat) |
| **A** | angle test (below) |

Changes apply immediately. Leaving the mode, disarming, or pressing B writes them to
`config/servo_calibration.yaml`. `servo_calibration.txt` isn't updated, so the two files can
differ. While the settings menu is open, the D-pad and A only drive the menu.

**Angle test:** press **A** to send the selected joint to a set servo angle. It starts at the angle
IK gives in the calibration pose, for example 90 for a hip. Right stick up/down changes the angle
by 5°, and right/left by 1°. Then adjust the offset with the D-pad until the joint physically sits
at that angle (square it against the body). Press **A** again to return. This is easiest with the
robot on a stand, because moving one joint tips it.

## Tricks

In walk mode, **X** plays a scripted move from `src/spot_micro_move/spot_micro_move/tricks.py`. The
robot moves to its stand pose first and returns to walk mode when the trick ends. Press **X** again
to stop early, or **B** to go limp.

| Input | Trick |
|---|---|
| X once | butt shake |
| X twice | dance (~9 s) |
| X three times | push-ups |
| X held + D-pad ↑ | handshake (front-right paw) |
| X held + D-pad ↓ | sit |
| X held + D-pad ← | play bow |
| X held + D-pad → | pee (rear-left leg up) |

Before a paw leaves the ground, the body shifts over the other three feet. The button mapping is
`trick_taps` / `trick_dpad` in `move_params.yaml`. To add a trick, write a keyframe function in
`tricks.py` and add it to `TRICKS`.
