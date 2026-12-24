---
layout: post
title: Why I simulate my drone before building it
---

I'm building my first drone. It's an F450, a common frame with four arms that measures 450 mm from motor to motor.

![My F450 in the simulator, with a red frame, four propellers and a black lidar on top](/assets/images/drone-close-up.png)

I want it to fly indoors, where GPS doesn't work well, and draw a map of the room while it flies. Before I build the real one, I built it on my laptop.

This is the first of six posts. By the end of the series, the drone on my laptop takes off, flies without GPS, stops before walls and maps a room. All my files are in the [slam-quad repository](https://github.com/vijayvinod15-byte/slam-quad).

## A crash on a laptop costs nothing

A real crash can break propellers, motors and furniture, and it can hurt someone. In a simulator, I restart the program and try again.

It has already been worth it. In one test, my drone thought it was standing still while it drifted into a wall. I found the cause and fixed it without breaking anything. That story is in post 6.

A simulator can't prove that the real drone is safe. The real one will still need its own careful tests.

## Four programs work together

Each program has one job, and they talk to each other all the time.

![How QGroundControl, ArduPilot, Gazebo and ROS 2 work together](/assets/images/four-programs.png)

- **Gazebo** is the world. It knows about gravity, walls, propellers and sensors.
- **ArduPilot** is the pilot. It reads the sensors and decides how fast each motor should turn. The same software can run on a real drone.
- **QGroundControl** is the remote control. I use it to take off and land.
- **ROS 2** is the messenger. It carries the lidar distances and the drone's position to the program that draws the map.

## Setting up the laptop

My laptop runs Ubuntu 26.04, but the versions I use, ROS 2 Humble and Gazebo Harmonic, need Ubuntu 22.04. I didn't want to reinstall my laptop, so I used a container.

A container is like a small second Ubuntu inside your own. Programs in it can open windows and use your files, but what you install there stays separate.

### 1. Make the container

[Distrobox](https://distrobox.it/usage/distrobox-create/) makes containers easy to use. The last part, `--nvidia`, is only for laptops with an NVIDIA graphics card.

```bash
sudo apt install distrobox podman
distrobox create --name ros-humble --image ubuntu:22.04 --nvidia
distrobox enter ros-humble
```

### 2. Check which Ubuntu you are in

The terminal looks the same inside and outside the container, so I check with this command:

```bash
lsb_release -ds
```

Inside the container, it says:

```
Ubuntu 22.04.5 LTS
```

Type `exit` to go back to the laptop.

### 3. Install ROS 2 Humble

Stay inside the container and follow the [official ROS 2 Humble guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html). It first adds the place where ROS 2 is downloaded from. Then it installs the programs:

```bash
sudo apt install ros-humble-desktop ros-dev-tools
```

### 4. Install Gazebo Harmonic

Still inside the container, follow the [official Gazebo Harmonic guide](https://gazebosim.org/docs/harmonic/install_ubuntu/). It ends with this command:

```bash
sudo apt-get install gz-harmonic
```

### 5. Test it

This opens an example world with a few simple shapes:

```bash
gz sim shapes.sdf
```

If you can see the shapes, your simulator works. ArduPilot and QGroundControl come later, in post 5.

## Next: drawing the drone

The simulator is ready, but the world is still empty. In the [next post](/2026/12/24/drawing-my-f450-in-onshape.html), I draw my F450 in Onshape, a free drawing program that runs in the browser.
