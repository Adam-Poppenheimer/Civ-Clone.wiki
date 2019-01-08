# Design Goals
* Barbarian encampments should have a chance of spawning in cells that are not currently visible to any non-barbarian civilization.
* The game should aggressively generate some minimum number of encampments, and then will more slowly and sporadically generate encampments up to some maximum, after which it will stop.
* Nearby encampments should decrease the chances of of a cell being chosen for an encampment.
* When an encampment spawns, it should immediately create the most sophisticated melee unit available to the barbarian civ.
* Barbarian encampments should periodically spawn barbarians until they're destroyed.
* The rate at which barbarians spawn in an encampment should be controlled only by configuration. It doesn't concern itself with barbarian density, nearby civilizations, or anything else.
* Encampments that are surrounded by land should spawn a unit of a random land military type. That unit should be the most advanced unit of that type that any civ on the map can produce. Thus the units the barbarians can produce should get more advanced as players advance through the tech tree.
* Encampments near the water should also periodically spawn naval units, perhaps half the time opting for a naval type.
