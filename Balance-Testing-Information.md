## Methods
* Gearbox Balance Screen
    * This is the best solution, however its currently only available in the internal developer version of the game.
* Start HWR twice and use LAN with MaxedStartingfleets.zip
    * https://github.com/HW-PlayersPatch/File_Share/tree/dev/Resources
* Complex mod's balancingmenu.lua
    * I think this is a primitive version of the Gearbox Balance Screen, but I forget.
* Past and Future mod's Ship Dual Gamemode
    * Like a super primitive version of the Gearbox Balance Screen.
* QuadS Balance Testing Maps.zip
    * Maps for balance testing. They crash on load, not sure how to get them to work.
* EatThePath's AutomatedTests.zip
    * What’s going on here is that the fight is being re-run and every time one side loses that side is allocated more
    ships for the next round. The outcomes of each fight, along with the starting counts and the duration of the fight,
    are printed to the log after each round.
* Mikali's HWR_PlayBalancingHWRM_v2_4_0.zip
    * This gamerule iterates through a list of ships, comparing the performance of one ship versus the performance of another. Using this method, one can gauge to some degree of accuracy the relative combat strength of each ship versus the others.


## Swarm Testing
_Matchups_
* Group 1
    * Hgn vs Hgn
    * Kus vs Kus
    * Hgn vs Kus
* Group 2
    * Hgn vs Vay
    * Kus vs Vay
    * Hgn vs Tai
    * Kus vs Tai
* Group 3
    * Vay vs Vay
    * Tai vs Tai
    * Vay vs Tai

_Units in Scope_
* Hiigaran
    * Hgn Scout 
    * Hgn Interceptor
    * Hgn Bomber
    * Hgn Gunship Corvette
    * Hgn Pulsar Corvette
    * Hgn Torpedo Frigate
    * Hgn Flak Frigate
    * Hgn DD
* Kushan
    * Kus Scout 
    * Kus Interceptor 
    * Kus Bomber 
    * Kus Defender 
    * Kus Cloaked Fighter 
    * Kus Light Corvette 
    * Kus Multigun Corvette 
    * Kus Heavy Corvette 
    * Kus Assault Frigate 
    * Kus Drone Frigate 
* Vaygr
    * Vay Scout
    * Vay Assault Craft
    * Vay Bomber
    * Vay Lance
    * Vay Missile Corvette
    * Vay Laser Corvette
    * Vay Assault Frigate
* Taiidan
    * Tai Scout 
    * Tai Interceptor 
    * Tai Bomber 
    * Tai Defender 
    * Tai Defense Fighter 
    * Tai Light Corvette 
    * Tai Multigun Corvette 
    * Tai Heavy Corvette 
    * Tai Assault Frigate 
    * Tai Defense Field Frigate 


## hw2c Tests
* Most tests are written on the internal beta forums, here's a few for reference.
* 20 Hiig Int vs 4 Hiig colls = 90sec (no upgrades, 2000health)
* Hiig Carrier vs 10 Hiig Ints = 230
* Hiig Mothership vs 10 Hiig Ints = 45sec
* Hiig Carrier vs 20 Hiig Bombers = 8 Bombers, 215sec
* Hiig Destroyer vs 20 Hiig Bombers = 1 DD in the deep red, 270sec 
* Hiig Carrier vs 16 Vaygr Laser = 15 laser, 163sec
* Hiig Destroyer vs 16 Vaygr Laser = 13 laser, 195sec