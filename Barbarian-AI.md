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
1. Use influence maps to flag valuable pillage targets, civilian capture targets, military attack targets, barbarian concentration, danger, and safety.

## High-level unit goals
### Guard encampment
* Heavily weighted if there's an empty encampment within some number of cells.
* Otherwise has no weight.

### Wander
* Fairly static weight, perhaps reduced by the presence of a nearby city, or perhaps just set low so other strategies can easily take precedence.

### Capture civilian unit
* Almost overriding priority if there's an unguarded civilian unit within movement range.
* High priority if there's an unguarded civilian unit within personal vision range.
* No priority if no civilian exists, or if the civilian is guarded.

### Pillage improvement
* Moderate priority for roads.
* Higher priority for finished improvements.
* Priority proportional to the yield of the improvement.
* Very high priority if the improvement is an extractor.
* Priority negated if the improvement is guarded by some unit.

### Attack units

1. Flee
1. Wait until healed
1. Sack city (low priority)

## Low-level unit actions
1. Move
1. Attack
1. Ranged attack
1. Fortify