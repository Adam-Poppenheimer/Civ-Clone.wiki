# Design Goals
1. Barbarians don't need any civilization-wide planning, since they're supposed to represent a decentralized and disorganized collection of warriors. Therefore AI should be done at the level of the unit.
1. The barbarian civilization should, however, work to garrison every encampment on the map, though it shouldn't redirect units from far away to do this.
1. Ideally, we want barbarians to spread out across the map looking for things to fight. Clustering is acceptable but barbarian encampments should exert a relatively uniform antagonizing pressure in all directions.
1. Since barbarians are looking for civilians to capture and improvements to pillage, they should actively seek out cities, but not to the exclusion of wilderness wandering.
1. Barbarians should avoid attacking units stronger than them, and should in general avoid dangerous situations.
1. Barbarians should actively seek out the destruction of improvements, particularly valuable ones like extractors and great person improvements (the more valuable the improvement, the greater the pull).
1. Barbarians should have a very strong desire to capture/destroy civilian units.
1. Barbarians might attack cities, but only when the odds are well in their favor (a much lower priority than pillaging and capturing).
1. Barbarians should attempt to heal themselves, but only if there are not more tempting things to do.

# AI Architecture

## Important elements
1. Two-tiered unit AI: higher-level goal setting and lower-level execution of goals.
1. Use utility theory to select between the higher-level goals, which are then executed by lower-level managers.
1. Use influence maps to flag valuable pillage targets, civilian capture targets, danger, safety, and defensiveness
1. Should attempt to make generalized AI architecture whenever possible, for possible future use.
1. Data-driven design is preferable to hard-coded solutions.

## High-level unit goals
### Guard encampment
* Heavily weighted if there's an empty encampment within some number of cells.
* Otherwise has no weight.

### Wander
* Fairly static weight, perhaps reduced by the presence of a nearby city, or perhaps just set low so other strategies can easily take precedence.
* moves to a spot within movement range that has the lowest safety (i.e. a low-density region)

### Capture civilian unit
* Almost overriding priority if there's an unguarded civilian unit within movement range.
* High priority if there's an unguarded civilian unit within personal vision range.
* No priority if no civilian exists, or if the civilian is guarded.
* Moves to the nearest civilian unit.

### Pillage improvement
* Moderate priority for roads.
* Higher priority for finished improvements.
* Priority proportional to the yield of the improvement.
* Very high priority if the improvement is an extractor.
* Priority negated if the improvement is guarded by some unit.
* Moves to and then pillages the most valuable improvement (mitigated by distance).
* Might seek out improvements from longer than visual range.

### Attack units
* No priority if no visible enemies.
* priority unaffected by distance (as long as the enemies are visible to the unit).
* Priority increased from safety and decreased from danger (as defined by influence maps).
* Takes into account defensive terrain and cities.
* Increased if unit is ranged.
* Attacks the weakest unit within range if ranged, and weakest nearby unit if melee.

### Flee
* Priority increased from danger and decreased from safety (as defined by influence maps).
* Ranged units much more likely to flee if adjacent to enemy melee units (might be baked into the influence map).
* Priority increased if at low health.
* Moves to the safest cell in movement range, modified by defensiveness (might be baked into the influence map).

### Wait until healed
* Priority increased if at low health, zero if health is full
* Moves to the safest cell in movement range and waits until healed (or priority chooses other tasks).
* Probably a higher priority than wandering if damaged at all.

### Be Prisoners
* Reserved for civilian units, and the only goal they will perform.
* Civilian units will head towards the nearest encampment without a civilian unit if one is within a certain range. Otherwise it'll head to the nearest encampment.

### Sack city (low priority)

## Low-level unit actions
### Move
### Attack
### Ranged attack
### Fortify