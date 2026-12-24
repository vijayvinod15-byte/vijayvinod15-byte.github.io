---
layout: post
title: Drawing my F450 in Onshape
---

Before a simulator can fly my drone, it needs to know the drone's shape. In this post, I draw the frame and a propeller in Onshape, then save them as files the simulator can read.

![The finished F450 frame in Onshape, with four arms and a round motor mount at the end of each](/images/post-2/full-frame.jpg)

[Onshape](https://www.onshape.com) is a 3D drawing program that runs in the browser, so there's nothing to install. It has a free plan. On the free plan, your drawings are public, which is fine for this project.

## Keep the shape simple

A real F450 frame has many small parts: two plates, four arms, screws and holes. The simulator doesn't need any of that detail. It needs the right size, so the drone fits the room and the lidar sees the right distances.

I drew two parts:

- **The body:** a square centre with four arms and a motor mount at the end of each arm
- **The propeller:** a flat bar the length of a real 10-inch propeller

The weight, motors and sensors don't come from the drawing. I add those in the next post.

## The real sizes

| Part | Size |
|---|---|
| Motor to motor, across the frame | 450 mm |
| Centre of the frame to each motor | 225 mm |
| Centre square | 120 × 120 mm |
| Motor mount | 30 mm wide |
| Propeller | 254 mm long (10 inches), 25 mm wide, 3 mm thick |

The name F450 comes from the first number: 450 mm from one motor to the motor on the opposite side.

## 1. Draw the centre square

In a new document, I made a **Sketch** on the **Top** plane. I drew a square with its centre on the origin, the small dot where the three planes meet. Keeping everything centred on the origin makes the next steps easier.

Then I used **Extrude** to turn the flat square into a solid plate.

![The centre square extruded into a solid plate](/images/post-2/body-plate.jpg)

## 2. Draw one arm

On the Top plane again, I drew a line from the centre at 45 degrees, 225 mm long. Its end is where the motor sits.

![A line from the centre of the square at 45 degrees, 225 mm long](/images/post-2/arm-sketch.jpg)

I drew the arm's outline around that line and extruded it, like the square.

![The first arm extruded from the centre square](/images/post-2/arm-solid.jpg)

## 3. Add a motor mount

At the end of the arm, I drew a circle 30 mm wide, centred on the end of the line. Extruding it makes a round mount for the motor.

![The round motor mount at the end of the arm](/images/post-2/motor-mount.jpg)

## 4. Copy the arm three times

I didn't draw the other three arms. **Mirror** copies parts across a plane:

1. Mirror the arm and its motor mount across the **Front** plane. Now there are two arms.
2. Mirror both arms across the **Right** plane. Now there are four.

Because the copies follow the first arm, changing the first arm later changes all four.

## 5. Draw the propeller

The propeller gets its own **Part Studio**, the tabs at the bottom of Onshape, so it becomes a separate file. It's a flat bar, 254 mm long, centred on the origin.

![The propeller, a flat bar centred on the origin](/images/post-2/propeller.jpg)

A real propeller is twisted to push air down. The simulator doesn't need that shape, because I tell it how much lift the propeller makes in the next post.

## 6. Save the parts as STL files

Gazebo, my simulator, reads 3D shapes from STL files. For each Part Studio:

1. Right-click the Part Studio's tab at the bottom and choose **Export**.
2. Choose **STL** as the format.
3. Set the units to **Meter**, because Gazebo measures everything in metres.
4. Export it.

I renamed the files `body.stl` and `propeller.stl`, because names without spaces are easier to type later.

If the drone later looks 1000 times too big in the simulator, the units were set to millimetres. Export it again with metres.

## Next: making it fly

Now I have the shape, but it still can't fly. In the [next post](/2026/12/24/giving-my-drone-weight-lift-and-sensors.html), I give it weight, spinning propellers and sensors.
