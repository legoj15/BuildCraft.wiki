# Carrier Board

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/redstone_board.png" width="64" height="64" align="right" alt="Carrier Board">

The Carrier board makes a robot move items from stations that provide them to stations that accept them.

## Behaviour

With empty cargo the robot finds a station whose gate has Provide Items active and loads whatever the station's Wooden item pipe can pull from the inventory behind it; with cargo it finds a station with Accept Items active and unloads into that pipe. The Filter action on the home station's gate narrows what it will carry. It sleeps when it finds neither kind of station. Costs 800 MJ to program.

## See also

[[Tank Board]]
[[Getting Started with Robots]]
