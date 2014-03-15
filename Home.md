Designed for Australis. Firefox minimum version 29.0a1

###Design Notes
* Currently selected tab title should be prefixed with `PROFILE_NAME :: ` so in task bar of Windows/OS, people can easily identify which window belongs to which profile
  * ONLY do this if multiple profiles are open
  * This is the alternative to my thought of seperating the items on task bar or colorizing them somehow to differentiate profiles when looking at task bar
  * Try to append file to the " - Mozilla Firefox"
* Advanced Options
  * Pick a profile to start by default
  * Right clicking profile starts it in offline mode
  * Middle clicking starts it in safe mode
  * Option to show profile icon at top left like Chrome
* Should be able to edit profile name and icon right from label in panel-based menu
* On click "Create New Profile" it should open the new profile instantly, so have one preloaded in the back or something
* Hotkey if press it will restart current profile, if press and hold it will restart in safe mode
* If holding shift while clicking on a profile from a menu it should launch it in safe mode

####Future
* Plan to password protect profiles, should be same as master password, should prompt before loading FF, so might not be able to use master pw