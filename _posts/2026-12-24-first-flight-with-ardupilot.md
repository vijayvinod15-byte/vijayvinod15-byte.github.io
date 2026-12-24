---
layout: post
title: First flight with ArduPilot
---

Gazebo can spin the propellers, but something has to decide how fast. On a real drone, that's the flight controller. In this post, I connect my simulated F450 to ArduPilot, the same software that will run on the real one, and it takes off for the first time.

<video controls muted playsinline preload="none" poster="/images/01-takeoff-and-landing.jpg" width="768" height="832" src="/videos/01-takeoff-and-landing.mp4"></video>

## How ArduPilot and Gazebo talk

When ArduPilot runs on a laptop instead of a real flight controller, it's called **SITL**, short for software in the loop. It's the real ArduPilot code. Only the sensors and motors are fake.

![How QGroundControl, ArduPilot, Gazebo and ROS 2 work together](/assets/images/four-programs.png)

They take turns, many times a second:

1. Gazebo sends what the sensors feel: tilt, speed and height.
2. ArduPilot works out what to do and sends back a speed for each motor.
3. Gazebo spins the propellers, moves the drone a tiny step and starts again.

The **ArduPilotPlugin** at the end of my drone's model file does this. It tells Gazebo which joint is which motor, and how a motor command turns into propeller speed.

## Install ArduPilot

I followed ArduPilot's own guides, which install everything into one folder:

- [ROS 2 with ArduPilot](https://ardupilot.org/dev/docs/ros2.html)
- [ROS 2 with Gazebo](https://ardupilot.org/dev/docs/ros2-gazebo.html)

The build takes a while. When it finishes, test it with their example drone before you try your own.

## Describe my drone to ArduPilot

ArduPilot needs to know what kind of drone it flies. I keep my settings in one file, `params/f450.parm`:

| Setting | Value | What it means |
|---|---|---|
| `FRAME_CLASS` | 1 | A drone with four motors |
| `FRAME_TYPE` | 1 | Arms in an X shape |
| `MOT_PWM_MIN`, `MOT_PWM_MAX` | 1100, 1900 | The motor signal range, like the real speed controllers |
| `MOT_THST_HOVER` | 0.45 | About how hard the motors work to hover, a first guess |
| `BATT_CAPACITY` | 5200 | A 3-cell 5200 mAh battery |
| `PILOT_TKO_ALT_M` | 1.2 | Take off to 1.2 m |

The last one matters indoors. QGroundControl won't let you take off lower than this setting, and without it the lowest is 10 ft, about 3 m. My room is only 2.5 m high.

Then I start ArduPilot with my settings on top of the normal copter settings:

```bash
arducopter --model JSON \
  --serial0 udpclient:127.0.0.1:14550 \
  --defaults copter.parm,f450.parm
```

`--model JSON` tells it to talk to Gazebo. `--serial0` sends its messages to QGroundControl on the same laptop. My [start script](https://github.com/vijayvinod15-byte/slam-quad/blob/main/scripts/start-ardupilot.sh) adds the full paths.

## Fly with QGroundControl

[QGroundControl](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html) is the remote control on the laptop. On Ubuntu, it's one AppImage file:

```bash
chmod +x ~/Downloads/QGroundControl-x86_64.AppImage
~/Downloads/QGroundControl-x86_64.AppImage
```

Run it in a normal laptop window, not inside a container. It finds ArduPilot by itself.

To fly:

1. Start Gazebo, then ArduPilot, then QGroundControl.
2. Wait until QGroundControl says the drone is ready to fly.
3. Click **Takeoff**, slide to confirm, and the drone rises to 1.2 m.
4. Click **Land** to bring it down.

## Set your own home location

The simulator starts at ArduPilot's test field in Australia. To start somewhere else, give ArduPilot a home location: latitude, longitude, height above sea level and the direction the drone faces.

As an example, this starts at the Eiffel Tower in Paris, facing east:

```bash
arducopter --model JSON --home 48.8584,2.2945,35,90 ...
```

Use your own place if you like. If you share your files online, keep your home location in a separate file that you don't upload. My start script reads it from a file outside the project folder.

## Use the sensors, like a real drone

By default, this ArduPilot simulator cheats. It knows exactly where the drone is, so it never makes the mistakes a real drone makes. To test properly, make ArduPilot work out its position from the sensors:

```
AHRS_EKF_TYPE   3
```

After this change, ArduPilot needs a short time after starting to trust its sensors. If you arm the drone too early, it refuses or disarms again. Wait until it says it's ready to fly.

## Next: flying without GPS

It flies, but it still uses the simulated GPS to know where it is. Indoors, GPS doesn't work. In the [next post](/2026/12/24/flying-and-mapping-without-gps.html), I turn GPS off, map the room and teach the drone to stop before walls.
