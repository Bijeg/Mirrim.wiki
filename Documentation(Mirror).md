## Mirror Events Setup
### Common
1.  create an event
2.  select the desired starting mirror image
3.  add "MIR" or "DMIR" to the beginning of the event's name ("DMIR" for double sided)
4.  set direction fix checkbox

### Movable Mirrors
1.  add play sound effect 
2.  add common event for mirror type (described below)
3.  add a new event page
4.  select the same starting mirror image used in the common step
5.  add a switch condition (on the switch designating puzzle completion - used for making room static on completion)

## Movable mirrors
This is how to setup the Mirrors based on what type of movement you want.

### Rotation:
This will rotate the mirror clockwise. This will not allow translation of that mirror.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror Rotation".
3. Set Direction Fix to ON.

### Translation(Any Direction):
This will allow the player to push the mirror in any direction. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror Push".
3. Set Direction Fix to ON.

### Translation(Vertical):
This will allow the player to push the mirror vertically. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror VerticalPush".
3. Set Direction Fix to ON.

### Translation(Horizontal):
This will allow the player to push the mirror horizontally. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it.
1. Create the Event.
2. In the Contents Section, add a Common Event called "Mirror Push".
3. Set Direction Fix to ON.

### Translation(Rail):
This will allow the player to push the mirror in a specific area. This will not allow rotation of that mirror. The mirror can be stuck when there's a wall right next to it. This uses Region ID. If the tile the mirror is going to be pushed at doesn't have the right regionID, it will not move.
1. On the map, change the RegionID to 1 of the tiles you want the mirror to go to.
2. Create the Event on top of a tile with RegionID = 1.
3. In the Contents Section, add a Common Event called "Mirror Rail".
4. Set Direction Fix to ON.