Item:
Create a Common Event that transfers the player to the beginning of the memory.
Common Event:

![](https://media.discordapp.net/attachments/673238851262742558/692516391827406938/Screen_Shot_2020-03-25_at_5.31.51_PM.png?width=700&height=441)

Create Item, and in effects make it the Common event you created.

![](https://media.discordapp.net/attachments/673238851262742558/692509942619570221/Screen_Shot_2020-03-25_at_5.06.30_PM.png?width=702&height=441)

At the end of the Memory:

* If Party has Item:
* Transfer Player Variable A Player X Player Y
* ToggleHUD
* MemoryLaserUpdate
* ChangeTransparency
* Open Menu Screen
* Else
* Transfer Player
* Change Transparency
* Give Party Item
* NumArea(Area where you are) += 1
* NumTotal += 1

![](https://media.discordapp.net/attachments/673238851262742558/692509938710478848/Screen_Shot_2020-03-25_at_5.07.00_PM.png?width=622&height=442)