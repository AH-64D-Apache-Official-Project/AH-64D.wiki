# CBA Changes

I am happy to say that the CBA update has been released, and with over 10,000 changed lines of scripting code! A significant portion of the scripting has been rewritten, and it has been tidied up in general.

## How this update affects you

In terms of feature count, there are not significant changes but the infrastructural changes made it will be much easier to add more exciting features in the future!

The following changes have been made though:

### CBA custom controls

This mod in its history has used custom controls 1-20 for its additional controls. This has caused some issues with people getting conflicts and not being able to remap it. To fix this, we have moved across to CBA keybinds.

For 90% of you, this will make no difference. As a default, they are mapped to the custom controls that they were on originally, so you don't have to change anything if you are happy. For the 10% that do, it is just like any CBA controls, you can remap them there.

If you want to map it to a joystick, you must follow [this tutorial](https://github.com/CBATeam/CBA_A3/wiki/Bind-Addon-Key-Actions-to-Joystick-Buttons).

### Click helper

The click helper has been added back into the mod, telling you the name of the control that you are over! Once you have enough experience, you can disable it using ...

### Settings

We have added the ability to use CBA settings to customise your user experience. The two that are available currently are:

* Rearm time - the time to rearm the apache using the menu
* Click helper - whether the aforementioned helper is enabled

### Missile guidance

This has been rewritten. For more information on this, look at [this page](Hellfire-Missile-Operation)).

### Apache synchronisation

Where they should be, the variables om the apache have been synchronised correctly now. A full audit of every variable in the mod was performed and whether it should be shared was checked. The following things are now crewstation-independent (if you change it, it will also be changed for the other pilot):

* FCR mode
* IHADSS Mode
* IHADSS Bobup mode position
* Waypoint information
* Currently selected waypoint
* Currently selected PFZ
* Targets shot at list
* TSD filter

This should help crew cohesion.