If releasing a test build:
* Update the build number and add "Players Patch Test" in the following files: config.txt playerspatch_buildnumber.lua deathmatch.lua deathmatchhw1.lua deathmatchhw2.lua 

When releasing a new version:
* Search for !!! in code, this indicates something needs work.
* Compare files to v2.1 to find files that have no changes, and remove as needed (Note that even though Steam is on v2.3, GOG is still v2.1). Some files may be intended to over-ride campaign.big versions of the files, like the Hiigaran research files. So check if these files were included in the prior build release too and keep if needed.
* Review all changes, and consider how they may impact other aspects of the game. Consider potential problems.
* Ensure foreign language text in mission files aren't corrupted. This can happen when using VScode, so use Notepad++ for this.
* Ensure research changes are applied to SP and MP
* Run script to generate Production Time files.
* Test starting a SP mission and a Skirmish game.
* Test a couple MP games online for syncs.
* Update the build number and remove "Test" in the following files: config.txt playerspatch_buildnumber.lua deathmatch.lua deathmatchhw1.lua deathmatchhw2.lua
* Create build change list
* Update full change list
* Update Steam
* Create GOG release
* Promote/thank contributors
* Update balance files
* Pull dev into master as a build release.
* Increment the build number on dev, to prep for the next build.
* Update the build number and add "Players Patch Test" in the following files: config.txt playerspatch_buildnumber.lua deathmatch.lua deathmatchhw1.lua deathmatchhw2.lua