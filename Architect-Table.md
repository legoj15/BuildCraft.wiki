# Architect Table

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/block/architect/back.png" width="64" height="64" align="right" alt="Architect Table">

The Architect Table scans the contents of a Land Mark volume into a Blueprint or Template, producing a filled snapshot item that the [[Builder]] can reconstruct elsewhere.

## Information

Place the Architect at the corner of a volume defined with [[Land Mark]]s to register that as the starting corner to capture. Breaking or removing the Architect Table will remove the volume, and it will need to be re-marked with Land Markers
Place a [[Blueprint]] or [[Template]] into the input slot. Type a name into the field below the slot to differentiate between other snapshots whilst in your inventory or a [[Electronic Library]]. The 3D preview at the top of the GUI rotates a live model of the marked area's current contents so you can see what will be captured.
Scanning starts as soon as any blueprint or template is inserted. Scanning runs over the whole volume, and ejects a filled (used) snapshot into the output slot. Scans cost no power, and you can use already used blueprint and templates again to overwrite them.

**Crafting**

<table>
<tr><td align="center" width="40" height="40"><sub>Black Dyes</sub></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/marker_volume.png" width="32" height="32" alt="Land Mark" title="Land Mark"></td><td align="center" width="40" height="40"><sub>Black Dyes</sub></td></tr>
<tr><td align="center" width="40" height="40"><sub>Yellow Dyes</sub></td><td align="center" width="40" height="40"><sub>Crafting Table</sub></td><td align="center" width="40" height="40"><sub>Yellow Dyes</sub></td></tr>
<tr><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_diamond.png" width="32" height="32" alt="Diamond Gear" title="Diamond Gear"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/blueprint_clean.png" width="32" height="32" alt="Blueprint" title="Blueprint"></td><td align="center" width="40" height="40"><img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/item/gear_diamond.png" width="32" height="32" alt="Diamond Gear" title="Diamond Gear"></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/26.1.x/src/main/resources/assets/buildcraftunofficial/textures/block/architect/back.png" width="40" height="40" alt="Architect Table" title="Architect Table"> **Architect Table**

<sub>Ingredients: _Black Dyes_ (any) · [[Land Mark]] · _Yellow Dyes_ (any) · [Crafting Table](https://minecraft.wiki/w/Crafting_Table) · [[Diamond Gear]] · [[Blueprint]]</sub>

**Used to craft:** [[Replacer]]

## Blueprint vs Template

**Blueprints** record the full block state of every position plus any entities in the volume. This will capture the rotation, state, and inventory of all blocks. The Builder reconstructs them with the same materials they were captured with.
**Templates** record only whether each position is occupied or empty. The Builder fills every captured position with whichever single block you stock it with; useful for repetitive reusable structures like columns or walls. On a technical note, templates scan three times faster than blueprints and serialize into a much smaller file.
