# IMU (Adafruit BNO055)

`src/spot_micro_imu` is a custom driver for the
[Adafruit BNO055 breakout](https://www.adafruit.com/product/2472) on I2C. The BNO055 fuses its
accelerometer, gyro and magnetometer on board. The node polls the fused output and republishes it
in the robot's **body frame** (x forward, y left, z up).

`spot_micro_imu/bno055.py` reads the chip's registers directly with `smbus2`. It doesn't use
Adafruit's Blinka stack, because ROS nodes run under the system `python3` and can't import
packages that are only in the venv.

## Wiring

The IMU shares the I2C bus with the PCA9685 servo board.

| BNO055 | Pi |
|---|---|
| Vin | 3V3 |
| GND | GND |
| SDA | SDA (GPIO2) |
| SCL | SCL (GPIO3) |

The default address is `0x28`. To use `0x29`, pull `ADR` high and set `i2c_address: 41` in
`src/spot_micro_imu/config/imu_params.yaml`.

## Launch and topics

```
ros2 launch spot_micro_imu imu.launch.py
```

| Topic | Type |
|---|---|
| `/spotmicro_imu/imu/data` | `sensor_msgs/Imu`: orientation, angular velocity, linear accel (gravity removed) |
| `/spotmicro_imu/imu/mag` | `sensor_msgs/MagneticField` (tesla) |
| `/spotmicro_imu/imu/temperature` | `sensor_msgs/Temperature` |

```
i2cdetect -y 1                          # BNO055 at 0x28
ros2 topic hz /spotmicro_imu/imu/data
```

## Sensor self-calibration

After power-up the BNO055 has to calibrate itself before its orientation is accurate. The node
logs `sys`/`gyro`/`accel`/`mag` status (each 0–3) every 5 s until all four reach 3:

- **Gyro and accel:** hold it still, then turn it through a few orientations.
- **Magnetometer:** move it slowly in a figure-8, away from metal and motors.

## Zero and axis calibration (from the Deck)

Both are done by the IMU node. It saves the result in `imu_params.yaml` (`mount_quaternion`,
`yaw_offset_deg`), so leveling, the Deck readout and everything else reading
`/spotmicro_imu/imu/data` use the same values. The Deck shows a toast with the result.

- **Zero:** hold **Y + D-pad ↓** for 1 s (armed or not), with the robot still on flat ground. The
  current attitude becomes level and the current heading becomes yaw 0. This replaces
  gait_node's `level_trim_roll` / `level_trim_pitch`, so leave those at 0.
- **Axis calibration:** hold **Y + D-pad ←** for 1 s (do it again, or press B, to cancel). Use this
  when the IMU is mounted so that roll and pitch come out swapped or flipped. It works like a
  drone's accelerometer calibration. The Deck asks for five poses: **level**, **left side down**,
  **right side down**, **nose down**, **nose up**. It records gravity in each. The side tilts give
  the forward axis and the nose tilts give the sideways axis. The two axes are checked against
  each other, so a pose done the wrong way round is caught and you're asked to redo it.
  - *Disarmed, by hand:* tip the robot about 20°. The card shows a live tilt gauge (12° needed) and
    a hold-still bar. A pose records after ~1 s of stillness, and only if it's 12° away from every
    pose already recorded. Each step times out after 60 s.
  - *Armed:* the robot tilts itself `imu_calib_roll_deg` (15°) each way on flat ground.

  Calibration also zeroes the IMU. Afterwards, leave `imu_roll_sign`, `imu_pitch_sign` and
  `imu_swap_roll_pitch` at their defaults.

## Viewing

In Foxglove ([[Viewing with Foxglove]]), use a **Raw Messages** panel on `/spotmicro_imu/imu/data`,
or a **Plot** panel for single fields such as `angular_velocity.z`.

## Fixed covariances

The BNO055 doesn't report per-sample uncertainty, so `bno055_node.py` publishes fixed placeholder
covariances, roughly sized from the datasheet's noise figures. Tune or replace them before feeding
the IMU into an EKF such as `robot_localization`.
