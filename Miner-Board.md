# Miner Board

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/redstone_board.png" width="64" height="64" align="right" alt="Miner Board">

The Miner board makes a robot mine ore blocks inside its work zone with a pickaxe fetched from a station.

## Behaviour

The robot equips a pickaxe from a Provide Items station inside its zone and breaks ores it finds there. It only mines ores the pickaxe it holds could mine: a wooden pick takes only coal and nether gold, a stone pick adds iron, copper and lapis, and an iron pick adds gold, redstone, diamond and emerald. Only ore blocks count; stone, obsidian and other blocks are never touched. The drops fall where the ore was. Costs 3,200 MJ to program.

The zone is a column, so a zone painted over a cave system mines every ore from bedrock to surface. Add a Picker, or you will be collecting by hand.

## See also

[[Getting Started with Robots]]
