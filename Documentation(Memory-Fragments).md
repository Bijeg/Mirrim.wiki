Item:
Create a Common Event that transfers the player to the beginning of the memory.
Common Event:
* Variable A = PlayerX
* Variable B = PlayerY
* TransferPlayer
* ToggleHUD
Create Item, and in effects make it the Common event you created.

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