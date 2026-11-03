# Builder

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/builder/side.png" width="64" height="64" align="right" alt="Builder">

The Builder reads a volume snapshot (a Blueprint or Template captured by an Architect Table) and reconstructs the captured volume at a new location, drawing items and fluids from its internal inventory and tanks.

## Information

Insert your snapshot paper into the input slot in the top middle. The resource inventory is directly below. The builder will accept required items from any side of the block. To the right at the top is what is currently left in the queue to be placed, and at the bottom right are the 4 fluid tanks for builds that require the placement of fluid sources. The first stage of building will start as soon as the builder recieves power. If a protection or claim mod will not let the builder place a block in a spot, the builder skips that spot, carries on with the rest, and asks again about ten seconds later. The build is not finished until it has been able to place it.

## Continuous Building

Place the Builder behind a [[Path Mark]] that connects to 1 or more other path markers to have it build along a path. It will build incrementally, block by block; it does not take into account the size and shape of the snapshot, instead "smearing" it along the path.

**Crafting**

<table>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/pump/side.png" width="32" height="32" alt="Pump" title="Pump"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/marker_volume.png" width="32" height="32" alt="Land Mark" title="Land Mark"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/flood_gate/top.png" width="32" height="32" alt="Flood Gate" title="Flood Gate"></td></tr>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_diamond.png" width="32" height="32" alt="Diamond Gear" title="Diamond Gear"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/chute/top.png" width="32" height="32" alt="Chute" title="Chute"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_diamond.png" width="32" height="32" alt="Diamond Gear" title="Diamond Gear"></td></tr>
<tr><td align="center" width="40" height="40"><sub>Tanks</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/blueprint_clean.png" width="32" height="32" alt="Blueprint" title="Blueprint"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/filler/side.png" width="32" height="32" alt="Filler" title="Filler"></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/block/builder/side.png" width="40" height="40" alt="Builder" title="Builder"> **Builder**

<sub>Ingredients: [[Pump]] · [[Land Mark]] · [[Flood Gate]] · [[Diamond Gear]] · [[Chute]] · _Tanks_ (any) · [[Blueprint]] · [[Filler]]</sub>

## Clearing Lasers

If the builder encounters blocks in the same volume as the build, it will remove via a deconstruction robot. Items from this will be deposited into the inventory of the builder at the same efficiency of an iron pickaxe. If the builder's inventory is full or it encounters blocks that iron picks can't mine, the items will not be collected and the builder will continue.

## Fluid Clearing

The fluid-mode button cycles between three behaviours for fluid blocks that fall inside the build area:
- **Skip Fluids** (Barrier icon) ignores existing fluids in a way that source blocks are left untouched and the snapshot is built around them.
- **Replace Fluids** (Bricks icon) places blocks from the snapshot on top of fluids. This can lead to blocks becoming waterlogged.
- **Clear Fluids** (Bucket icon) sweeps every fluid out of the build area before placement. Fluids are collected in the internal tanks. If there is nowhere for them to go, they are discarded. The one exception is fluid the builder can never remove, such as water that keeps flowing back in from a lake or river just outside the build area: it is left where it is, and the build still finishes around it.

<!-- generated by scripts/guide-to-wiki.py; hand edits are overwritten -->
