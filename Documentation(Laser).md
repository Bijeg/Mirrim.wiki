

# Laser generator event
## Fixed (with switch on/off)
1.  create event
2.  select laser generator image
3.  set "Direction Fix" property check box
4.  add common event "LaserGenerator"

## Rotatable
1.  create event
2.  select laser generator image
3.  set "Direction Fix" property check box
4.  add common event "RotatableLaserGenerator"

# Receiver event
1.  create an event
2.  select the receiver "off" image
3.  add "RCV" to the beginning of the event's name
4.  add a new event page
5.  add a switch condition (on the desired switch id - will be turned on by a matching laser)


# Setup for puzzle room
## Laser Generator Setup 
Set the following control variables:
* #16 MapId (the id of the map that your laser generator is on)
* #11 LaserId (the event id of the laser generator on the map used for previous value)
* #13 Laser_direction (numpad direction that the laser generator is facing note)
* #17 SwitchId (the id of the switch used for tracking the laser generator being on/off)

### Fixed Lasers
Add the common event "LaserGeneratorSetup"

### Rotatable Lasers
Add the common event "RotatableLaserGen"

**NOTE: Make sure to set the switch used for "SwitchId" to "OFF" (it may have been used previously)**

## Receiver Setup
Set the following control variables:
* #11 LaserId (the event id of the laser generator we are adding the receiver to)
* #12 ReceiverId (event id of the receiver being added)
* #17 SwitchId (switch id used for when the receiver is activated)

Add the common event "LaserReceiverSetup"

## Change Laser Colour
Set the following control variables:
* #11 LaserId (the event id of the laser generator we are changing its colour)
* #31 LaserColour (lowercase colour name - currently "green"; or "red"; are allowed, default is red)

Add the common event "SetLaserColour"

# Leaving a puzzle room
On exit portals, add conditional branch.

If branch (receiver switch is off):

	add common event "LaserGeneratorTeardown"

Else branch:

	add common event "SolvedLaserTeardown"






