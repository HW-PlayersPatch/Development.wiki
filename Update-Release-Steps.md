When releasing a new version:

* Search for !!! in code, this indicates something needs work
* Update build number in main menu.
* If deploying a test build, differentiate the patch name on the main menu and in the gametypes.
* Compare files to v2.1 to find files that have no changes, and remove as needed. Note: some may be intended to over-ride campaign.big versions of the files, so compare to the prior build release too.
* Review all changes, and consider how they may impact other aspects of the game. Consider potential problems.
* Run script to generate Production Time files.
* Test starting a SP mission and a Skirmish game.
* etc.