# Implementation Decisions
## "Logic" classes
## "Canon" classes
## Configuration via ScriptableObjects
## Pointer Events For Game Elements
## Interfaces for dependencies used by a single class

# Simulation Subsystems
## AI
## Barbarians
Barbarians are treated as a civilization for in-game purposes but have special rules that make them impossible to defeat. Barbarians are controlled by a dedicated Barbarian player which currently runs last in the turn order.

Barbarians periodically spawn on the map through Encampments. These objects can be placed on and removed from HexCells and accrue spawn progress over time. When the progress reaches a certain level, the system attempts to spawn either a naval or a land unit on or around the encampment. Those land and naval units are currently a configurable list in BarbarianConfig from which a unit is randomly chosen. A more complete implementation would instead build from the most modern units available to the non-barbarian civilizations. The best place to make that change would probably be BarbarianAvailableUnitsLogic, which might need per-round updates for some BarbariansToSpawn list it maintains internally.

Barbarians are designed to spread across the map, harassing civilizations at their weak points and avoiding points of strength. They'll aggressively attempt to capture workers and settlers, which they'll send back to a nearby encampment if one exists, and will also pillage nearby improvements. If there are non-barbarian military units nearby, they're supposed to attack them if they think they're stronger, and either fortify or run away if they think they aren't.

Barbarians reason about behavior at a global level and a per-unit level. For the global layer, a set of InfluenceMaps are drawn relative to the Barbarian civilization that get some sense of the strength of nearby enemies, that of nearby allies, and the value of nearby improvements. These influence maps are then passed to BarbarianUnitBrain, which handles the behavior of each barbarian unit independently of all the others. The per-unit AI consists of a number of BarbarianGoalBrains, each of which manages a single type of behavior (attack, flee, wander, guard, pillage, etc). Every goal produces both a series of IUnitCommands necessary to execute that goal and a utility value that determines how strong the brain thinks their course of action is. BarbarianUnitBrain goes through all the available goals, selects the best one, and then returns the list of commands, which BarbarianPlayerBrain executes on the given unit. This is done for every unit the barbarian has.

I chose influence maps based on my study of the inspiring game. Though I could not find detailed specs for Civilization 5's AI, I did find some behind-the-scenes information on Civilization 4. The AI in that game used a sizable number of influence maps to handle not just Barbarian AI, but also the AI for normal civilizations. This seemed like a sensible-enough strategy that I opted to copy it.

## Cities
## Civilizations
## Core
## Diplomacy
## Hex Map
## Improvements
## Map Generation
## Map Management
## Map Rendering
## Map Resources
## Players
## Social Policies
## Technology
## Units
## Visibility
## Worker Slots

# UI
## The State Machine