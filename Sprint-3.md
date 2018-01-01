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
   * There are certain actions that I'll need to define in code. Creating improvements, for instance, will need to have 
     code associated with it. What I can do is define a number of actions that unit abilities will need to invoke and then 
     define abilities in terms of those action. For instance, I can create some improvement-building logic that can 
     construct a given improvement at the location of a given unit. Then, I can provide that logic a tag and refer to the 
     tag in my ability-defining data structure. That structure might also contain some arguments to be passed into 
     whatever ability is being called. I can then construct something of an interpreter to read the tags in my ability 
     definitions and call the right methods on the right arguments. We'll see how that works out.
1. I don't have a way for players to visualize the shape or features on a given terrain, which makes it harder to figure out what the map actually looks like. That'll only be exacerbated by adding improvements. The lack of visual feedback on the world map will become a bigger and bigger issue as I add new things that need to be reckoned with.
   * Fairly early on, probably after I've gotten unit production and movement down, I'll need to address this problem. I 
     could probably represent terrain features with icons placed in UI elements over the tile they lie on. For elevation, 
     I could temporarily perturb the shape or position of my hex tiles, making the ones with hills taller. These are 
     stopgap measures to be sure, as the real solution is an intelligently generated terrain mesh. But it should be enough 
     to help me understand what's going on.
1. Adding improvements to the game could end up adding more coupling issues that make certain modules, like ResourceGenerationLogic, too intertwined with other parts of the codebase.
   * The solution to coupled modules is decoupling, I suppose. One option to reduce ResourceGenerationLogic's complexity 
     is to separate base tile yield into a separate class, say TileYieldLogic, which is coupled to improvements. Or I 
     could accept a coupling between some ImprovementYieldLogic and ResourceGenerationLogic. It's probably not too arduous 
     a connection.
1. Adding units, with all of their logical complexity, risks coupling IMapTile and IMapHexGrid too tightly to other sections of the codebase.
   * While this is a possibility, I doubt it'll happen. I'm already planning to define unit occupation and movement 
     through Logic and Canon classes rather than the addition of fields and methods to GameMap classes. 
     GetShortestPathBetween already accepts a Func<IMapTile, int> to determine terrain costs, so I don't foresee a lot of 
     coupling to either IMapHexGrid or IMapTile if I keep up my current trend of separating everything out into external 
     classes and maintain the Humble Object pattern.
1. All of this additional behavior might generate so many classes that it becomes difficult to navigate or reason about the codebase as a whole.
   * Navigation will be a matter of intelligent namespace and directory structure. High-level reasoning is a different 
     matter. The point of decoupling things seems to be to reduce the amount of high-level reasoning that needs to be done 
     by focusing only on local pieces of the codebase. But knowing which classes perform which tasks will be very 
     important. Documentation will help considerably, though even that might not be enough if there are many thousands of 
     classes. But if there's that many classes, that probably means that there's a ton of things in the game. Even 
     declarative statements about the game might be too complex to easily grasp at that point. So maybe it's a fool's 
     errand to try.
1. As is tradition, my UI architecture might be either too brittle or too inexpressive to adequately handle the unit panel.
   * If I find myself struggling with the architecture of the UI again, I can establish a stop-gap measure to get around 
     its weaknesses and address whatever problems might arise in another sprint. For now, I need to focus on adding more 
     mechanical content to the game. That's the focus of this sprint, and I'm damn well going to stick to it.
1. I might've severely overestimated or underestimated the amount of work that these backlog objects represent, which means that this sprint might have too many or not enough tasks to complete.
   * I'll need to spend more time estimating the duration of tasks. I should give justification for why I think a task will take a certain amount of time and then try to present counterpoints to my argument. Hopefully a good dialectic will bring me closer to the truth. If I end up overestimating and it looks like I'm going to finish the sprint early, I can always add unit combat as a task, or address documentation tasks. If I underestimate and can't finish all of my desired tasks, then prioritization should ensure that I've focused on the most important things first and will automatically mitigate this risk.

# Review
I've managed to build a functioning game that satisfies (at least to some degree) most of the product backlog items. I've not adequately tested some aspects of the game, but I did get unit production, movement, and ability use working. Improvements seem to function, as well. Improvements cannot currently be removed, and they only modify yield (as there's not much else for them to change). There's some ad-hoc code in the Build Improvement ability that consumes movement points, but no formal structure for setting movement consumption when defining the ability itself.

# Retrospective

## What went well?
   1. I addressed all but a handful of small and ultimately unimportant issues.
   1. I largely avoided rearchitecting, focusing almost entirely on implementing gameplay features.
   1. While implementing unit movement and ability usage, I was able to quickly and intelligently narrow in on a more accurate implementation, discovering issues and addressing them as they arose.
   1. I managed to develop a fairly sensible pattern for handling abilities using the Chain of Responsibility pattern, which should make extending that system to add more functionality much easier in the future.
   1. I identified a way to use Chain of Responsibility to significantly ease the implementation of complex logic classes (like ResourceGenerationLogic) but opted not to modify my architecture since doing so wasn't necessary at the time.

## What could be improved?
   1. The issues I defined failed to address one or two of the product backlog items I'd flagged. This happened because I stopped using my product backlog to inform my issues. I might consider building a habit of returning to the goals of the sprint from time to time to make sure I'm still on task.
   1. I didn't adequately test the existing build, which means there's some features present in the build that seem functional but haven't been proven as such. I either need to extend my review period to include thorough testing of the things I've built or else incorporate requirements testing at the end of each of my sprints.
   1. I ended up cutting this sprint short because I ran out of relevant issues to address. I'd imagine the proximity of Christmas didn't help things, either. I need to define enough meaningful tasks to keep me busy throughout the entire sprint. This will mean checking my issue scoring against the total number of pomodoros in the sprint. That way I can go back and add more tasks if the sprint seems underburdened.
   1. The changes I made to the codebase left many redlit unit tests, a lot of which I didn't go back and fix. They seem primarily to be dependency issues in the test fixtures themselves, but it doesn't excuse ignoring them. I need to clean up errors I cause as I cause them, so I don't leave silly maintenance chores to clutter up future sprints.
   1. I'm beginning to have unit test extensibility problems. Some of my test fixtures are not very convenient to add additional tests to, nor are they well-organized enough to facilitate easy skimming. I'll need to learn or develop techniques for writing extensible test fixtures so that I can more easily add or modify features to my units.
   1. I still don't have any per-class documentation on my modules. That'll start becoming a problem as I walk away from parts of the codebase only to come back to them several months later. And the longer I defer this task, the more unpleasant it will be to address. But it's not clear if I should devote time to documentation of existing features when so much of it could be subject to change. I should at least document the big simulation, logic, and canon interfaces to describe what they do. That should be baked into the next sprint, and all future sprints should consider at least some documentation a requirement for all committed code.
   1. I'm not convinced the Abilities namespace should be nested in the Units namespace. They're both complex enough to warrant their own position in the Assets folder. I should consider reorienting it.
   1. I'm currently using two separate paradigms for my reactive programming. I shouldn't use both Zenject's Signal class and UniRx's Subject and Observable classes, since that creates inconsistency that'll be frustrating down the line. I should commit to one of these patterns or the other.