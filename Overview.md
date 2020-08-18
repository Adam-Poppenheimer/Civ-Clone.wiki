# Implementation Decisions
## "Logic" classes
## "Canon" classes
## "Responder" classes
## Configuration via ScriptableObjects
## Signals and custom events
## Pointer Events For Game Elements
## Interfaces for dependencies used by a single class
## Dependency injection conventions
## Animator as UI State Machine
## Design Priorities (Functionality, Clarity, Performance, in that order)

# Simulation Subsystems
## AI
The AI subsystem is the most incomplete of the codebase. The design called for a fully-featured AI for each civ that could make at least reasonably intelligent decisions without hard-coding requirements or automatically spawning units. It, unfortunately, never came to fruition. But there is still some infrastructure for controlling units which can be analyzed.

Control of units is centered around the IUnitCommand interface, its implementations, and the classes that make use of it. An implementation of an IUnitCommand instructs a particular unit to take certain actions in pursuit of a particular goal. These goals are expected to take multiple frames, possibly several seconds, and so are run on a Unity Coroutine (which despite its name does not utilize multithreading). The UnitCommandExecuter class keeps track of which units have which commands and attempts to execute those commands when IterateAllCommands() is called. IterateAllCommands() doesn't (and shouldn't) lock the program, instead letting other code run while commands are being executed.

The IterateAllCommands coroutine keeps a list of all the units that still have unresolved commands available, and a queue (really a List) for each such unit. For each such unit, it takes the next command in its queue and checks its status. If that command has not started, its StartExecution() method is called. If the command has succeeded, it is removed from the unit's queue and the next command will be started on the following frame. If the command has failed, UnitCommandExecuter assumes that something has gone wrong and that the unit's remaining commands cannot be performed. It removes all associated commands from that unit and also removes the unit from its list of units actively performing commands. The unit is similarly removed when it runs out of commands.

The currently-implemented unit commands all pertain to the Barbarian subsystem, since that's the only subsystem that makes use of AI. It was decided to separate them into a separate AI subsystem because future non-barbarian Civilizations would need access to them.

AI also contains classes that generate influence maps. An influence map is effectively a layer applied over all the cells of the map, a float intended to represent the strength of some value. The InfluenceMaps class, the standard data structure for storing such data, is designed to be reused turn-over-turn for memory reasons, but are cleared and reassigned every turn. The main class designed to handle this is the somewhat inconveniently-named InfluenceMapLogic class, accessed via its interface.

There are currently 3 influence maps: AllyPresence, EnemyPresence, and PillagingValue. These are set up through a list of IInfluenceSources configured at design-time. These sources take the existence InfluenceMaps and a target civilization, and then fill in information for one or more of the maps relative to that civilization. The expectation is that civilization can then use the map to inform its decision-making.

Ideally IInfluenceSource implementations should be order-independent to avoid bugs, though they are run in the order they're configured. Both UnitInfluenceSource and ImprovementInfluenceSource follow this pattern.

Serving the influence maps, the AI subsystem also has a number of estimation tools, most notably UnitStrengthEstimator and UnitComparativeStrengthEstimator. The former determines a unit's strength by comparing it to the current cutting-edge of units discovered by all civilizations, simulating combat between the real unit and the cutting edge. The latter does do through combat alone.

The AI subsystem as a whole was designed to be as decoupled and extensible as possible, since major changes and additions to it were expected. Thus there are a sizable number of relatively small classes with dedicated interfaces that are used by only a single dependent.

## Barbarians
Barbarians are treated as a civilization for in-game purposes but have special rules to make sure they stick around even when they lack cities and all their units have been destroyed. Barbarians are controlled by a dedicated Barbarian player which currently runs last in the turn order.

Barbarians are designed to spread across the map, harassing civilizations at their weak points and avoiding points of strength. They'll aggressively attempt to capture workers and settlers, which they'll send back to a nearby encampment if one exists, and will also pillage nearby improvements. If there are non-barbarian military units nearby, they're supposed to attack them if they think they're stronger, and either fortify or run away if they think they aren't.

Barbarians periodically spawn on the map through Encampments. These objects can be placed on and removed from HexCells and accrue spawn progress over time. When the progress reaches a certain level, the system attempts to spawn either a naval or a land unit on or around the encampment. Those land and naval units are currently a configurable list in BarbarianConfig from which a unit is randomly chosen. A more complete implementation would instead build from the most modern units available to the non-barbarian civilizations. The best place to make that change would probably be BarbarianAvailableUnitsLogic, which might need per-round updates for some BarbariansToSpawn list it maintains internally.

Barbarians reason about behavior at a global level and a per-unit level. For the global layer, a set of InfluenceMaps are drawn relative to the Barbarian civilization that get some sense of the strength of nearby enemies, that of nearby allies, and the value of nearby improvements. These influence maps are then passed to BarbarianUnitBrain, which handles the behavior of each barbarian unit independently of all the others. The per-unit AI consists of a number of BarbarianGoalBrains, each of which manages a single type of behavior (attack, flee, wander, guard, pillage, etc). Every goal produces both a series of IUnitCommands necessary to execute that goal and a utility value that determines how strong the brain thinks their course of action is. BarbarianUnitBrain goes through all the available goals, selects the best one, and then returns the list of commands, which BarbarianPlayerBrain executes on the given unit. This is done for every unit the barbarian has.

I chose influence maps based on my study of the inspiring game. Though I could not find detailed specs for Civilization 5's AI, I did find some behind-the-scenes information on Civilization 4. The AI in that game used a sizable number of influence maps to handle not just Barbarian AI, but also the AI for normal civilizations. This seemed like a sensible-enough strategy that I opted to copy it.

## Cities
Cities are one of the most complex subsystems in the game. The large set of tasks they perform are divided into a number of nested subsystems, some of which are more useful than others. It's also one of the oldest parts of the codebase, and is the most likely to have certain legacy problems from when the architecture of the program was less robust.

In Civilization 5, cities are the most important elements of the game. Cities are where resources are gathered, units are trained, and buildings are constructed. Cities handle the existence, distribution, growth, and decline of a civilization's population through numerous citizens. Cities determine a civ's cultural boundaries and can bring new territory under their control. Cities can be settled, captured, and razed by the actions of enemy civs. And lastly, a city acts as a special type of unit, capable of defending itself but incapable of dying in combat. 

The Cities subsystem is centered on the core interface ICity and its standard implementation City. City itself is implemented as a MonoBehaviour to make it more convenient to destroy, but I don't think that's necessary since it uses nothing of that class except the OnDestroy() message. An ICity handles its population, its active project, and its yield focus, as well as its food and culture stockpiles. It reveals information about the next cell it wants to add to its boundaries, and also the IUnit that is uses to engage in combat. ICity also contains a number of public methods that correspond to different game actions a city is expected to do either once a turn or when prompted, prefixed with "Perform".

Cities are constructed via the Factory pattern. The process is quite involved, since cities must meet many conditions for their placement to be valid, some for game design reasons, others for logical ones. Since the entire set of cities often needs to be queried, CityFactory maintains a ReadOnlyCollection of all cities currently in the game.

City makes use of something akin to the Template Method design pattern. It performs a number of operations by calling into more complex helper classes like IYieldGenerationLogic or IWorkerDistributionLogic to deal with the more detailed aspects of all that a city needs to do. This was done both to prevent City from falling into the God Object anti-pattern and to facilitate unit testing. Many of the interfaces in the City subsystem are helpers of this nature and possess a single implementation.

Cities also make use of a generic interface called ICityModifier<T> (and its corresponding CityModifier<T> implementation). There exist a number of game elements which can modify some of the many tasks a city performs. A connection to the capital city, social policies, buildings within the city and in other parts of its owning civ can all change things like growth rate or production. CityModifiers<T> are contained within the CityModifiers data structure. Determining the modifier for a particular city requires passing its interface into the modifier via the GetValueForCity() method. This separation was made to reduce the number of responsibilities the City class had, as the total number of modifiers is both high and subject to change (especially if the design were to be iterated upon). Not to mention that these modifiers were not core to the functionality of City. I'm not particularly satisfied with that modifier structure, however. It might be better modifiers to be data-driven rather than code-defined, so that hypothetical designers could add and make use of modifiers without changing the codebase. It was left as-is because there were higher priority things to work on.

The larger subsystems of City are given dedicated namespaces and are described in more detail below. City also handles a number of smaller tasks less core to the subsystem: Determining whether a city is connected to its capital, determining its net happiness, figuring out line-of-sight, providing local promotions to newly-constructed units, and handling combat. Some of the things assigned to the City subsystem, particularly how combat is handled, might've belonged to the Unit subsystem, or to another subsystem altogether.

Cities have an ICityConfig backed by a single implementation, CityConfig, which is a ScriptableObject with get-only properties backed by private fields with the [SerializeField] attribute.

### Buildings
Buildings are objects that exist entirely within cities. They're constructed using the city's production process and can provide bonuses to the city, the units produced from it, and the civilization as a whole. They can also provide specialist slots that citizens can work for yield.

From a programmatic standpoint, Buildings are implemented as generic objects and constructed using the Factory pattern. IBuildingFactory defines a somewhat misleading Destroy method, as well, that sends BuildingDestroyed events that other classes can drop their references to them. The actual memory associated with the building, of course, is not deallocated until garbage collection.

The Building class is actually a bit of a stub, acting as little more than a POD wrapping important information from the much larger IBuildingTemplate, plus a collection for WorkerSlots assigned by BuildingFactory. Buildings are particular instances based around their BuildingTemplates, who then describe the behavior that building exhibits. BuildingTemplate is implemented as a ScriptableObject whose interface exposes read-only fields to ensure the template is not changed during runtime.

Programmatically, buildings can technically be moved from city to city via BuildingPossessionCanon, though the mechanics of the game itself don't support this.

Buildings have lots of complex bonuses and placement restrictions, most of which are handled by various Logic classes within the subsystem. These Logic classes connect to many different parts of the codebase to check for things like world-uniqueness (for wonders), map resource requirements, certain types of terrain, technology prerequisites, adjacent rivers, and the like. These are handled through IBuildingRestriction, an interface that has several implementations to check if an IBuildingTemplate is valid on a given city with a given owner. These are used by the BuildingProductionValidityLogic class to decide if it is game-logically appropriate for a building to exist in a particular city.

The notion of a Specialist, a slot from which a citizen can work, are also defined in buildings since only buildings have specialist slots.

### Distribution
Distribution is one of several City subsystems that, while important, perhaps doesn't deserve its own namespace. It was created for organizational purposes very early on in development when it seemed like a more complicated issue and has remained as a legacy decision because it doesn't harm workflow or code cleanliness. Distribution concerns itself with the automatic assignment of citizens to a city's available worker slots. Essentially, a city gains WorkerSlots from the territory it possesses, which can then be worked by the citizens it contains. WorkerDistributionLogic seeks to assign workers to those slots to maximize a particular resource yield without generating too little food and causing starvation, or to maximize the total yield regardless of its type.

### Growth
Another tiny namespace separated out early in the project, Growth handles the consumption of food by a city's citizens and whether that consumption leads to growth or starvation. Every citizen, by default, requires a certain amount of food per turn to survive (an amount configurable in CityConfig). If food yield exceeds food consumption, the city will add the excess to their stockpile. When the stockpile gets high enough, it will be cleared and a new citizen will be born, which can then be put to work. PopulationGrowthLogic handles the calculations for how large the stockpile needs to be for growth, how much of the city's excess food turns into proper growth (modified by happiness and buildings), how much food remains in the stockpile following growth (modified by buildings), and how much food is left in the stockpile after starvation. Modifications to City's properties based on these numbers is handled within City itself, as Logic classes are intended to be pure functions.

### Production
This subsystem handles the creation of units and buildings from within a city. 

Every city has an active production project settable by the player. When PerformProduction() is called, the city makes some amount of progress on that project based on the city's Production yield and its various Production modifiers. When the project's progress is greater than or equal to its cost, the project finishes, its Execute() method is called, and the City's ActiveProject is cleared.

There are two types of production projects: Units and Buildings. They share an IProductionProject interface and, somewhat unexpectedly, share the same implementation, ProductionProject. The processes are fairly similar and the ProductionProject class fairly straightforward, but it seems like a bad architectural decision overall. Future versions would likely want a UnitProductionProject and a BuildingProductionProject.

While it's fairly straightforward to calculate Production yield, figuring out the actual amount of progress added to a given ProductionProject is complex. The producing city possesses generic production modifiers itself. But there are also modifiers that apply only to units or buildings of a specific type, or apply to a specific set of buildings. Defining these modifiers in full and making them configurable without modifying code presented a vexing problem, and the current solution is haphazard. Buildings and Social Policies have a Unity-serializable ProductionModifier member that itself contains a list of Unity-serializable ProductionConditions. To determine whether a modifier applies, its conditions are checked on a given project for a given city. A JoinedTogetherBy field determines whether all the conditions must be true or only one of them must be met. The UI for this is process is, as one might expect, clunky, especially since it lacks a custom editor to make things clearer.

Overall, Cities.Production is a candidate for organizational refactoring, since it's brittle in the face of design changes and is sloppily assembled overall.

### Territory
The Territory subsystem handles the acquisition of additional land, both where the next expansion candidate is, how much culture is required to seize it, and which cities control which cells.

When a city is created, it claims, for itself and its controlling civ, the HexCell on which it was placed and the 6 HexCells adjacent to that cell. During play, a city can flag as a target any unowned cell within a certain distance of itself and adjacent to a HexCell it already owns. If that city generates enough Culture in its stockpile, it will spend that stockpile to seize its target, adding it to its own territory and that of its controlling civ. This then gives said city access to the WorkerSlot on that tile, and the civ access to any resources on it.

### Yield Generation
The somewhat unintuitively named YieldGeneration subsystem handles the produce of citizens working in cities: Food, Production, Gold, Culture, Science, and various Great Person points. It is named Yield rather than something like Resources because the game already has the notion of Strategic, Luxury, and Bonus Resources. "Resources" is also a special folder name in Unity which tells the editor to add to the build every file within every Resources folder. So after several iterations I settled on Yield.

Yield is produced when citizens occupy a City's WorkerSlots. Every WorkerSlot has a particular yield associated with it that is produced whenever it is occupied by some citizen and its parent city's PerformIncome() method is called.

Yield generation is complicated by two things: modifiers to a city's yield (of which there are many) and the special case of the city center. Modifiers are collected from buildings within the city itself and buildings in other cities. It's also modified by happiness and whether the civ is currently in a golden age.

City centers suppress the WorkerSlot of the HexCell beneath them and instead generate income on their own. The base value is configured at design time. During runtime, it's modified by city and civilization yield modifiers, by whether the city is garrisoned, and also by the population of the city (every person provides a configurable amount of science per turn by default).

## Civilizations
Civilizations are, as the name might suggest, another large and important subsystem in the game. The namespace isn't subdivided and consists largely of classes that implement specific gameplay features that don't have any particular relation to each-other besides happening at a civilization-wide scale.

Civilizations have gold and culture stockpiles, as well as a queue of technologies they're trying to discover. They own cities and units, whose ownership can be changed, and are based on a template that contains their name, color, and city names, as well as a flag to indicate whether it's the barbarian civ (which needs to be handled separately in certain cases). Civilizations have happiness, global promotions, free buildings it adds to its new cities, Great People points, territory, and yield, all of which are set or calculated through a number of Canon and Logic classes. They also possess social policies and technologies, which have dedicated subsystems. Finally, they have Strategic and Luxury resources, which can be used to maintain special units and buildings, or can be traded away to other civs (handled by the Diplomacy subsystem).

For how important and complex they are the core interface/class pair of this Subsystem, ICivilization/Civilization, is actually fairly simple. It's constructed via the Factory pattern, keeps track of a few simple fields on itself, and then largely uses the Template Method design pattern to delegate calculations to other classes. Similar to ICity, ICivilization has several methods meant to be called once per turn, a task delegated to other subsystems.

Like the Cities subsystem, Civilizations uses a CivModifier<T> class to aid in the calculation of important civ-specific game modifiers, like improvement build speed and golden age length. It does not handle civ-wide modifiers that affect only cities, like production bonuses.

Civilizations also contains some canon classes to handle possession of Units and Cities. Territory is calculated via a Logic class, since a Civ's territory is determined by the territory of its cities.

There's also the somewhat ambiguously named "Resource" classes: Things like ResourceExtractionLogic and ResourceLockingCanon. These refer to MapResources (Luxury, strategic, and bonus resources in Civ 5's parlance). Every civilization has some amount of resources available to it domestically based on what MapResources are in its territory and currently being gathered by an appropriate improvement. Luxury resources provide a happiness bonus to the civ if they have at least one free copy of that resource in their possession. Strategic resources allow one to support special types of units (iron for swordsmen, horses for cavalry, etc). Strategic resources become locked when one of these types of units exists, and are freed when these units are destroyed. Civs can also trade luxury and strategic resources between each-other, which reduces the available stockpile of the exporter and increases that of the importer.

The logic for resource transfer, then, is somewhat fiddly. The Civilizations subsystem keeps track of domestic resource production (ResourceExtractionLogic), which resources are being demanded by units and buildings (ResourceLockingCanon), how many resources are available for consumption or trade (FreeResourcesLogic), and resources transfers between civs (ResourceTransferCanon).

For game design reasons, it's possible for a civ to have more resources locked than it gains from domestic production and imports (it's possible to lose production facilities, or to capture units that lack valid support). Thus ResourceLockingCanon doesn't check to see if there are copies of a particular resource to lock before locking them. It's up to consumers to check FreeResourcesLogic to determine if their actions are valid before proceeding.

ResourceTransferCanon has a fair bit of complexity. It keeps an internal list of all resource transfers for all civs, using those to calculate the number of copies of each resource each civ is importing/exporting. It creates resource transfers through the ExportCopiesOfResource(). It can also sanity-check existing resource transfers on a specific resource using the SynchronizeResourceForCiv() method. Since a civ can't export resources it doesn't have, SynchronizeResourceForCiv() checks whether the current civ has a trade deficit and then cancels deals until that trade deficit is gone or until no resources remain. A trad deficit means the civ's locked copies plus their exported copies exceed their domestic production. For reasons of game and architecture simplicity, a civ is not permitted to export copies of a resource it is importing.

The remainder of the classes in the subsystem handle specific game-mechanical elements that were deemed to fit best in Civilizations. Free buildings and units (free in different ways from free resources, unfortunate though their similar names may be), capital city logic, civ discovery, defeat, happiness, civ-civ connections, and the like are covered here, as are golden ages.

## Core
The Core subsystem is perhaps poorly-named. During development it was meant to be analogous to a Main() method: The place from which execution of the simulation began, and where its most central architecture was located. Fundamental to Core is the exchange of turns and rounds, particularly whose turn it is currently. It also contains some game-wide configuration and a handful of utilities.

The core of Core is the GameCore class and its IGameCore interface. This is where turn and round exchange occurs. It calls into a decoupled list of IRoundExecuters to help it perform all of the per-round tasks that units, cities, and civilizations need to take, and in their correct order. It reveals a BeginRound() and EndRound() method in addition to an EndTurn() method, but it's not clear that BeginRound() or EndRound() should ever be used. Closer analysis is most likely required to determine what form GameCore should take.

The various IRoundExecuter implementations perform subsystem-specific beginning- and end-of-round actions. They define the canonical order in which Perform[X]() methods are called. The order of IRoundExecuters is considered important and is defined in CoreInstaller, where the various implementations are instantiated and bound.

There's a (perhaps misplaced) interface called IPlayModeSensitiveElement which a number of classes outside of Core make use of. This exists to serve the needs of map serialization and deserialization, which is discussed in detail in the Map Management section.

There are also a pair of classes in Core which likely belong in other subsystems, but whose ideal placement is uncertain.

One, AppQuitRuntimeClearer, exists as a way of reducing error message spam when stopping execution of the game in Unity's editor. The precise areas in which those messages occurred is unclear, but it relates to the complex web of relationships that exist between important MonoBehaviour subclasses like City and Unit. To properly destroy an object it needs to be meticulously cleared of all its relationships to other objects. If those other objects are destroyed before the relationship can be cleared, it generates a superfluous error message.

The other, ChunkCullingBrain, might belong in MapRendering, but it's possible there are technical reasons for its placement in Core. Regardless, ChunkCullingBrain exists to disable MapChunks which are outside of the bounds of the camera in order to save memory and improve performance. Every frame it makes a relatively simple check for collision between the frustum of the camera and each MapChunk in the grid, telling it to render or not render depending on whether it overlaps or not. Given the performance issues of the game on my system, more work than this needs to be done to improve efficiency.

## Diplomacy
The Diplomacy subsystem handles the process by which civilizations exchange resources, gold, and cities with each-other, and also by which they declare war and sue for peace. Any civ can offer exchanges with any other civ they've discovered, and multiple tradable objects can be offered or requested in a single proposal. Of all the gameplay-mechanical systems it's been tested for correctness the least, though the salient classes are unit tested.

The heart of the Diplomacy subsystem is the DiplomaticProposal class. It represents a collection of offers and demands made from one civ to another, and is intended to be constructed by a player (or an AI, if one existed) in a more or less arbitrary fashion. Each of these offers are represented by the IDiplomaticExchange interface. This interface has a partial implementation (DiplomaticExchangeBase) that handle behaviors common across all types of exchanges, and a set of fully-concrete subclasses (CityDiplomaticExchange, GoldDiplomaticExchange, etc) that know how to execute the exchange itself.

A DiplomaticProposal checks to make sure that all of its IDiplomaticExchanges make sense: That they can all be performed, and that none of them overlap with each-other (you can't both give and receive gold, for instance). Exchanges can be added and removed, and the whole proposal can also be executed. Proposals also distinguish between offers, demands, and bilateral exchanges. The codebase doesn't distinguish between these types of exchanges in any other way, however. The distinction exists mostly to assist the UI and is handled there.

When an IDiplomaticExchange is executed, it might return an IOngoingDiplomaticExchange if the exchange involves something provided over multiple turns. DiplomaticProposal returns a new OngoingDeal with all the IOngoingDiplomaticExchanges returned by its various IDiplomaticExchanges.

IDiplomaticProposals are supposed to be created by the UI (or possibly AI in future versions) and then sent to a class called DiplomacyCore to be managed. DiplomacyCore allows civs to send proposals to each-other, can accept and reject proposals, and keeps track of all OngoingDeals. It permits the cancellation of ongoing deals or the manual addition of them. It contains a method called UpdateOngoingDeals(), which in the current construction is called at the end of every round. This decrements the turns remaining for all ongoing deals, removing them if their turns remaining hits zero.

Diplomacy also contains IWarCanon and WarCanon, which keep track of which handles martial conflict between civs. Civs can declare war and establish peace with this canon, and can check to see whether they're at war with a particular civ. It also contains a special case for barbarians, who are permanently at war with all over civs. Peace is intended to be established through the EstablishPeaceDiplomaticExchange.

## Hex Map
The HexMap subsystem handles the hexagonal grid of cells that comprises the area of play. It keeps a HexGrid with various query operations, handles pathfinding, and keeps track of gameplay elements core to the map itself, like rivers and terrain types. HexMap is the only subsystem whose code predates the beginning of the project: It was brought in from an older hex-based project I'd worked on, which was based on an implementation from Red Blob Games.

HexMap's two most important classes are IHexCell/HexCell and IHexGrid/HexGrid, whose names are fairly self-explanatory. HexGrid can be configured with X and Z cell counts, can create and clear the grid, and reveals collections of both the IHexCells in the game and the IMapChunks, which are collections of nearby cells grouped together for rendering purposes. HexGrid also keeps track of an IHexMesh for the river surface, river banks, river "ducking", and farms, all of which are explained in detail in the MapRendering section. HexGrid's rounded out with a Build() and Clear() method and a set of query operations, both to perform hex math (distance, getting neighbors, etc) and also perform certain terrain intersection operations.

HexGrid as a class most likely violates the principle of Single Responsibility. The HexMap subsystem in general is in several places tightly tied to MapRendering. Over development HexGrid has gone through many different iterations as the needs of the project and its architecture have changed. Those needs have largely informed the sub-optimal organization decisions within HexGrid, including the choice to make it a MonoBehaviour. Despite its difficulty, I have no doubt that HexGrid could be designed in such a way as to decouple it from the process of map rendering; such a change was simply not a high priority, given that HexGrid was functional and comprehensible during development.

HexCell is largely a POD, though some of its properties fire events when they're changed. Most of IHexCell's declared properties pertain to the game's mechanical structure, though there are some properties like AbsolutePosition that exist for the benefit of MapRendering, and OverlayAnchorPoint which exists for the sake of the UI. A refactor to more carefully separate out the non-simulation aspects of IHexCell/HexCell seems valuable, though it wasn't considered a priority during development.

HexMap contains a sizable number of events in the HexCellSignals class, including a set of pointer events that are fired by the CellEvenEmitter class currently (somewhat mysteriously) in the MapRendering namespace.

HexMap handles the yield of cells through things like CellInherentYieldLogic and CellYieldLogic (the former checks only the cell itself, the latter includes nodes, improvements, buildings, technologies, and golden ages). It checks for fresh water through the IFreshWaterLogic interface and its standard implementation. IHexPathfinder handles pathfinding more generally, a task pulled off of HexGrid because 1) it wasn't fundamental to the existence of the grid and 2) HexGrid was already very large and creating HexPathfinder made things easier to manage.

A lot of effort is made to make sure that cell terrains, shapes, vegetations, and features; as well as the presence of rivers; follow game-design rules not strictly necessary for technical correctness. RiverCornerValidityLogic and RiverCanon make sure rivers flow in the same direction. CellModificationLogic involves a lot of if/then logic to make sure certain nonsensical combinations cannot form (like a hilly flood plain or a forested ocean).

## Improvements
The Improvements subsystem handles a special type of object that can be constructed in-game on HexCells called, intuitively, ah Improvement. Improvements are usually built by units called Workers. They take a certain amount of time to construct, and when finished they provide bonuses to the civilization whose territory they're in. Most provide yield bonuses to the cells they're on. Some exploit strategic and luxury resources, giving the owning civilization access to one or more copies of them. Improvements can also increase movement speed of units on them, or provide defensive bonuses to units within them. When first instantiated, an Improvement doesn't provide its bonuses. Instead, it needs to be worked on for some number of turns, at which point it's said to be constructed (not in the programmatic sense). It can also be pillaged, which deconstructs but does not destroy it.

Improvements are based around the IImprovement interface and its standard implementation, Improvement. Improvements are MonoBehaviours instantiated via the Factory pattern, built as an instance of some IImprovementTemplate. Improvements are assigned a location via ImprovementLocationCanon. An Improvement largely acts as a POD with two methods that modify its state: Construct and Pillage. These activate/deactivate ah Improvement's ability to generate its bonus, though that's handled by other classes.

From a game design standpoint, Improvements have a lot of placement restrictions (mines can only go on hills, farms near fresh water, etc) that are handled by ImprovementValidityLogic. It handles other special cases, like enabling the construction of mines outside of hills when there's a resource there that can be mined.

The total yield of an improvement is calculated through the ImprovementYieldLogic class, which has a handful of related methods for estimating yield from templates, technologies, and modifiers. The methods that accept IImprovementTemplates as arguments are used by MapGeneration to estimate the yield of generated continents to know if it should make modifications to them.

A stub class called ImprovementWorkLogic is present to calculate how much progress a particular unit can make working on a particular improvement. It exists for reasons of extensibility, in case progress became a more complicated affair later in development.

Finally, there are a pair of classes suffixed "Executer": ImprovementConstructionExecuter and ImprovementDamageExecuter. The first exists to handle the surprisingly finicky way in which units construct improvements. When you first order a unit to construct an improvement, it immediately spends all of its movement points and makes some amount of progress on the improvement. In subsequent turns, the unit will continue to work on the project, but it won't spend its movement until the end of the round, so that you can move the unit in case of danger. In either case, if the improvement has enough work invested to complete it, the improvement is constructed.

ImprovementDamageExecuter exists to handle a very special case: The Citadel building created by the Great General. This allows improvements to deal damage to nearby enemy units at the end of every round, but makes sure such sources of damage do not stack (only the most powerful effect applies).

## Map Generation
The MapGeneration subsystem handles the procedural generation of new, playable maps. It deals with the logical and game-mechanical aspects of this process rather than the rendering of its visual components, which is handled by MapRendering.

It's hard to tell how well Map Generation performs on a whole because its outcomes are difficult to analyze. Most of the other game mechanics of Civilization 5 have clear, well-defined parameters and sets of behavior: An aqueduct tells you exactly what it does, and a unit moves in a precise and determinable way. Not so with the procedural generation of maps. I was not able to find many specific, testable design goals for how, exactly, Civilization 5 generates its maps, likely because the information is proprietary. Thus I suspect this subsystem produces results that are the most divergent from how the inspiring product handles its design. My goal was to create something organized that produced sane results and did so quickly and efficiently, rather than to copy Civ 5's generation algorithms verbatim.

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