# Wooden Diamond Transport Pipe

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/pipes/diamond_wood_item_clear.png" width="64" height="64" align="right" alt="Wooden Diamond Transport Pipe">

A Wooden Diamond Transport Pipe is used to extract selected items determined by its filter from an inventory when given power.

**Recipe**

<table>
<tr><td align="center" width="40" height="40"><sub>Planks</sub></td><td align="center" width="40" height="40"><sub>Colorless Glass Blocks</sub></td><td align="center" width="40" height="40"><sub>Diamond Gems</sub></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/pipes/diamond_wood_item_clear.png" width="40" height="40" alt="Wooden Diamond Transport Pipe" title="Wooden Diamond Transport Pipe"> **Wooden Diamond Transport Pipe** ×8

<sub>Ingredients: _Planks_ (any) · _Colorless Glass Blocks_ (any) · _Diamond Gems_ (any)</sub>

_Recipe (buildcraftunofficial:hidden_shapeless) → <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/pipes/diamond_wood_item_clear.png" width="40" height="40" alt="Wooden Diamond Transport Pipe" title="Wooden Diamond Transport Pipe"> **Wooden Diamond Transport Pipe**_

_Recipe (buildcraftunofficial:hidden_shapeless) → <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/pipes/diamond_wood_item_clear.png" width="40" height="40" alt="Wooden Diamond Transport Pipe" title="Wooden Diamond Transport Pipe"> **Wooden Diamond Transport Pipe**_

## Pipe Mechanics

When powered, It will extract the items selected in the filter and transport them to any other connected inventories/pipes.
The extraction of items will occur out of solid side of the pipe and transport them towards the clear facing sides.
If it has multiple clear facing sides, the items will move in a random direction.
If there is no where for the item to go, the extracted items will drop out of the pipe onto the ground.

Some machines can automatically output items directly into a Wooden Diamond Transport Pipe without the pipe needing to be powered (This will not respect the filter).
Using Pipe Plugs or painting pipes a different colour can stop pipes connecting.

## Filtering

Opening up the Wooden Diamond Transport Pipe GUI will allow you to setup a filter.
Placing items you want in the slots will allow you to filter what it extracts.
You can use the Allowlist, Blocklist or Round Robin options to change what your filter does:
Allowlist: Only the items selected will be extracted.
Blocklist: Any items other than the items selected will be extracted.
Round robin: Extracts the items in the exact order selected in the above filter slots (from left to right)

A List can be used in a filtering slots to give you expanded filtering options.
[[List]] 

## Powering

It can receive power from any MJ power source such as: an engine, a power adaptor, or a pipe pulsar.
[[Redstone Engine]]
[[Pipe Power Adaptor]]
[[Pipe Pulsar]] 
For each pulse of power it receives, it will extract items from the adjacent inventory.
The more power a pulse has, the more items will be extracted per pulse.

**Usages**

**Used to craft:** [[Wooden Diamond Fluid Pipe]], [[Wooden Diamond Kinesis Pipe]], [[Emzuli Transport Pipe]]
