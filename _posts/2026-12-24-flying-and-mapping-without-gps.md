---
layout: post
title: Flying and mapping without GPS
---

This is the part I built the whole project for. Indoors, GPS signals are weak or missing, so the drone has to find its way with its own sensors. In this post, my F450 flies without GPS, draws a map of the room and stops before it hits a wall.

<video controls muted playsinline preload="none" poster="/images/02-making-the-map.jpg" width="1280" height="948" src="/videos/02-making-the-map.mp4"></video>

*The map growing as the drone flies around the room, 5 times faster than real time.*

## Turn GPS off

My settings for flying without GPS are in a second file, `params/no-gps.parm`, which loads after the first one:

| Setting | Value | What it means |
|---|---|---|
| `GPS1_TYPE` | 0 | No GPS |
| `FLOW_TYPE` | 10 | Optical flow camera, simulated |
| `EK3_SRC1_VELXY` | 5 | Sideways speed comes from optical flow |
| `EK3_SRC1_POSZ` | 1 | Height comes from the barometer |
| `AHRS_ORIGIN_LAT`, `_LON`, `_ALT` | ArduPilot's test field | Where on Earth the room is |

Without GPS, the drone can't know where on Earth it is, so I tell it. The value doesn't have to be exact. It only has to be the same each time.

## How optical flow works

An optical flow sensor is a small camera that looks down at the floor. When the drone moves, the floor seems to slide past in the other direction. The sensor measures how fast.

Sliding speed alone isn't enough. The same movement looks fast close to the floor and slow far above it. So the drone also needs its height, from the downward distance sensor. Together they give the real speed, and adding up the speed gives the position.

ArduPilot's [optical flow guide](https://ardupilot.org/copter/docs/common-optical-flow-sensor-setup.html) explains how to set up a real one.

**Tip for the real drone:** without GPS, ArduPilot won't arm until the height sensor reads a sensible value on the ground. The TFmini-S can't measure closer than about 10 cm, so I'll mount it at least that high.

## Make a map

The map comes from [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox). SLAM means making a map and finding yourself on it at the same time. It needs two things:

- the **lidar distances**, which come from Gazebo
- **where the drone is**, which comes from ArduPilot

Five programs pass the information along:

1. **micro-ROS agent:** brings ArduPilot's position into ROS 2. ArduPilot sends it when `DDS_ENABLE` is 1.
2. **ros_gz_bridge:** brings the lidar and the simulator's clock from Gazebo into ROS 2.
3. **A small script of mine:** tells ROS where the drone is, using ArduPilot's position.
4. **SLAM Toolbox:** draws the map, 5 cm per square.
5. **RViz:** shows the map on the screen.

One [launch file](https://github.com/vijayvinod15-byte/slam-quad/blob/main/mapping/mapping.launch.py) starts all five. I take off with QGroundControl, start the mapping, and fly slowly around the room.

To keep the map, save it before closing RViz:

```bash
ros2 run nav2_map_server map_saver_cli -f room --fmt png \
  --ros-args -p use_sim_time:=true
```

## Stop before walls

Flying with QGroundControl's buttons is slow, so I wrote a [keyboard script](https://github.com/vijayvinod15-byte/slam-quad/blob/main/mapping/fly_keyboard.py). The arrow keys move the drone, **T** and **B** go higher and lower, and **Space** stops it.

Before each move, it checks the lidar. If something is in the way, the drone stops about 30 cm before its propeller tips reach it.

<video controls muted playsinline preload="none" poster="/images/03-stopping-at-a-wall.jpg" width="1280" height="826" src="/videos/03-stopping-at-a-wall.mp4"></video>

*The drone flies towards the wall and stops in front of it.*

This protects only keyboard flying. Commands from QGroundControl don't go through it.

**Tip:** the script sends speeds to ArduPilot on the `/ap/cmd_vel` topic. Mark them as `map` directions, not `base_link`. With `base_link`, my test drone flew left when I pressed right.

## What went wrong, and how I found it

My first maps were a mess. The room appeared several times, turned and shifted, as if it had been drawn by someone who kept losing their place.

![A messy map where the room is drawn several times, shifted and turned](/images/post-6/map-before.jpg)

In Gazebo, I could see why: the drone slowly drifted into a wall while ArduPilot was sure it hadn't moved.

The simulated optical flow sensor needs the drone's height. It was measuring that height from real elevation data at my home location, not from the floor of my room. It read almost zero, so every movement looked tiny.

One setting fixed it:

```
SIM_TERRAIN 0
```

This only exists in the simulator. In a 40-second hover test, the drift went from 3.3 m to 13 cm. The next map came out clean:

![A clean map of the room with straight walls, the square box and the round pillar](/images/post-6/map-after.jpg)

The walls on the map are within about 10 cm of the real room. The box and the pillar are where they should be.

## What I learned

- A simulator that knows the drone's exact position hides problems. Make it use the sensors.
- When a map looks wrong, watch the drone, not only the map. The map was right about the drone's mistake.
- Test one thing at a time. A first flight with GPS, then without GPS, then the map, made each problem easier to find.

## Next: the real drone

Everything here runs on my laptop. Next, I build the real F450 with a Pixhawk flight controller, an RPLIDAR C1, a TFmini-S height sensor and a Raspberry Pi. The simulation already showed me which settings to start with, and which mistakes to look out for.

All the files are in my [slam-quad repository](https://github.com/vijayvinod15-byte/slam-quad).
