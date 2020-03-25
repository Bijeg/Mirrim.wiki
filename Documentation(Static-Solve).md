This is a general niche of how to make your puzzles static(non-interactable) after they are solved.

Mirrors

In the event page, make this edit:

* If (Receiver switch is OFF)
* Mirror Rail/Horizontal/Vertical

![](https://media.discordapp.net/attachments/673238851262742558/692509128521678918/unknown.png?width=620&height=441)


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

![](https://media.discordapp.net/attachments/673238851262742558/692509364845805658/Screen_Shot_2020-03-25_at_5.04.19_PM.png?width=623&height=441)
![](https://media.discordapp.net/attachments/673238851262742558/692509362392137808/Screen_Shot_2020-03-25_at_5.04.28_PM.png?width=618&height=441)
![](https://media.discordapp.net/attachments/673238851262742558/692509358864597102/Screen_Shot_2020-03-25_at_5.04.42_PM.png?width=620&height=441)

Portals: Entering the Solved Room

Make sure you build the Lasers as normal for EVERY entrance going into the puzzle.

Portals: Leaving the Solved Room

* Whatever music/se you need
* If (Receiver switch is OFF)
* LaserGeneratorTeardown
* Else:
* SolvedLaserTeardown

![](https://media.discordapp.net/attachments/673238851262742558/692509598527127572/Screen_Shot_2020-03-25_at_5.05.38_PM.png?width=625&height=441)