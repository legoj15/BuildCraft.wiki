# Delivery Board

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/redstone_board.png" width="64" height="64" align="right" alt="Delivery Board">

The Delivery board makes a robot fulfil item requests: the orders in a Requester, and Request Items actions on station gates.

## Behaviour

The robot finds the nearest open request, reserves it, loads the requested item at a station whose gate has Provide Items active, flies to the requesting station and hands the items over. If it cannot find the item anywhere it drops that request until its next search. Cargo it can no longer deliver is unloaded at an accepting station, or dropped on the ground as a last resort. Costs 12,800 MJ to program.

## See also

[[Requester]]
[[Station Request Items]]
[[Getting Started with Robots]]
