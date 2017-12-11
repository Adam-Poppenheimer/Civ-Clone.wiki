# Product Backlog Tasks
1. Cities can produce units with production.
1. Units are capable of moving about the map, given certain terrain restrictions.
1. Units can move a certain distance each turn, modified by difficult terrain.
1. There are a few categories of units (land, land auxiliary, naval, naval auxiliary, embarked). These categories affect what sorts of terrain units can occupy.
1. A given hex can only have one unit of a particular category on it.
1. Units have some number of abilities they can use when selected to effect some change upon the game state.
1. Abilities may or may not cost movement points to activate.
1. Abilities may or may not enable or disable other abilities.
1. Players can use Workers to construct tile improvements on tiles, changing their yield and possibly adding other effects.
1. Improvements can only be constructed on certain tiles under certain conditions.
1. Each tile can have only a single improvement.
1. Improvements can be removed by replacing them with different improvements.

# Basic Design

## Story
Still the premise of the original game, and still not a priority.

## Mechanics
Civilizations now have units. Units can be created via construction projects in cities. Once created, units can be moved about the map, subject to movement costs and terrain restrictions. They have various abilities that can be used. For now, there should exist only three units: a Settler, a Worker, and a Warrior. The Settler is capable of founding new cities. The Warrior has combat strength but not necessarily the ability to fight. The worker can create improvements. Improvements can be constructed on tiles subject to certain restrictions. They can improve the yield of a given tile or add additional properties to it. For now, there are four improvements: farms, mines, roads, and fortresses.

## Aesthetics
Still utilitarian. Still not a priority.

## Technology
The game is built with Unity 3D 5.6, with Visual Studio 2015 as an IDE. Version control and project management is facilitated by GitHub. The project includes Zenject, NUnit, Moq, and UniRx as plugins.

# Risks and Mitigations
1. The way in which I've implemented construction projects might make it difficult to add unit production projects, or else might make such an addition a messy affair.
   * Given the small number of possible project types (building, unit, cyclical, and possibly wonder) I think it's 
     reasonable to have a separate method that accepts a given template and sets ActiveProject with an appropriate 
     construction project. I can generalize IProductionProject, revealing all of the information various classes might 
     need without referring to individual template instances. Worst case scenario, I might have to switch on three or four 
     interface types to figure out production modifiers on various projects at some point down the road. It should be fine 
     as long as IProductionProject isn't coupled to any of the template interfaces.
1. I might end up getting distracted by infrastructure and unit testing tasks and lose sight of mechanical development.
   * This sprint has a lot of mechanical implementation tasks, so that seems like a much smaller risk now than it was in 
     Sprint 2. Test-driven development will probably be fairly useful in this case, as it'll force me to specify what 
     exactly my modules need before I begin implementing them. The important thing is to avoid the desire to re-architect. 
     So I need to not redesign the UI again and avoid refactoring classes that I don't already need to change.
1. The sheer number of units that the game will one day need will require defining these units in data. This might not mesh well with the code requirements of certain abilities (like constructing improvements) and could cause problems for the definition of complex units (like workers).
1. I don't have a way for players to visualize the shape or features on a given terrain, which makes it harder to figure out what the map actually looks like. That'll only be exacerbated by adding improvements. The lack of visual feedback on the world map will become a bigger and bigger issue as I add new things that need to be reckoned with.
1. Adding improvements could the game could end up adding more coupling issues that make certain modules, like ResourceGenerationLogic, too intertwined with other parts of the codebase.
1. Adding units, with all of their logical complexity, risks coupling IMapTile and IMapHexGrid too tightly to other sections of the codebase.
1. All of this additional behavior might generate so many classes that it becomes difficult to navigate or reason about the codebase as a whole.
1. As is tradition, my UI architecture might be either too brittle or to inexpressive to adequately handle the unit panel.
1. I might've severely overestimated or underestimated the amount of work that these backlog objects represent, which means that this sprint might have too many or not enough tasks to complete.

# Review


# Retrospective

## What went well?

## What could be improved?