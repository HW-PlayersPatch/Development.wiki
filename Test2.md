---
description: Homeworld 2 Scripting Wiki
keywords: 'homeworld, 2, scripting, lua, karos, graveyard'
title: 'Homeworld 2: FunctionaddAbility'
---

::: {.header}
::: {.header2}
::: {.headertitle}
Homeworld 2 : [FunctionaddAbility](FunctionaddAbility.html)
:::

[**[Function Reference](FunctionReference.html)** :: [Scope
Reference](ScopeReference.html) :: [Variable
Reference](VariableReference.html)]{style="padding-left: 10px"}
:::
:::

::: {.page ondblclick="document.location='http://wiki.hw2.info/FunctionaddAbility/edit';"}
**addAbility(\<rShipTable\>, \<sAbilityName\>, \...see Abilities\...)**\
\
**Description**\

::: {.indent}
Adds an ability to the ship, such as the ability to attack, cloak, or
turn on a defense field. Found in \".ship\" files.\
Most abilities can either start out active or inactive. If inactive, the
ability can be activated by researching an upgrade or building a
subsystem (or by another ship using the
[addShipAbility](FunctionAddShipAbility.html) function).
:::

\
**Example**\

::: {.indent}
Depends on the ability. See below\...
:::

\
**Arguments**\

::: {.indent}
**\<rShipTable\>:** this will generally be a reference **NewShipType**.\
**\<sAbilityName\>:** the name of the ability.\
**\... :** Depends on the ability. See below\...
:::

\

------------------------------------------------------------------------

\

### Abilities

\

-   **MoveCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"MoveCommand\", \<bIsActive\>, \<bOneShot\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "MoveCommand", 1, 0)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<bOneShot\>**: can the ship move only a total of one times (e.g.,
platforms)? (0 = no, 1 = yes)
:::
:::
:::

\
\

-   **CanDock**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CanDock\", \<bIsActive\>, \<bByPlayer\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "CanDock", 1, 0)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<bByPlayer\>**: can the player issue this command (otherwise, it can
only be triggered via scripting)? (0 = no, 1 = yes)
:::
:::
:::

\
\

-   **CanLaunch**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CanLaunch\")**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "CanLaunch")`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
No additional arguments.
:::
:::
:::

\
\

-   **ShipHold**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"ShipHold\", \<bIsActive\>, \<fDropoffRate\>,
\<iShipholdSize\>, \<sUnknown\>, \<sDockFamilyList\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "ShipHold", 1, 40, 10, "rallypoint", "Fighter, Corvette, Utility", 35, {Fighter = "12"}, {Corvette = "75"})`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active) [Note: this determines whether ships can dock and collectors
come to this ship for resource dropoff. Also required for
autolaunch.]{.notes}\
**\<fDropoffRate\>**: the number of RUs that can be unloaded here per
second. [Note: for Hgn\_carrier/Vgr\_resourcecollector, 40 -\> 5 s, 4
-\> 50 s.]{.notes}\
**\<iShipholdSize\>**: the total number of ships that can dock within
the shiphold.\
**\<sEffectName\>**: the name of the effect to use for the rally point.\
**\<sDockFamilies\>**: a comma-separated list of dock families that may
stay in the shiphold when docked.\
**\<fRepairRate\>**: the number of HP repaired per second (or per turn.
dunno).\
**\<tRepairException1\>** thru **\<tRepairException4\>**: exceptions
that override \<fRepairRate\> for the specified dock family.
:::
:::
:::

\
\

-   **ParadeCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"ParadeCommand\", \<bIsActive\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "ParadeCommand", 1)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)
:::
:::
:::

\
\

-   **WaypointMove**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"WaypointMove\")**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "WaypointMove")`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
No additional arguments.
:::
:::
:::

\
\

-   **CaptureCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CaptureCommand\", \<bIsActive\>,
\<fLatchOffset\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "CaptureCommand", 1, -50)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fLatchOffset\>**: offset from target\'s latch point.
:::
:::
:::

\
\

-   **SalvageCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"SalvageCommand\", \<bIsActive\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "SalvageCommand", 1)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)
:::
:::
:::

\
\

-   **HyperspaceCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"HyperspaceCommand\", \<bIsActive\>,
\<fCostFactor\>, \<fCostMin\>, \<fCostMax\>, \<fRecoveryTime\>,
\<fTransitTime\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "HyperSpaceCommand", 0, 1, 600, 1200, 0, 3)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fCostFactor\>**: multiplier for the cost of hyperspace.\
**\<fCostMin\>**: minimum RU cost of hyperspacing.\
**\<fCostMax\>**: maximum RU cost of hyperspacing.\
**\<fRecoveryTime\>**: hyperspace recovery time. [Note: this is kind of
vague. -Mikail - this denotes time it takes till the ship responds to
orders after arrival - Daton]{.notes}\
**\<fTransitTime\>** hyperspace transit time. [Note: this is kind of
vague. -Mikail - this denotes time it takes for the ship to arrive at
the destination once it starts moving - Daton]{.notes}
:::
:::
:::

\
\

-   **CanAttack**

\

::: {.indent}
::: {.indent}
**addAbility(\"NewShipType\", \"CanAttack\", \<bIsActive\>,
\<iNumberOfShips\>, \<bKamikaze\>, \<bInterpolate\>, \<fSplitDelay\>,
\<fDistanceMultiplier\>, \<sAttackFamilies\>, \<sAttackStyle\>,
\<tStyleException1\>, \..., \<tStyleExceptionN\>)**\
\
**Example**\

::: {.indent}
`addAbility(NewShipType, "CanAttack", 1, 1, 0, 0, 0.35, 1.5, "Fighter, Corvette, Frigate, Utility, SmallCapitalShip, BigCapitalShip", "Frontal", {Fighter = "MoveToTargetAndShoot"}, {Corvette = "MoveToTargetAndShoot"}, {Munition = "MoveToTargetAndShoot"}, {SubSystem = "FrontalVsSubSystem"})`\
:::
:::

\

::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<iNumberOfShips\>**: the number of ships in micro formations that
ships form in combat (a value of 2 would cause the fighters to break in
pairs).\
**\<bKamikaze\>**: can the ship use kamikaze tactics? [Note:
evillejedi\'s hotkey functions enable the player to use this in game,
see [this
thread](http://forums.relicnews.com/showthread.php?t=61049){.ext}![http://forums.relicnews.com/showthread.php?t=61049](http://wiki.hw2.info/images/url.png).]{.notes}\
**\<bInterpolate\>**: can the ship interpolate targets?\
**\<fSplitDelay\>**: the delay between formation splitting (in
seconds).\
**\<fDistanceMultiplier\>**: the distance multiplier from target before
attack styles get control.\
**\<sAttackFamilies\>**: a comma-separated list of attack families, in
order of highest to lowest attack priority.\
**\<sAttackStyle\>**: the default method (style) that the ship will use
to engage all targets.\
**\<StyleException1\>** thru **\<tStyleExceptionN\>**: exceptions that
override \<sDefaultAttack\> for the specified family.
:::
:::
:::

\
\

-   **GuardCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"GuardCommand\", \<bIsActive\>,
\<fGuardRadius\>, \<fGuardDistance\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "GuardCommand", 1, 3000, 1000)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fGuardRadius\>**: the radius from the guarded ship within which an
enemy ship fall for the guarding ship to pursue it.\
**\<fGuardDistance\>**: the distance from the guarded ship that the
guarding ship will hover.
:::
:::
:::

\
\

-   **Harvest**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"Harvest\", \<bIsActive\>, \<fCapacity\>,
\<fHarvestRate\>, \<fHarvestRadius\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**\

::: {.indent}
`addAbility(NewShipType, "Harvest", 1, 300, 4, 8)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fCapacity\>**: the ship can carry this many RUs before having to go
unload.\
**\<fHarvestRate\>**: the collector can harvest this many RUs per
second.\
**\<fHarvestRadius\>**: the distance from the resource object that the
ship will hover while harvesting.
:::
:::
:::

\
\

-   **CanBuildShips**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CanBuildShips\", \<bIsActive\>,
\<sBuildFamilies\>, \<sDisplayFamilies\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "CanBuildShips", 1, "Fighter_Vgr,  Corvette_Vgr,  Utility_Vgr,  Frigate_Vgr,  SubSystem_Vgr,  Platform_Vgr,  Shipyard_Vgr,  Probe_Vgr", "Utility,  Fighter,  Corvette,  Frigate,  Platform,  SubSystemModule,  SubSystemSensors,  Capital")`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<sBuildFamilies\>**: a comma-separated list of build families that
the ship can build.\
**\<sDisplayFamilies\>**: a comma-separated list of display families
that the ship can build.
:::
:::
:::

\
\

-   **FormHyperspaceGateCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"FormHyperspaceGateCommand\", \<bIsActive\>,
\<fEnterRadius\>, \<fExitRadius\>, \<fCostToLink\>, \<fCostToJump\>)**\
\
**Example**\

::: {.indent}
`addAbility(NewShipType, "FormHyperspaceGateCommand", 1, 1000, 500, 1000, 0)`\
:::

\
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fEnterRadius\>**: the radius from the gate that ships will enter.\
**\<fExitRadius\>**: the radius from the gate that ships will exit.\
**\<fCostToLink\>**: the cost to link two gates.\
**\<fCostToJump\>**: the cost to jump, per squadron.
:::
:::
:::

\
\

-   **HyperspaceViaGateCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"FormHyperspaceGateCommand\", \<bIsActive\>,
\<fTransitTime\>, \<fCostMultiplier\>, \<fDamageMultiplier\>)**\
\
**Example**\

::: {.indent}
`addAbility(NewShipType, "HyperspaceViaGateCommand", 1, 3, 1, 0.3)`\
:::

\
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fTransitTime\>**: hyperspace transit time.\
**\<fCostMultiplier\>**: multiplier for the cost of using a gate.
Multiply this by the gate\'s cost to work out how much using a gate
costs.\
**\<fDamageMultiplier\>**: damage due to gate destruction. Multiply this
by the max health to ge the damage taken if we are in hyperspace and the
gate blows up.
:::
:::
:::

\
\

-   **CanBeCaptured**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CanBeCaptured\", \<fCaptureTime\>,
\<fSlowFactor\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "CanBeCaptured", 160, 0.1)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<fCaptureTime\>**: the amount of time it takes for the ship to be
captured.\
**\<fSlowFactor\>**: the ship is slowed by this factor when being
captured.
:::
:::
:::

\
\

-   **CanBeSalvaged**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CanBeSalvaged\")**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`` [Note: Function used in single player mission to salvage offline
Mover. See file kpr\_mover\_salvage.ship for example. Also note that
dock family is set to large salvage. not sure if that makes a difference
to functionality though. -nyram]{.notes}
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
No additional arguments.
:::
:::
:::

\
\

-   **SensorPing**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"SensorPing\", \<bIsActive\>,
\<bInfinitePing\>, \<fPingDuration\>, \<fDetectionStrength\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "SensorPing", 0, 1, 10, 2.5)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<bInfinitePing\>**: Set this to true if sensor-ping extends the
ship\'s primary sensor range to infinity. Set this to false if the
primary sensor range is only extended to the secondary sensor range.\
**\<fPingDuration\>**: the amount of time the ping lasts (in seconds).\
**\<fDetectionStrength\>**: the anti-cloak detection strength.
:::
:::
:::

\
\

-   **CanBeRepaired**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CanBeRepaired\")**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "CanBeRepaired")`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
No additional arguments.
:::
:::
:::

\
\

-   **RepairCommand**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"RepairCommand\", \<bIsActive\>,
\<fHoverDistance\>, \<fRepairRate\>, \<tRepairException1\>, \...,
\<tRepairExceptionN\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "RepairCommand", 0, 500, 9, {SuperCap = "18",}, {Flagship = "18",})`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fHoverDistance\>**: the ship will remain this far from the target
when not repairing.\
**\<fRepairRate\>**: number of HP restored per turn (1 turn = 0.1
seconds).\
**\<tRepairException1\>** thru **\<tRepairExceptionN\>**: overrides
\<fRepairRate\> for the named dock family.
:::
:::
:::

\
\

-   **CloakAbility**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"CloakAbility\", \<bIsActive\>,
\<iCloakNumber\>, \<fCloakRadius\>, \<fEnergyCutoff\>, \<fEnergyUsage\>,
\<fEnergyCost\>, \<fEnergyRegen\>, \<fEnergyMinimum\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**\

::: {.indent}
`addAbility(NewShipType, "CloakAbility", 1, 2, 2000, 0, 1, 100, 0.6, 200)`\
:::

\
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<iCloakNumber\>**: value of cloaking. [note: this is kind of vague.
-Mikail]{.notes} [In tuning.xls, they say it is assessed against the
enemy sensor detection strength to determine if the ship is detected
-SunTzu]{.notes}\
**\<fCloakRadius\>**: the radius within which other ships will also be
cloaked.\
**\<fEnergyCutoff\>**: if the remaining energy is this much or lower,
the ship will decloak.\
**\<fEnergyUsage\>**: amount of energy used per second while cloaked.\
**\<fEnergyCost\>**: amount of energy used to initiate cloak.\
**\<fEnergyRegen\>**: amount of energy recharged per second.\
**\<fEnergyMinimum\>**: minimum amount of energy required for the ship
to cloak.
:::
:::
:::

\
\

-   **SpecialAttack**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"SpecialAttack\", \<bIsActive\>,
\<sAttackName\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**\

::: {.indent}
`addAbility(NewShipType, "SpecialAttack", 0, "EMP")`\
:::

\
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<sAttackName\>**: the name of the special attack.
:::
:::
:::

\
\

-   **RetireAbility**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"RetireAbility\", \<bIsActive\>,
\<bDisabledByRace\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "RetireAbility", 1, 1)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<bDisabledByRace\>**: is the ability disabled when in the possession
of a player of another race? (0 = no, 1 = yes)
:::
:::
:::

\
\

-   **MinelayerAbility**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"MinelayerAbility\", \<bIsActive\>,
\<bTimeToLay\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "MinelayerAbility", 1, 3.5)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<bTimeToLay\>**: the amount of time required to lay a mine (in
seconds).\
`` [Note: this ability must be enable if you want the ship able to shoot
attackable missile]{.notes}
:::
:::
:::

\
\

-   **DefenseFieldAbility**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"DefenseFieldAbility\", \<bIsActive\>,
\<bIsEngaged\>, \<fFieldRadius\>, \<fEnergyUsage\>, \<fEnergyCutoff\>,
\<fEnergyCost\>, \<fEnergyRegen\>, \<fEnergyMinimum\>,
\<sEffectName\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**\

::: {.indent}
`addAbility(NewShipType, "DefenseFieldAbility", 1, 0, 1200, 200, 200, 1, 0.6, 0, "defensefield_sphere_spray")`\
:::

\
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<bIsEngaged\>**: is the defense field turned on by default? (0 =
field begins off, 1 = field begins on)\
**\<fFieldRadius\>**: the radius within which other ships will be
defended.\
**\<fEnergyUsage\>**: amount of energy.\
**\<fEnergyCutoff\>**: if the remaining energy is \<=\[maximum - this\]
, you can disengage manually the ability.\
**\<fEnergyCost\>**: amount of energy used per second (if set to 1, it
uses 10 per second).\
**\<fEnergyRegen\>**: amount of energy recharged per second when ability
is off.(if set to 1 it recharges 10 per second)\
**\<fEnergyMinimum\>**: if the remaining energy is \>=\[maximum - this\]
, you can engage the ability.\
**\<sEffectName\>**: the name of the effect that determines the
appearance of the field.
:::
:::
:::

\
\

-   **DefenseFieldShieldAbility**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"DefenseFieldShieldAbility\", \<bIsActive\>,
\<fShieldRadius\>, \<fFieldMultiplier\>, \<fNebulaMultiplier\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**\

::: {.indent}
`addAbility(NewShipType, "DefenseFieldShieldAbility", 0, 1200, 0, 0)`\
:::

\
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<fShieldRadius\>**: the radius within which other ships are protected
(should be the same as the \<fFieldRadius\> of the defense field
ability.\
**\<fDustCloudMultiplier\>**: the amount of damage the ship receives
fron dust clouds is factored by this amount.\
**\<fNebulaMultiplier\>**: the amount of damage the ship receives from
nebulae is factored by this amount.
:::
:::
:::

\
\

-   **HyperspaceInhibitorAbility**

\

::: {.indent}
::: {.indent}
**addAbility(\<rShip\>, \"HyperspaceInhibitorAbility\", \<bIsActive\>,
\<bInhibitorRadius\>)**
:::
:::

\

::: {.indent}
::: {.indent}
**Example**
:::
:::

\

::: {.indent}
::: {.indent}
::: {.indent}
`addAbility(NewShipType, "HyperspaceInhibitorAbility", 0, 12000)`
:::
:::
:::

\

::: {.indent}
::: {.indent}
**Arguments**\

::: {.indent}
**\<bIsActive\>**: is the ability active by default? (0 = inactive, 1 =
active)\
**\<bInhibitorRadius\>**: the radius within which other ships are
affected by the ability.
:::
:::
:::

\
\
**Related Pages:**\

[addShipAbility()](FunctionAddShipAbility.html)

[Information Provided by
mecha](http://forums.relicnews.com/showthread.php?s=&threadid=18156){.ext}![http://forums.relicnews.com/showthread.php?s=&threadid=18156](http://wiki.hw2.info/images/url.png)

[Function Reference](FunctionReference.html)
:::

::: {.commentsheader}
[ ]{#comments}Comments \[[Hide
comments/form](http://wiki.hw2.info/FunctionaddAbility?show_comments=0)\]
:::

::: {.comment}
[]{#comment_6}Added function description.\
Added
[CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page"){.missingpage}
example.\
Improved or added descriptions to almost all arguments for
[CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page"){.missingpage},
[CloakAbility](http://wiki.hw2.info/CloakAbility/edit "Create this page"){.missingpage},
[DefenseFieldAbility](DefenseFieldAbility.html), and
[DefenseFieldShieldAbility](http://wiki.hw2.info/DefenseFieldShieldAbility/edit "Create this page"){.missingpage}.\
Fixed double-double quote typo with ability names.\
Fixed
[CloakAbility](http://wiki.hw2.info/CloakAbility/edit "Create this page"){.missingpage}
example.

::: {.commentinfo}
\-- [RangerHW](RangerHW.html) (2003-10-08 11:18:59)
:::
:::

::: {.comment}
[]{#comment_15}Fixed 3rd argument for
[CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page"){.missingpage}.
Even though it\'s obsolete, it\'s still in there. Info from original
post by Mecha.

::: {.commentinfo}
\--
[TmPhoenix](http://wiki.hw2.info/TmPhoenix/edit "Create this page"){.missingpage}
(2003-10-12 15:33:48)
:::
:::

::: {.comment}
[]{#comment_87}Is the
[CanAttack](http://wiki.hw2.info/CanAttack/edit "Create this page"){.missingpage}
ability limited to eight exceptions?

::: {.commentinfo}
\-- [MiKail](MiKail.html) (2004-01-24 18:23:13)
:::
:::

::: {.comment}
[]{#comment_88}Where can I find a full list of abilities?

::: {.commentinfo}
\-- [MiKail](MiKail.html) (2004-01-24 18:50:06)
:::
:::

::: {.comment}
[]{#comment_253}Can\'t change the
[DefenseFieldAbility](DefenseFieldAbility.html). There are errors in it.
Here are the correct arguments:\
1. Ability Enabled By Default (Boolean)\
2. Field On By Default (Boolean)\
3. Radius to Defend Other Ships\
4. Energy Reserve (Energy available in storage)\
5. Min Energy Before Enabled (Minimum amount of energy needed before the
ship can turn on the field.)\
6. Energy Consumption Rate (Amount of energy used per unit time to
maintain the field.)\
7. Recharge Rate (Amount of energy recharged per unit time.)\
8. Unknown\
9. Effect File Name (Determines the appearance of the field based.)

::: {.commentinfo}
\-- [PaulTWang](PaulTWang.html) (2004-10-24 21:24:21)
:::
:::

::: {.comment}
[]{#comment_254}I just realized how strangely the developer programmed
this ability. Read the [DefenseFieldAbility](DefenseFieldAbility.html)
comment page for my updated list.

::: {.commentinfo}
\-- [PaulTWang](PaulTWang.html) (2004-10-24 22:22:04)
:::
:::

::: {.comment}
[]{#comment_323}[DefenseFieldAbility](DefenseFieldAbility.html) now
corrected

::: {.commentinfo}
\-- AMontpellier-152-1-41-49.w81-251.abo.wanadoo.fr (2005-11-15
11:27:53)
:::
:::

::: {.comment}
[]{#comment_344}Removed the hesitation about kamikaze attacks. They do
work.

::: {.commentinfo}
\-- [SunTzu](SunTzu.html) (2006-01-18 15:23:46)
:::
:::

::: {.comment}
[]{#comment_470}While tweaking cloaking on a ship, I noticed the
\<fEnergyCutoff\> on
[CloakAbility](http://wiki.hw2.info/CloakAbility/edit "Create this page"){.missingpage}
is wrong. It should be \<fMaxEnergy\> or something similar.

::: {.commentinfo}
\--
[PaulDiederich](http://wiki.hw2.info/PaulDiederich/edit "Create this page"){.missingpage}
(2006-05-12 21:00:23)
:::
:::

::: {.commentform}
:::

::: {.footer}
[Page
History](http://wiki.hw2.info/FunctionaddAbility/history "Click to view recent edits to this page")
:: [2007-09-01
13:12:41](http://wiki.hw2.info/FunctionaddAbility/revisions "Click to view recent revisions list for this page")
[![XML](http://wiki.hw2.info/images/xml.png){width="36"
height="14"}](http://wiki.hw2.info/FunctionaddAbility/revisions.xml "Click to view recent page revisions in XML format.")
:: Owner: [NickersonM](NickersonM.html) :: Search:
:::

::: {.smallprint}
[Valid XHTML 1.0
Transitional](http://validator.w3.org/check/referer){.ext}![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png)
:: [Valid
CSS](http://jigsaw.w3.org/css-validator/check/referer){.ext}![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png)
:: Powered by [Wikka Wakka Wiki
1.1.6.1](http://wikka.jsnx.com/){.ext}![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)
:::

::: {.smallprint}
Page was generated in 0.3109 seconds
:::
