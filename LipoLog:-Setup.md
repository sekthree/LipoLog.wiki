# OpenTx - Lipo Log

***

Lipo log is a lua based script for opentx software that logs data when available: Labeled Lipo Pack, flight time, Fuel (mah), VFAS, & Cels. 

My goal is to analyze lipo packs and determine how long a brands pack lasts for the users style of flying, outside of blackbox logging. It stores logs by model name, and stores lipos globally. You can only view logs pertaining to a given model while THAT model is selected. Lipo Packs are global and thus can be seen and selected by ALL models, when a lipo pack is deleted it's deleted from available options from ALL models.

LipoLog comes with no warranty, and is a use at your own risk application, I take no responsibility on any effects it may have. I can only test the script with my current setups, and cannot know any conflicts with other setups without user/community input.

* Remote: Taranis X9D Plus - OpenTx 2.1.9 , Bootloader 2.1.8
* MultiRotor1: KISS FC, KISS 24a Esc's, Frsky XSR
* MultiRotor2: OmnibusF3, Tiger F30A Esc's, Frsky XSR
* MultiRotor3: Naze32Rev5, RotorGeeks 20a Esc's, Frsky D4R-ii

I will continue to develop the script along with any user input/recommendations. 

### ChangeLog:
* v1.0 - Initial release
* v1.1 - Layout change
* v1.2 - Lipo Name input, combobox changed to popup

## Setup:
1. Drop LipoLog.lua in the /SCRIPTS/TELEMETRY folder on your remotes SD card directory. 
2. Create a folder called LOGS under the /SCRIPTS/ directory.
3. Add the script to the telemetry screen, this can be achieved by scrolling to the last page (Telemetry) of the current model. Select a screen for the script to display (Screen 1-4), in the options select "Script", then select LipoLog.
![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10019989-240-screenshot-3.png)
4. From your main model screen Long press PAGE button, if you only added LipoLog to the telemetry screens you should immediately see the MAIN screen, otherwise short press the PAGE button to cycle through the availble telemetry screens until the LipoLog MAIN Screen is seen.

At anytime long pressing **EXIT** will exit telemetry screens and model screen will display. 

## NAVIGATION:
### MAIN Screen:
Initially No Lipo Packs have been added and at least ONE should be added. A "**_Please add a lipo pack_**" message should be displayed at this point.

![Initial Screen](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10019984-139-MAIN.PNG)

Press **MENU** to enter the MENU Screen.

If at least one lipo pack has been added, the screen will display: **Lipo Pack:** _lipoName_, **Write Flight Log**.

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10300710-67-Main%201.png)

Navigation between the two menu options, as well as popup options, can be done using the  **+** , **-** buttons
Pressing **ENT** when Lipo Pack is selected will result in a popup menu. When in the popup menu pressing **+**, **-** buttons will scroll through available lipo packs.

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10300669-66-POPUP.png)

**Write Flight Log** - when highlighted and **ENT** is pressed any data that is available will be written to a log file. Currently no indication if logging was successful. _**TO WRITE A LOG TELEMETRY MUST BE RECEIVING DATA. THIS ONLY OCCURS WHEN MULTIROTOR IS ARMED. FOR FC THAT PROVIDE FUEL(mah consumed), MULTIROTOR MUST STAY PLUGGED IN AT ALL TIMES!! FUEL IS RESET WHEN LIPO IS UNPLUGGED.**_


### MENU Screen:
At any time pressing **EXIT** will exit Menu screen and back to MAIN screen. 
Navigation between options can be achieved by pressing **+** , **-** buttons.

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10019986-246-MENU.PNG)

* **View Flight Logs ->** If any logs are available to view the screen will display the first log, if no logs are available screen will escape to mainScreen.
* **Add New Lipo Pack ->** Enters screen to enter a new Lipo pack.
* **Delete Things ->** Enters screen to delete lipo packs or logs.

### View Flight Logs:
![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10019990-192-VIEW%20LOG%202.PNG)
At any time pressing **EXIT** will exit log screen and back to Menu screen.
If any logs are available to view initially displays the first log. 
Displays the following if data was available at log time: Lipo Pack label, Flight Time (hr:min:sec), VFAS, Cels (Cel total), Fuel (mah).
Upper right hand corner displays current log page / total log pages.
If more than one log is available, logs can be cycled through by pressing **+**, **-** buttons.

### Add New Lipo Pack: 
At any time in this screen pressing **EXIT** will result in exiting to the MENU screen.
Navigation between options can be achieved by pressing **+** , **-** buttons.
Initially **Name**: will display. 

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10300670-26-ADD%20Lipo%20Name%201.png)

If a Lipo was added before then the previous lipo pack name will be displayed.
A blank label cannot be entered, only when a letter is visible/selected will the CONFIRM menu selection be visible. Lipo Names consist of seven characters, which can include blank spaces, letters A-Z, and numbers 0-9.
When the lipo name is highlighted and **ENT** is pressed, the cursor will start blinking indicating user input for the FIRST letter. With the cursor blinking letters can be cycled through by pressing **+**, **-** buttons. Pressing **ENT** will traverse the cursor to the second character position. ALL character positions will need to be traversed through to finish user input, cursor will no longer blink and word will be highlights. Once User input is complete **CONFIRM** can now be selected and **ENT** pressed to add lipo name, screen will escape to MENU screen.

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10300667-81-ADD%20Lipo%20Name%202.png)

If the Lipo Name has already been added an ERROR will display at the bottom of the screen indicating so, and CONFIRM will begin to blink. Pressing **ENT** will remove error and allow lipo name to be selected and changed.

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10300668-152-ERROR.png)

### Delete Things:
At any time pressing EXIT will result in exiting to the MENU screen. 
Navigation between options can be achieved by pressing + , - buttons.

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10019979-194-DELETE%20THINGS.PNG)

* **Select to Delete:** As with the MAIN screen a popup box will display when item is selected and **ENT** is pressed. Lipos will have had to already been added in order for this item to be select-able.  
* **Delete Selected Lipo** - Deletes the lipo pack that was selected in the drop down box. Currently deletes all duplicates. 
* **Delete ALL Lipos** - Deletes ALL available packs, _**CANNOT BE UNDONE**_ and packs will need to be Re-Added.
* **Delete ALL flight logs** - Deletes ALL flight logs for the current model, _**CANNOT BE UNDONE**_.

### BONUS:
For what it's worth, using this data can help analyze lipo packs trend. I haven't fully delved into how to sort the data but to see an example i graphed the data i currently had.

![](https://static.rcgroups.net/forums/attachments/6/7/4/3/4/9/a10300788-92-BlueSteel-graph.JPG)

* Pulse P = Pulse Graphene 4S, 1350mah, 95C
* Rev F = Revelectric 4S, 1200mah, 70C
* Rev H = Revelectric 4S, 1200mah, 70C
* Rline I = Tattu R-Line 4S, 1300mah, 95C
* Rline R = Tattu R-Line 4S, 1300mah, 75C
* Rline J = Tattu R-Line 4S, 1300mah, 95C
* Rline L = Tattu R-Line 4S, 1300mah, 75C
* Tattu T = Tattu 4S, 1300mah, 75C
* Tattu U = Tattu 4S, 1300mah, 75C
* TNGY G = Turnigy Graphene 4S, 1300mah, 65C
* TNGY N = Turnigy Graphene 4S, 1300mah, 65C
