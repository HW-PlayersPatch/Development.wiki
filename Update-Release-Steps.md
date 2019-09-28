When releasing a new version:

* Update build number in main menu.
* If deploying a test build, differentiate the patch name on the main menu and in the gametypes.
* Search for !!! in code, this indicates something needs work
* Compare files to v2.1 to find files that have no changes, and remove as needed. Note: some may be intended to over-ride campaign.big versions of the files, so compare to the prior build release too.
* Review all changes, and consider how they may impact other aspects of the game. Consider potential problems.
* Run script to generate Production Time files.
* Test starting a SP mission and a Skirmish game.
* Test a couple MP games online for syncs.
* etc.