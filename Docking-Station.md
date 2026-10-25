# Docking Station

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/pipes/robot_station_available.png" width="64" height="64" align="right" alt="Docking Station">

The Docking Station is a pipe pluggable that robots dock on. The pipe it sits on and the gate on that pipe together decide what a docked robot may do: recharge, take or deliver items and fluids, or merely rest.

## Placing

Right-click any face of a pipe to attach a station there. Then right-click the station with a programmed [[Robot]] to place the robot; that station becomes the robot's home and the robot is **linked** to it. A robot's home station must have two clear blocks in front of it. Sneak and right-click the robot with a wrench to take it back (a robot holding a tool gives up the tool first).

## What the pipe decides

On a kinesis (power) pipe the station charges a docked robot from the pipe's power. On a **Wooden item pipe** the station can hand out items from the inventory on the pipe's extraction face, and on a Wooden fluid pipe it can hand out fluid the same way. On any item pipe a station can take cargo from a robot and push it into the pipe. A station on a cobblestone pipe, say, can only accept deliveries.

## What the gate decides

Charging needs no gate, but none of the item and fluid transfers above happen without a gate on the station's pipe saying so. The station actions are:
[[Station Provide Items]]
[[Station Accept Items]]
[[Station Provide Fluids]]
[[Station Accept Fluids]]
[[Station Request Items]]
[[Station Request Needed Items]]
[[Station Forbid Robot]]
[[Station Force Robot]]
Forbid Robot and Force Robot take a kind of robot as a parameter (click the slot with a programmed robot, or with an empty hand to cycle through the boards) and turn away, or reserve the station for, robots of that kind. Request Items asks passing Delivery robots for an item, like a one-slot [[Requester]]. The gate can also read the station's state:
[[Robot In Station]]
[[Station Linked]]
[[Station Reserved]]
[[Robot Sleep]]
And the orders a home station gives its own robot are the robot actions:
[[Robot Work In Area]]
[[Robot Goto Station]]
[[Robot Wake Up]]
[[Robot Filter]]
[[Robot Filter Tool]]

**Crafting**

<table>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"></td></tr>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Iron Ingot</sub></td><td align="center" width="40" height="40"></td></tr>
<tr><td align="center" width="40" height="40"><sub>Iron Ingot</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/chipset_gold.png" width="32" height="32" alt="Gold Chipset" title="Gold Chipset"></td><td align="center" width="40" height="40"><sub>Iron Ingot</sub></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/pipes/robot_station_available.png" width="40" height="40" alt="Docking Station" title="Docking Station"> **Docking Station**

<sub>Ingredients: [Iron Ingot](https://minecraft.wiki/w/Iron_Ingot) · [[Gold Chipset]]</sub>

## See also

[[Getting Started with Robots]]
