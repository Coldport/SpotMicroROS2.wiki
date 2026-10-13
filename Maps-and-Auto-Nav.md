# Maps and Auto Nav

## Saving and loading maps

**☰ → Map → Save map** (press A twice) saves the current SLAM map in `~/spotmicro_maps/` as
`map_<date>_<time>`. Each save has a map_server `.pgm`/`.yaml` and slam_toolbox's pose graph
(`.posegraph`/`.data`). `static_map.*` links to the newest save, and older saves are kept.

**☰ → Map → Load saved map** gives that pose graph back to slam_toolbox, so SLAM continues from it
instead of starting with an empty map. Before loading, put the robot where that map was started,
facing the same way. If it's somewhere else, use **Y** in auto nav to tell it where it is (below).

## Auto nav

Armed and in walk mode, double-tap **A**. The Deck switches to a map view that shows:

- the saved map in black on a light background
- walls added since the save, in blue
- lidar points, red when near and blue when far
- the robot, the planned path and the goal

| Input | In auto nav |
|---|---|
| right stick | move the cursor (pushing against the edge scrolls the map) |
| A | walk to the cursor (sent after a short delay, so A A doesn't set a goal) |
| tap the screen | walk to that spot |
| X | stop |
| Y | set the robot's position: A or tap its spot, then A or tap the direction it faces (Y or X cancels) |
| D-pad ↑ / ↓ | faster / slower (25% steps, 25–125% of `max_linear`) |
| L1 / R1 (hold) | rotate the map |
| L2 / R2 | zoom out / in |
| D-pad ← / → | re-centre on the robot |
| left stick | drive by hand: up/down walks, left/right turns (overrides the planner while pushed) |
| A A | leave auto nav |
| B | go limp |

## How it plans

![Nav pipeline](https://raw.githubusercontent.com/wiki/Coldport/SpotMicroROS2/images/nav_pipeline.png)

`nav_node` (in `spot_micro_move`, started with the gait node) works like this:

- It plans on the live SLAM map with **A\***. Walls are inflated by the robot's radius, and paths
  keep away from walls where there's room.
- It follows the path with **pure pursuit** and sends `cmd_vel` to gait_node, which turns it into
  strides.
- It only walks forward and turns, never sideways. If the path bends more than
  `turn_in_place_deg` (20°), it stops and turns on the spot until it's within `align_deg` (6°).
- It re-plans every 3 s. It stops if the lidar sees something just in front, and gives up after
  20 s blocked.
- Unexplored space counts as blocked (`allow_unknown`).
- At 100% speed it moves at `max_linear` = 0.08 m/s. The crawl manages about 0.1 m/s, which is the
  125% step. `speed_levels` sets the steps.
- Leaving auto nav, pressing B, disarming, or losing the Deck all stop it.

Tuning is in `src/spot_micro_move/config/nav_params.yaml`.

**Setting the robot's position** (Y) reloads the saved pose graph into slam_toolbox with the robot
at that pose (`START_AT_GIVEN_POSE`). slam_toolbox scan-matches around it, so the position only
needs to be roughly right. This needs a saved map, and it cancels any current goal.

## Before relying on it

1. Check that a positive turn command turns the robot **left**. If it doesn't, flip
   `cmd_vel_turn_sign` in `move_params.yaml`.
2. Calibrate `odom_scale`: walk a measured distance and compare. It sets both the odometry and how
   far a `cmd_vel` makes the robot walk.

`spotmicro-deck --demo-nav` shows the auto-nav view with a simulated robot. No robot connection is
needed.
