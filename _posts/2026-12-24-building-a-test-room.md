---
layout: post
title: Building a test room
---

A lidar measures the distance to things around it. In an empty world there's nothing to measure, so my drone needed a room. In this post, I build one and check that the lidar sees it correctly.

![The test room in Gazebo: four walls, a blue box, a green pillar and the drone in the middle](/images/post-4/test-room.jpg)

## The room

| Part | Size | Where |
|---|---|---|
| Room | 8 m long, 6 m wide, 2.5 m high | Centred on the drone |
| Walls | 10 cm thick | Around the room |
| Blue box | 60 × 60 cm, 2 m high | 2 m forward, 1.5 m left |
| Green pillar | 40 cm wide, 2.5 m high | 2 m back, 1.5 m right |

The box and the pillar give the map something to find. A round pillar and a square box also show whether the map gets shapes right, not only flat walls.

2.5 m is a normal ceiling height. It also means the drone can't fly high, which makes the room a good test for an indoor drone.

![The room seen from above, with the box in one corner and the pillar in the opposite one](/images/post-4/room-from-above.jpg)

## The world file

Like the drone, the room is an SDF file: `worlds/room.sdf`. Each wall is a box with two parts:

- a **visual**, so I can see it
- a **collision**, so the drone and the lidar can hit it

If you forget the collision part, the lidar looks straight through the wall.

At the end of the file, the world includes my drone:

```xml
<include>
  <uri>model://f450</uri>
  <pose>0 0 0.05 0 0 0</pose>
</include>
```

Gazebo looks for `model://f450` in the folders listed in `GZ_SIM_RESOURCE_PATH`. My start script adds my models folder to that list, then opens the room:

```bash
export GZ_SIM_RESOURCE_PATH=~/drone/models:$GZ_SIM_RESOURCE_PATH
gz sim -r ~/drone/worlds/room.sdf
```

The `-r` starts the simulation straight away, instead of paused.

The [Gazebo guide to worlds](https://gazebosim.org/docs/harmonic/sdf_worlds/) explains the file in more detail.

## Check the lidar against the room

Gazebo can draw the lidar's rays. Open the menu at the top right (the three dots), add **Visualize lidar** and choose `/lidar`. Each blue line is one measurement, and it stops where it hits something.

![The lidar's blue rays filling the room and stopping at the walls, the box and the pillar](/images/post-4/lidar-rays.jpg)

The pillar and the box cast shadows: the lidar can't see what's behind them. That's why the drone has to fly around to map the whole room.

You can also read the numbers:

```bash
gz topic -e -t /lidar -n 1
```

The drone starts in the middle of the room, so the front and back walls should be about 4 m away and the side walls about 3 m, give or take the lidar's 1.5 cm of noise. If the numbers are far off, check the room's sizes in the file.

## Next: the first flight

Now the drone has a room to fly in. In the [next post](/2026/12/24/first-flight-with-ardupilot.html), ArduPilot takes control and it flies for the first time.
