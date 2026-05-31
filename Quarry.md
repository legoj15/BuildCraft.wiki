# Quarry

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/block/quarry/side.png" width="64" height="64" align="right" alt="Quarry">

The Quarry strip-mines a marked area down to bedrock, depositing every block it harvests into adjacent inventories or pipes.

## Information

Surround the area you want mined with Land Marks (up to 64×64 by default), place the Quarry next to one of the marks, and supply it with power. The Quarry builds a frame around the area first, then a head travels inside that frame to mine each block in turn. Output flows into any adjacent inventory or pipe; if there's nowhere to put a drop, the Quarry will eject the item into the world.
The Quarry continues until it reaches bedrock or runs out of unmineable blocks. A red LED on its sides indicates it has work but no power; a green LED indicates it is actively mining; both LEDs together mean it's idle or finished.

**Crafting**

<table>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_iron.png" width="32" height="32" alt="Iron Gear" title="Iron Gear"></td><td align="center" width="40" height="40"><sub>Redstone Dusts</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_iron.png" width="32" height="32" alt="Iron Gear" title="Iron Gear"></td></tr>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_gold.png" width="32" height="32" alt="Gold Gear" title="Gold Gear"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_iron.png" width="32" height="32" alt="Iron Gear" title="Iron Gear"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_gold.png" width="32" height="32" alt="Gold Gear" title="Gold Gear"></td></tr>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_diamond.png" width="32" height="32" alt="Diamond Gear" title="Diamond Gear"></td><td align="center" width="40" height="40"><sub>Diamond Pickaxe</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_diamond.png" width="32" height="32" alt="Diamond Gear" title="Diamond Gear"></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/block/quarry/side.png" width="40" height="40" alt="Quarry" title="Quarry"> **Quarry**

<sub>Ingredients: [[Iron Gear]] · _Redstone Dusts_ (any) · [[Gold Gear]] · [[Diamond Gear]] · [Diamond Pickaxe](https://minecraft.wiki/w/Diamond_Pickaxe)</sub>

## Mining Tier

The Quarry's head harvests blocks as if wielding a diamond pickaxe. It will only skip mining if it encounters an impassible fluid (such as lava or oil), or a block that cannot be successfully mined by a diamond pick.
Experience orbs from breaks (redstone ore, lapis, diamond, coal, etc.) spawn at the Quarry block itself, not in the pit, so you can collect XP at the machine without rappelling down to bedrock.

## Power

As with the Mining Well, more power means faster mining. Redstone signal pauses the Quarry without resetting its progress.
