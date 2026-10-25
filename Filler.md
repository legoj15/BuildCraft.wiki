# Filler

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/filler/side.png" width="64" height="64" align="right" alt="Filler">

The Filler builds geometric patterns (boxes, spheres, walls, etc.) inside a marker box and can be configured to invert the pattern or excavate the interior before filling.

## Information

Place the Filler at the corner of a [[Land Mark]], drag and drop a pattern from the left of the GUI into the Filler's pattern slot and supply it with power and materials. The Filler optionally takes a few parameters (corner offsets, sizes, percentages), and places blocks from its resource inventory into the matching positions inside the marker volume. Fluids already inside the volume are left alone, and the Filler still finishes around them. If a protection or claim mod will not let the Filler place a block in a spot, it skips that spot, carries on with the rest, and asks again about ten seconds later.

The **Excavate** toggle clears the interior of the shape before filling. Excavated blocks will be ejected from the filler (assuming they are mineable by an Iron-tier pick).
The **Invert** toggle augments the pattern by affecting the blocks that *are not* a part of the pattern's shape.
The **Control mode** indicator (set by pipe gates) cycles between ON(default state), OFF, and LOOP. A padlock will appear if an adjacent gate is currently setting the pattern settings.

**Crafting**

<table>
<tr><td align="center" width="40" height="40"><sub>Black Dyes</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/marker_volume.png" width="32" height="32" alt="Land Mark" title="Land Mark"></td><td align="center" width="40" height="40"><sub>Black Dyes</sub></td></tr>
<tr><td align="center" width="40" height="40"><sub>Yellow Dyes</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/mining_well/side.png" width="32" height="32" alt="Mining Well" title="Mining Well"></td><td align="center" width="40" height="40"><sub>Yellow Dyes</sub></td></tr>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_gold.png" width="32" height="32" alt="Gold Gear" title="Gold Gear"></td><td align="center" width="40" height="40"><sub>Chest</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_gold.png" width="32" height="32" alt="Gold Gear" title="Gold Gear"></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/filler/side.png" width="40" height="40" alt="Filler" title="Filler"> **Filler**

<sub>Ingredients: _Black Dyes_ (any) · [[Land Mark]] · _Yellow Dyes_ (any) · [[Mining Well]] · [[Gold Gear]] · [Chest](https://minecraft.wiki/w/Chest)</sub>

**Used to craft:** [[Builder]]
