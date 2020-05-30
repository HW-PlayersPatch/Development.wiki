<div class="header">

<div class="header2">

<div class="headertitle">

Homeworld 2 : [FunctionaddAbility](FunctionaddAbility.html)

</div>

<span style="padding-left: 10px">**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)</span>

</div>

</div>

<div class="page" ondblclick="document.location=&#39;http://wiki.hw2.info/FunctionaddAbility/edit&#39;;">

**addAbility(\<rShipTable\>, \<sAbilityName\>, ...see Abilities...)**  
  
**Description**  

<div class="indent">

Adds an ability to the ship, such as the ability to attack, cloak, or turn on a defense field. Found in ".ship" files.  
Most abilities can either start out active or inactive. If inactive, the ability can be activated by researching an upgrade or building a subsystem (or by another ship using the [addShipAbility](FunctionAddShipAbility.html) function).

</div>

  
**Example**  

<div class="indent">

Depends on the ability. See below...

</div>

  
**Arguments**  

<div class="indent">

**\<rShipTable\>:** this will generally be a reference **NewShipType**.  
**\<sAbilityName\>:** the name of the ability.  
**... :** Depends on the ability. See below...

</div>

  

-----

  

### Abilities

  

  - **MoveCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "MoveCommand", \<bIsActive\>, \<bOneShot\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "MoveCommand", 1, 0)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<bOneShot\>**: can the ship move only a total of one times (e.g., platforms)? (0 = no, 1 = yes)

</div>

</div>

</div>

  
  

  - **CanDock**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CanDock", \<bIsActive\>, \<bByPlayer\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "CanDock", 1, 0)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<bByPlayer\>**: can the player issue this command (otherwise, it can only be triggered via scripting)? (0 = no, 1 = yes)

</div>

</div>

</div>

  
  

  - **CanLaunch**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CanLaunch")**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "CanLaunch")`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

No additional arguments.

</div>

</div>

</div>

  
  

  - **ShipHold**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "ShipHold", \<bIsActive\>, \<fDropoffRate\>, \<iShipholdSize\>, \<sUnknown\>, \<sDockFamilyList\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "ShipHold", 1, 40, 10, "rallypoint", "Fighter, Corvette, Utility", 35, {Fighter = "12"}, {Corvette = "75"})`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active) <span class="notes">Note: this determines whether ships can dock and collectors come to this ship for resource dropoff. Also required for autolaunch.</span>  
**\<fDropoffRate\>**: the number of RUs that can be unloaded here per second. <span class="notes">Note: for Hgn\_carrier/Vgr\_resourcecollector, 40 -\> 5 s, 4 -\> 50 s.</span>  
**\<iShipholdSize\>**: the total number of ships that can dock within the shiphold.  
**\<sEffectName\>**: the name of the effect to use for the rally point.  
**\<sDockFamilies\>**: a comma-separated list of dock families that may stay in the shiphold when docked.  
**\<fRepairRate\>**: the number of HP repaired per second (or per turn. dunno).  
**\<tRepairException1\>** thru **\<tRepairException4\>**: exceptions that override \<fRepairRate\> for the specified dock family.

</div>

</div>

</div>

  
  

  - **ParadeCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "ParadeCommand", \<bIsActive\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "ParadeCommand", 1)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)

</div>

</div>

</div>

  
  

  - **WaypointMove**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "WaypointMove")**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "WaypointMove")`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

No additional arguments.

</div>

</div>

</div>

  
  

  - **CaptureCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CaptureCommand", \<bIsActive\>, \<fLatchOffset\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "CaptureCommand", 1, -50)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fLatchOffset\>**: offset from target's latch point.

</div>

</div>

</div>

  
  

  - **SalvageCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "SalvageCommand", \<bIsActive\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "SalvageCommand", 1)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)

</div>

</div>

</div>

  
  

  - **HyperspaceCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "HyperspaceCommand", \<bIsActive\>, \<fCostFactor\>, \<fCostMin\>, \<fCostMax\>, \<fRecoveryTime\>, \<fTransitTime\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "HyperSpaceCommand", 0, 1, 600, 1200, 0, 3)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fCostFactor\>**: multiplier for the cost of hyperspace.  
**\<fCostMin\>**: minimum RU cost of hyperspacing.  
**\<fCostMax\>**: maximum RU cost of hyperspacing.  
**\<fRecoveryTime\>**: hyperspace recovery time. <span class="notes">Note: this is kind of vague. -Mikail - this denotes time it takes till the ship responds to orders after arrival - Daton</span>  
**\<fTransitTime\>** hyperspace transit time. <span class="notes">Note: this is kind of vague. -Mikail - this denotes time it takes for the ship to arrive at the destination once it starts moving - Daton</span>

</div>

</div>

</div>

  
  

  - **CanAttack**

  

<div class="indent">

<div class="indent">

**addAbility("NewShipType", "CanAttack", \<bIsActive\>, \<iNumberOfShips\>, \<bKamikaze\>, \<bInterpolate\>, \<fSplitDelay\>, \<fDistanceMultiplier\>, \<sAttackFamilies\>, \<sAttackStyle\>, \<tStyleException1\>, ..., \<tStyleExceptionN\>)**  
  
**Example**  

<div class="indent">

`addAbility(NewShipType, "CanAttack", 1, 1, 0, 0, 0.35, 1.5, "Fighter, Corvette, Frigate, Utility, SmallCapitalShip, BigCapitalShip", "Frontal", {Fighter = "MoveToTargetAndShoot"}, {Corvette = "MoveToTargetAndShoot"}, {Munition = "MoveToTargetAndShoot"}, {SubSystem = "FrontalVsSubSystem"})`  

</div>

</div>

  

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<iNumberOfShips\>**: the number of ships in micro formations that ships form in combat (a value of 2 would cause the fighters to break in pairs).  
**\<bKamikaze\>**: can the ship use kamikaze tactics? <span class="notes">Note: evillejedi's hotkey functions enable the player to use this in game, see [this thread](http://forums.relicnews.com/showthread.php?t=61049)![http://forums.relicnews.com/showthread.php?t=61049](http://wiki.hw2.info/images/url.png).</span>  
**\<bInterpolate\>**: can the ship interpolate targets?  
**\<fSplitDelay\>**: the delay between formation splitting (in seconds).  
**\<fDistanceMultiplier\>**: the distance multiplier from target before attack styles get control.  
**\<sAttackFamilies\>**: a comma-separated list of attack families, in order of highest to lowest attack priority.  
**\<sAttackStyle\>**: the default method (style) that the ship will use to engage all targets.  
**\<StyleException1\>** thru **\<tStyleExceptionN\>**: exceptions that override \<sDefaultAttack\> for the specified family.

</div>

</div>

</div>

  
  

  - **GuardCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "GuardCommand", \<bIsActive\>, \<fGuardRadius\>, \<fGuardDistance\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "GuardCommand", 1, 3000, 1000)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fGuardRadius\>**: the radius from the guarded ship within which an enemy ship fall for the guarding ship to pursue it.  
**\<fGuardDistance\>**: the distance from the guarded ship that the guarding ship will hover.

</div>

</div>

</div>

  
  

  - **Harvest**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "Harvest", \<bIsActive\>, \<fCapacity\>, \<fHarvestRate\>, \<fHarvestRadius\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**  

<div class="indent">

`addAbility(NewShipType, "Harvest", 1, 300, 4, 8)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fCapacity\>**: the ship can carry this many RUs before having to go unload.  
**\<fHarvestRate\>**: the collector can harvest this many RUs per second.  
**\<fHarvestRadius\>**: the distance from the resource object that the ship will hover while harvesting.

</div>

</div>

</div>

  
  

  - **CanBuildShips**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CanBuildShips", \<bIsActive\>, \<sBuildFamilies\>, \<sDisplayFamilies\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "CanBuildShips", 1, "Fighter_Vgr,  Corvette_Vgr,  Utility_Vgr,  Frigate_Vgr,  SubSystem_Vgr,  Platform_Vgr,  Shipyard_Vgr,  Probe_Vgr", "Utility,  Fighter,  Corvette,  Frigate,  Platform,  SubSystemModule,  SubSystemSensors,  Capital")`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<sBuildFamilies\>**: a comma-separated list of build families that the ship can build.  
**\<sDisplayFamilies\>**: a comma-separated list of display families that the ship can build.

</div>

</div>

</div>

  
  

  - **FormHyperspaceGateCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "FormHyperspaceGateCommand", \<bIsActive\>, \<fEnterRadius\>, \<fExitRadius\>, \<fCostToLink\>, \<fCostToJump\>)**  
  
**Example**  

<div class="indent">

`addAbility(NewShipType, "FormHyperspaceGateCommand", 1, 1000, 500, 1000, 0)`  

</div>

  
**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fEnterRadius\>**: the radius from the gate that ships will enter.  
**\<fExitRadius\>**: the radius from the gate that ships will exit.  
**\<fCostToLink\>**: the cost to link two gates.  
**\<fCostToJump\>**: the cost to jump, per squadron.

</div>

</div>

</div>

  
  

  - **HyperspaceViaGateCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "FormHyperspaceGateCommand", \<bIsActive\>, \<fTransitTime\>, \<fCostMultiplier\>, \<fDamageMultiplier\>)**  
  
**Example**  

<div class="indent">

`addAbility(NewShipType, "HyperspaceViaGateCommand", 1, 3, 1, 0.3)`  

</div>

  
**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fTransitTime\>**: hyperspace transit time.  
**\<fCostMultiplier\>**: multiplier for the cost of using a gate. Multiply this by the gate's cost to work out how much using a gate costs.  
**\<fDamageMultiplier\>**: damage due to gate destruction. Multiply this by the max health to ge the damage taken if we are in hyperspace and the gate blows up.

</div>

</div>

</div>

  
  

  - **CanBeCaptured**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CanBeCaptured", \<fCaptureTime\>, \<fSlowFactor\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "CanBeCaptured", 160, 0.1)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<fCaptureTime\>**: the amount of time it takes for the ship to be captured.  
**\<fSlowFactor\>**: the ship is slowed by this factor when being captured.

</div>

</div>

</div>

  
  

  - **CanBeSalvaged**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CanBeSalvaged")**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`  ` <span class="notes">Note: Function used in single player mission to salvage offline Mover. See file kpr\_mover\_salvage.ship for example. Also note that dock family is set to large salvage. not sure if that makes a difference to functionality though. -nyram</span>

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

No additional arguments.

</div>

</div>

</div>

  
  

  - **SensorPing**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "SensorPing", \<bIsActive\>, \<bInfinitePing\>, \<fPingDuration\>, \<fDetectionStrength\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "SensorPing", 0, 1, 10, 2.5)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<bInfinitePing\>**: Set this to true if sensor-ping extends the ship's primary sensor range to infinity. Set this to false if the primary sensor range is only extended to the secondary sensor range.  
**\<fPingDuration\>**: the amount of time the ping lasts (in seconds).  
**\<fDetectionStrength\>**: the anti-cloak detection strength.

</div>

</div>

</div>

  
  

  - **CanBeRepaired**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CanBeRepaired")**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "CanBeRepaired")`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

No additional arguments.

</div>

</div>

</div>

  
  

  - **RepairCommand**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "RepairCommand", \<bIsActive\>, \<fHoverDistance\>, \<fRepairRate\>, \<tRepairException1\>, ..., \<tRepairExceptionN\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "RepairCommand", 0, 500, 9, {SuperCap = "18",}, {Flagship = "18",})`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fHoverDistance\>**: the ship will remain this far from the target when not repairing.  
**\<fRepairRate\>**: number of HP restored per turn (1 turn = 0.1 seconds).  
**\<tRepairException1\>** thru **\<tRepairExceptionN\>**: overrides \<fRepairRate\> for the named dock family.

</div>

</div>

</div>

  
  

  - **CloakAbility**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "CloakAbility", \<bIsActive\>, \<iCloakNumber\>, \<fCloakRadius\>, \<fEnergyCutoff\>, \<fEnergyUsage\>, \<fEnergyCost\>, \<fEnergyRegen\>, \<fEnergyMinimum\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**  

<div class="indent">

`addAbility(NewShipType, "CloakAbility", 1, 2, 2000, 0, 1, 100, 0.6, 200)`  

</div>

  
**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<iCloakNumber\>**: value of cloaking. <span class="notes">note: this is kind of vague. -Mikail</span> <span class="notes">In tuning.xls, they say it is assessed against the enemy sensor detection strength to determine if the ship is detected -SunTzu</span>  
**\<fCloakRadius\>**: the radius within which other ships will also be cloaked.  
**\<fEnergyCutoff\>**: if the remaining energy is this much or lower, the ship will decloak.  
**\<fEnergyUsage\>**: amount of energy used per second while cloaked.  
**\<fEnergyCost\>**: amount of energy used to initiate cloak.  
**\<fEnergyRegen\>**: amount of energy recharged per second.  
**\<fEnergyMinimum\>**: minimum amount of energy required for the ship to cloak.

</div>

</div>

</div>

  
  

  - **SpecialAttack**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "SpecialAttack", \<bIsActive\>, \<sAttackName\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**  

<div class="indent">

`addAbility(NewShipType, "SpecialAttack", 0, "EMP")`  

</div>

  
**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<sAttackName\>**: the name of the special attack.

</div>

</div>

</div>

  
  

  - **RetireAbility**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "RetireAbility", \<bIsActive\>, \<bDisabledByRace\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "RetireAbility", 1, 1)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<bDisabledByRace\>**: is the ability disabled when in the possession of a player of another race? (0 = no, 1 = yes)

</div>

</div>

</div>

  
  

  - **MinelayerAbility**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "MinelayerAbility", \<bIsActive\>, \<bTimeToLay\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "MinelayerAbility", 1, 3.5)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<bTimeToLay\>**: the amount of time required to lay a mine (in seconds).  
`  ` <span class="notes">Note: this ability must be enable if you want the ship able to shoot attackable missile</span>

</div>

</div>

</div>

  
  

  - **DefenseFieldAbility**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "DefenseFieldAbility", \<bIsActive\>, \<bIsEngaged\>, \<fFieldRadius\>, \<fEnergyUsage\>, \<fEnergyCutoff\>, \<fEnergyCost\>, \<fEnergyRegen\>, \<fEnergyMinimum\>, \<sEffectName\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**  

<div class="indent">

`addAbility(NewShipType, "DefenseFieldAbility", 1, 0, 1200, 200, 200, 1, 0.6, 0, "defensefield_sphere_spray")`  

</div>

  
**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<bIsEngaged\>**: is the defense field turned on by default? (0 = field begins off, 1 = field begins on)  
**\<fFieldRadius\>**: the radius within which other ships will be defended.  
**\<fEnergyUsage\>**: amount of energy.  
**\<fEnergyCutoff\>**: if the remaining energy is \<=\[maximum - this\] , you can disengage manually the ability.  
**\<fEnergyCost\>**: amount of energy used per second (if set to 1, it uses 10 per second).  
**\<fEnergyRegen\>**: amount of energy recharged per second when ability is off.(if set to 1 it recharges 10 per second)  
**\<fEnergyMinimum\>**: if the remaining energy is \>=\[maximum - this\] , you can engage the ability.  
**\<sEffectName\>**: the name of the effect that determines the appearance of the field.

</div>

</div>

</div>

  
  

  - **DefenseFieldShieldAbility**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "DefenseFieldShieldAbility", \<bIsActive\>, \<fShieldRadius\>, \<fFieldMultiplier\>, \<fNebulaMultiplier\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**  

<div class="indent">

`addAbility(NewShipType, "DefenseFieldShieldAbility", 0, 1200, 0, 0)`  

</div>

  
**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<fShieldRadius\>**: the radius within which other ships are protected (should be the same as the \<fFieldRadius\> of the defense field ability.  
**\<fDustCloudMultiplier\>**: the amount of damage the ship receives fron dust clouds is factored by this amount.  
**\<fNebulaMultiplier\>**: the amount of damage the ship receives from nebulae is factored by this amount.

</div>

</div>

</div>

  
  

  - **HyperspaceInhibitorAbility**

  

<div class="indent">

<div class="indent">

**addAbility(\<rShip\>, "HyperspaceInhibitorAbility", \<bIsActive\>, \<bInhibitorRadius\>)**

</div>

</div>

  

<div class="indent">

<div class="indent">

**Example**

</div>

</div>

  

<div class="indent">

<div class="indent">

<div class="indent">

`addAbility(NewShipType, "HyperspaceInhibitorAbility", 0, 12000)`

</div>

</div>

</div>

  

<div class="indent">

<div class="indent">

**Arguments**  

<div class="indent">

**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 = active)  
**\<bInhibitorRadius\>**: the radius within which other ships are affected by the ability.

</div>

</div>

</div>

  
  
**Related Pages:**  

[addShipAbility()](FunctionAddShipAbility.html)

[Information Provided by mecha](http://forums.relicnews.com/showthread.php?s=&threadid=18156)![http://forums.relicnews.com/showthread.php?s=\&threadid=18156](http://wiki.hw2.info/images/url.png)

[Function Reference](FunctionReference.html)

</div>

<div class="commentsheader">

<span id="comments"> </span>Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionaddAbility?show_comments=0)\]

</div>

<div class="comment">

<span id="comment_6"></span>Added function description.  
Added [CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page") example.  
Improved or added descriptions to almost all arguments for [CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page"), [CloakAbility](http://wiki.hw2.info/CloakAbility/edit "Create this page"), [DefenseFieldAbility](DefenseFieldAbility.html), and [DefenseFieldShieldAbility](http://wiki.hw2.info/DefenseFieldShieldAbility/edit "Create this page").  
Fixed double-double quote typo with ability names.  
Fixed [CloakAbility](http://wiki.hw2.info/CloakAbility/edit "Create this page") example.

<div class="commentinfo">

\-- [RangerHW](RangerHW.html) (2003-10-08 11:18:59)

</div>

</div>

<div class="comment">

<span id="comment_15"></span>Fixed 3rd argument for [CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page"). Even though it's obsolete, it's still in there. Info from original post by Mecha.

<div class="commentinfo">

\-- [TmPhoenix](http://wiki.hw2.info/TmPhoenix/edit "Create this page") (2003-10-12 15:33:48)

</div>

</div>

<div class="comment">

<span id="comment_87"></span>Is the [CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page") ability limited to eight exceptions?

<div class="commentinfo">

\-- [MiKail](MiKail.html) (2004-01-24 18:23:13)

</div>

</div>

<div class="comment">

<span id="comment_88"></span>Where can I find a full list of abilities?

<div class="commentinfo">

\-- [MiKail](MiKail.html) (2004-01-24 18:50:06)

</div>

</div>

<div class="comment">

<span id="comment_253"></span>Can't change the [DefenseFieldAbility](DefenseFieldAbility.html). There are errors in it. Here are the correct arguments:  
1\. Ability Enabled By Default (Boolean)  
2\. Field On By Default (Boolean)  
3\. Radius to Defend Other Ships  
4\. Energy Reserve (Energy available in storage)  
5\. Min Energy Before Enabled (Minimum amount of energy needed before the ship can turn on the field.)  
6\. Energy Consumption Rate (Amount of energy used per unit time to maintain the field.)  
7\. Recharge Rate (Amount of energy recharged per unit time.)  
8\. Unknown  
9\. Effect File Name (Determines the appearance of the field based.)

<div class="commentinfo">

\-- [PaulTWang](PaulTWang.html) (2004-10-24 21:24:21)

</div>

</div>

<div class="comment">

<span id="comment_254"></span>I just realized how strangely the developer programmed this ability. Read the [DefenseFieldAbility](DefenseFieldAbility.html) comment page for my updated list.

<div class="commentinfo">

\-- [PaulTWang](PaulTWang.html) (2004-10-24 22:22:04)

</div>

</div>

<div class="comment">

<span id="comment_323"></span>[DefenseFieldAbility](DefenseFieldAbility.html) now corrected

<div class="commentinfo">

\-- AMontpellier-152-1-41-49.w81-251.abo.wanadoo.fr (2005-11-15 11:27:53)

</div>

</div>

<div class="comment">

<span id="comment_344"></span>Removed the hesitation about kamikaze attacks. They do work.

<div class="commentinfo">

\-- [SunTzu](SunTzu.html) (2006-01-18 15:23:46)

</div>

</div>

<div class="comment">

<span id="comment_470"></span>While tweaking cloaking on a ship, I noticed the \<fEnergyCutoff\> on [CloakAbility](http://wiki.hw2.info/CloakAbility/edit "Create this page") is wrong. It should be \<fMaxEnergy\> or something similar.

<div class="commentinfo">

\-- [PaulDiederich](http://wiki.hw2.info/PaulDiederich/edit "Create this page") (2006-05-12 21:00:23)

</div>

</div>

<div class="commentform">

</div>

<div class="footer">

[Page History](http://wiki.hw2.info/FunctionaddAbility/history "Click to view recent edits to this page") :: [2007-09-01 13:12:41](http://wiki.hw2.info/FunctionaddAbility/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionaddAbility/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [NickersonM](NickersonM.html) :: Search:

</div>

<div class="smallprint">

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

</div>

<div class="smallprint">

Page was generated in 0.3109 seconds

</div>
