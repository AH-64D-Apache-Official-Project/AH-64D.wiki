 - Custom mod system Official apache changlog For Post CBA Compat - Rosd6(ollieollieolllie)
List of changes from the steam version to the dev version

1st - rewrote the mod to add CBA compat rewriting so much stuff that the specifics can't be written up in a changelog & it mostly rewrites the backend (Mattysmith22)
(basics outcome of this change is major mod optimization using CBA functions and error fixes)

## Ongoing Changelog
 - CBA compat change has brought control options so you can bing keys to functions (Mattysmith22)
 - New AFM flight profile (BradMick)
 - missile tracking lag reduction on servers
 - Sound rework with the MPD Buttons and engine panel
 - Engine panel Rework to be more realistic (Mattysmith22)
 - Longbow radar script Rewrite (scripted radar now turns on with the vanilla radar controls "LCTRL + R")
 - Cscope Screen zone has been expanded so it's no longer restricted to the bottom-right section of the screen
 - Cscope range has been increased so stored data can be seen past 8KM On TADS
 - Vanilla Arma 3 missile flight trajectories 
 - ECM script rework// now only one Warning per missile & jamming Values // IR 60%, RF 70%, UNK 70%
 - Cscope marker for Known anti-air units
 - Removal of auto hover cyclic detection disabling system
 - PNVS monocle PIP has a slightly less transparent background
 - Alternate sensor display so pilot sees gunner camera direction & gunner sees pilot camera direction
 - Added proper 3D M130 flares dispenser on the tail
 - Fixed ACRE intercom preventing racks radio PTTs usage
 - Fixed AGM-144 max altitude launch
 - Fixed skin locality issue
 - Fixed 300 rounds magazine upon rearming
 - Added A3TI full compatibility
 - Reduced burst limit cooldown to 1 second instead of 3 seconds
 - Complete weapon sounds overhaul based on JSRS shaders
 - Fixed rotor blur shadow
 - Changed default loadout for the FCR variant
 - Fixed turning off the engine when a player gets in cargo
 - Adjusted landing light strength and direction

## Stuff that has changed but might be mute after future updates
 - Rearming time changeable as server config ( will disappear with vanilla pylon update)
 - M230 & Laser are unstable & jittery (Known unintentional bug from CBA update)
 - Rearming locality issues when rearming with two people present on airframe (will be fixed with vanilla pylon update)

## Upcoming updates
 - Vanilla pylon system (requires ace to configure pylon mid mission)
 - Target point tracking (LCTRL + T)

## Currently broken items
 - Cscope still flickers when presented with more than 16 targets