# Zone Planner

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/zone_planner/default.png" width="64" height="64" align="right" alt="Zone Planner">

The Zone Planner shows a 3D map of the surrounding terrain and lets you paint zones onto it with paintbrushes. A painted zone is copied onto a Map Location item, which gates use to tell robots where to work.

## Drawing zones

Open the planner and drag with an empty hand to pan the map, scroll to zoom; zoom all the way out for a survey view of the loaded area. Hold a [[Paintbrush]] and drag across the map to paint that colour's zone, right-drag to erase. The planner keeps sixteen zones, one per colour, and remembers them when you close it. Zones are columns: a painted square covers every height.

## Copying zones

Put a **Map Location** in the output slot together with a paintbrush of the zone's colour and the planner writes that zone onto the map. The input slot does the reverse, pulling a zone off a Map Location into the planner, with a paintbrush beside it choosing which colour to overwrite. A Map Location that holds a zone goes into the parameter slot of a Work in Area action on a Quartz or Diamond gate; the robot then works only inside the painting.

**Crafting**

<table>
<tr><td align="center" width="40" height="40"><sub>Iron Ingot</sub></td><td align="center" width="40" height="40"><sub>Redstone Dusts</sub></td><td align="center" width="40" height="40"><sub>Iron Ingot</sub></td></tr>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_gold.png" width="32" height="32" alt="Gold Gear" title="Gold Gear"></td><td align="center" width="40" height="40"><sub>Map</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_gold.png" width="32" height="32" alt="Gold Gear" title="Gold Gear"></td></tr>
<tr><td align="center" width="40" height="40"><sub>Iron Ingot</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_diamond.png" width="32" height="32" alt="Diamond Gear" title="Diamond Gear"></td><td align="center" width="40" height="40"><sub>Iron Ingot</sub></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/zone_planner/default.png" width="40" height="40" alt="Zone Planner" title="Zone Planner"> **Zone Planner**

<sub>Ingredients: [Iron Ingot](https://minecraft.wiki/w/Iron_Ingot) · _Redstone Dusts_ (any) · [[Gold Gear]] · [Map](https://minecraft.wiki/w/Map) · [[Diamond Gear]]</sub>

## See also

[[Getting Started with Robots]]
