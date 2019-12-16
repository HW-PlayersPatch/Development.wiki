Formatting example:
#### Bombers
> *With the overall improvement to anti-fighter measures across many unit classes, both ints and bombers have felt the strain. While ints have been checked well, the already-underused bombers need a little love.*
* Speed: `279 -> 300` (+7%)
* Weapons:
	* Projectile speed: `1200 -> 1800` (+50%)

Generally order a ship's stat changes like so:
- Research Cost
- Research Time
- Cost
- Build Time
- Speed
- Health
- Other
- Weapon

Percent changed is determined with New Value/Old Value = %. For example:
- Cost 20->25 +25%
  - (25 / 20) - 1 = +0.25
- Cost 25->20 -20%
  - (20 / 25) - 1 = -0.20

When describing SideArmourDamage Changes:
- SideArmourDamage: 0.8->1.0 +25%.
  - Instead say: Armor -25% (removed a hidden multiplier)
- SideArmourDamage: 1.2->1.0 -17%.
  - Instead say: Armor +17% (removed a hidden multiplier)