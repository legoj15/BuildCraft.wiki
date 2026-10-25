# Builder Board

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/redstone_board.png" width="64" height="64" align="right" alt="Builder Board">

The Builder board makes a robot supply a Builder machine with the materials its blueprint still needs.

## Behaviour

The robot finds the nearest [[Builder]] inside its zone, within about 110 blocks, that is missing materials. It fetches one missing stack at a time from a station whose gate has Provide Items active, flies to the machine and puts it in. When the Builder has everything, or its storage is full, the robot sleeps. It only serves blueprints; a Builder working from a template needs nothing delivered. Costs 51,200 MJ to program, the most expensive board.

## See also

[[Builder]]
[[Getting Started with Robots]]
