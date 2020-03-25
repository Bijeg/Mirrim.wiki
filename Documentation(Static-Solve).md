This is a general niche of how to make your puzzles static(non-interactable) after they are solved.

Mirrors

In the event page, make this edit:

* If (Receiver switch is OFF)
* Mirror Rail/Horizontal/Vertical

Laser
This will need 3 event pages.

1st page:

Trigger: Action Button
* Laser Generator

2nd page:

Conditions: Memory Switch ON

Trigger: Autorun
* Script: 
* lg = laser_generators.getLaser(this.eventId());
* lg.turnOn()
* Control Self Switch A = ON

3rd page:

Conditions: Self Switch A = ON

Trigger: Action Button

Nothing in event. Leave it blank.

Portals: Entering the Solved Room

Make sure you build the Lasers as normal for EVERY entrance going into the puzzle.

Portals: Leaving the Solved Room

* Whatever music/se you need
* If (Receiver switch is OFF)
* LaserGeneratorTeardown
* Else:
* SolvedLaserTeardown