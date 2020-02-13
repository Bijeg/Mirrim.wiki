This is how to setup the Mirrors based on what type of movement you want.

Rotation:
This will rotate the mirror clockwise. This will not allow translation of that mirror.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror Rotation".
3. Set Direction Fix to ON.

Translation(Any Direction):
This will allow the player to push the mirror in any direction. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror Push".
3. Set Direction Fix to ON.

Translation(Vertical):
This will allow the player to push the mirror vertically. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror VerticalPush".
3. Set Direction Fix to ON.

Translation(Horizontal):
This will allow the player to push the mirror horizontally. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror Push".
3. Set Direction Fix to ON.

Translation(Rail):
This will allow the player to push the mirror in a specific area. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it. This uses Region ID. If the tile the mirror is going to be pushed at doesn't have the right regionID, it will not move.
1. On the map, change the RegionID to 1 of the tiles you want the mirror to go to.
2. Create the Event on top of a tile with RegionID = 1.
3. In the Contents Section, add a Common Event called "Mirror Rail".
4. Set Direction Fix to ON.