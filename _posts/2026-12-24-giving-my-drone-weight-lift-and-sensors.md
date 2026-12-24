---
layout: post
title: Giving my drone weight, lift and sensors
---

A drawing has a shape, but no weight, no motors and no sensors. In this post, I turn my F450 drawing into a drone that the simulator can lift into the air.

![My F450 in Gazebo, with a red frame, four propellers and a black lidar on top](/assets/images/drone-close-up.png)

## The model file

Gazebo describes everything in SDF files, a kind of text file. My drone is one folder:

```
models/f450/
  model.config     the drone's name
  model.sdf        weight, propellers, sensors
  meshes/
    body.stl       the frame from Onshape
    propeller.stl  the propeller from Onshape
```

To check that Gazebo finds it, I started an empty world and dragged the F450 in from the **Resource Spawner**. At first it was only a white shape, with no colour, propellers or sensors.

![The first F450 shape in an empty Gazebo world, white and without propellers](/images/post-3/first-body.jpg)

The full file is on [GitHub](https://github.com/vijayvinod15-byte/slam-quad/blob/main/models/f450/model.sdf). Here are the parts that matter.

## 1. Weight

| Part | Weight |
|---|---|
| Frame, motors, battery and electronics | 1.29 kg |
| Lidar on top | 0.11 kg |
| Four propellers | 4 × 25 g |
| **Total** | **about 1.5 kg** |

These are estimates from the parts list. When the real parts arrive, I'll weigh them and update the file.

Weight alone isn't enough. Gazebo also needs to know how hard the drone is to tip over, which the file calls **inertia**. A wide drone with heavy motors far from the centre tips over more slowly than a small one.

## 2. Propellers that spin

Each propeller is joined to the frame by a joint that can turn around one axis, like a wheel on an axle. The propellers sit on the motor mounts, 225 mm from the centre.

![Four propellers seen from above, with two turning clockwise and two turning anticlockwise](/images/post-3/spin-directions.svg)

The two front-right and back-left propellers turn one way. The other two turn the other way. If all four turned the same way, the whole drone would slowly spin in the opposite direction. With two each way, the turning cancels out.

To turn, the drone speeds up the two propellers that turn one way and slows down the other two. It still has the same lift, but now it spins.

## 3. Lift

A spinning propeller pushes air down, and the air pushes the propeller up. Gazebo's **LiftDrag** plugin calculates that push from the propeller's size, its angle and how fast it spins. Each propeller gets two, one for each blade.

I didn't calculate those numbers myself. I started from ArduPilot's example quadcopter, which uses 10-inch propellers like mine, and checked that the drone lifts off and hovers at a sensible motor speed.

## 4. Sensors

The simulated sensors copy the real parts I'm going to buy:

| Sensor | What it tells the drone | Real part |
|---|---|---|
| Motion sensor (IMU) | How it tilts, turns and speeds up, 1000 times a second | Inside the Pixhawk flight controller |
| Height sensor | Distance to the floor, up to 12 m | TFmini-S |
| Lidar | Distance to everything around it, 500 points in a full circle, 10 times a second | RPLIDAR C1 |

I gave the lidar a little noise, about 1.5 cm, because a real lidar is never perfect. A map that only works with perfect readings won't work on the real drone.

**Tip:** ArduPilot finds the motion sensor only on its normal name. When I gave it a custom topic name, ArduPilot stopped receiving it.

## 5. Save your work on GitHub

After each step that works, I save the project to GitHub. Then I can always go back to a version that worked.

The first time, sign in with the [GitHub command line tool](https://cli.github.com). Then Git won't ask for a username and password each time:

```bash
sudo apt install gh
gh auth login
gh auth setup-git
```

Choose **GitHub.com**, then **HTTPS**, then **Login with a web browser**.

After that, three commands save each step:

```bash
git add models/f450
git commit -m "Add lift, sensors and test room"
git push
```

If you use a container like I do, run Git in a normal laptop window, not inside the container. The sign-in lives on the laptop.

## Next: a room to fly in

The drone is ready, but an empty world gives the lidar nothing to see. In the [next post](/2026/12/24/building-a-test-room.html), I build a room with walls and obstacles.
