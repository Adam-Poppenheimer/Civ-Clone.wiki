# Goals
1. War and peace declarations.
1. Construction of roads.
1. An indication of the health and happiness of a particular city.
1. Better line-of-sight calculations.
1. Serialization and deserialization of maps.
1. Saving and loading, plus an appropriate title screen.
1. A few preset maps one can play on.
1. Victory conditions.
1. Gradual movement of units.
1. The gradual construction of improvements.
1. Icons for various yield types.
1. Icons for each unit type.
1. All the non-unique buildings in the base game up to the Medieval era.
1. All the resources in the base game up to the Medieval era.
1. All the non-unique improvements in the base game up to the Medieval era.
1. All the non-unique units in the base game up to the Medieval era.
1. All the technologies in the base game up to the Medieval era.
1. Better terrain textures.

# Risk and Mitigations
1. There's a good chance that the big chunk of content I'm about to add to the game has mechanical requirements that my current codebase cannot support.
   * The whole point of Agile development is to deal with changing requirements. As I encounter units and whatnot I'm not 
     capable of replicating with my current codebase, I can simply add issues to extend the codebase to meet those 
     requirements. Everything's already designed in a decoupled-enough way to facilitate such changes, so it shouldn't be 
     too difficult. For instance, if I decide I need spearmen to have a combat bonus against cavalry, I can simply add a 
     new UnitSubtype field (probably an enum) or modify the UnitType field, add the notion of combat bonuses or penalties, 
     and update my combat strength calculations to take these things into account. This might make some of my logic 
     classes large and unwieldy, but I've already been considering the Decorator pattern to deal with bloated logic 
     classes. So I've got clear plans to address most imaginable modifications.
1. There are a lot of asset acquisition tasks baked into this sprint that I don't have the artistic ability to satisfy myself. That means I'll need to go find a bunch of very specific assets out in the world. It'll be very difficult to find everything I need without spending any money.
   * While the aesthetics of the game aren't why I'm building it, they are quite important. It might behoove me to spend a 
     bit of money on the project to make it look better. I'd prefer not to, but if there's no clear way of displaying a 
     particular object with free assets then I'll have to. I can't model, texture, or animate myself, after all.
1. I've added a ton of tasks to this sprint. While historically my sprints have been underloaded with important tasks, it's entirely possible that this one is infeasible in a two-week period.
   * This sprint is largely a hodgepodge of unrelated tasks, things I need to address before I can consider the project 
     presentable. Tasks aren't dependent on each-other, so it doesn't really matter if I can't finish everything before 
     the two weeks are up. I'll just shift those items to the next sprint.
1. I've already struggled with the gradual construction of improvements before and had problems with fiddly state synchronization. It's entirely possible I'll fall into that trap again.
   * I'm already going to need a state machine for the animation of workers. It might be prudent, then, to use Unity's 
     animation system to determine if a worker is currently building an improvement. That should simplify the state 
     synchronization issues considerably.
1. While I've got clear ideas for serializing map configurations, I don't have any idea how to deal with variable numbers of players. Particularly, I don't have any clear plan for distributing different numbers of players in a preset map.
   * Map generation (when it comes around) will be driven by the number of players, so this issue doesn't really apply to 
     generated maps. For preset maps, I can always lock the number of civilizations during the creation of the map. That 
     makes things a lot simpler.
1. While I can easily implement conquest, domination, and time victories, I don't have a clear way of adding any other victory condition. That might reduce the game to an exercise in warfare, which will severely hurt the aesthetic of the game.
   * I don't think cultural, diplomatic, or scientific victories are a critical aspect of the game. They'd be nice to 
     have, but I can express the core experience of Civilization 5 without them. It'll be a worse game from a design 
     perspective to be sure, but recreating the entirety of such a massive game was never an option. The whole point is to 
     show that I can build games, and those victory conditions aren't a necessary part of that.

# Review
I've added a lot of infrastructural aspects to the game. I've figured out how to save and load maps effectively, and in the process dealt with a bunch of object destruction issues. The UI of the game is much more formalized, with a title screen and distinct play and map editing modes. And I've reintroduced terrain shapes into the game, both from a mechanical and an aesthetic standpoint. The simulation also contains a full complement of improvements and resources, though there are still only placeholder graphics representing these objects. The existing program still hasn't been built yet, which remains an issue. And there seem to be considerable bugs in the project that need to be worked out. I also don't have a clear asset acquisition strategy.

# Retrospective

## What went well?
1. I managed to get serialization and deserialization working fairly well, and in a way that seems reasonably extensible. Using DataContractSerializer and a bunch of decoupled composer/decomposer classes seems to have put persistence in a good place.
1. The architecture for my UI continues to work fairly well. It was pretty simple to build out a considerable number of screens and UI transitions, and to attach new behavior to state changes. I even managed to decouple my state machine from a lot of the display logic I'm using to switch between game modes and save/load maps. So it looks like UI isn't going to give me as much trouble in the future as it has in the past.
1. I managed to add reasonable first drafts of both hills and mountains to my map triangulation logic. That suggests to me that I understand the code I worked through enough to make considerable modifications to it, which means I've internalized its lessons.
1. My use of the Factory pattern was quite useful for serialization and deserialization. Composing all of the initialization logic and keeping track of all living instances of a class in a single place made it much easier to destroy and rebuild everything.
1. I managed to successfully modify the way roads are defined and displayed to more closely match the way Civilization 5 works, which implies I also understand how that section of the codebase works.

## What could be improved?
1. I severely underestimated the difficulty of finding appropriate models for things, and also the sheer number of models that I'd end up needing. The "content" tasks are thus absurd to consider. In reality, I should've defined a series of mechanics with placeholder tasks and defined individual tasks for the acquisition of various visual aspects (maybe one task per resource/improvement/building etc). I need to break those tasks up into pieces and then focus on the simulation side of things first before going to the difficult and somewhat less important task of finding models.
1. I didn't intelligently recover from the power outage that happened during the second week. I chose to defer the rest of my workday until the weekend and then just didn't do it then. I should consider the use of the "I'll do it later" excuse as harmful and something to be avoided at all costs. Even if my day undergoes a severe disruption, I should do what work I can in the time I've allotted.
1. As expected, I severely over-budgeted this sprint. The combination of "content" tasks, work interruptions, and just too many things overall meant that I ended up with a lot of extra work. Probably I didn't do a good job of reducing tasks into manageable proportions, nor in estimating duration. And I know I didn't check the tasks I'd assigned myself to see how they stacked up. At the very least I should count pomodoros while initializing my sprints. And I should also spend time trying to split tasks into smaller pieces so I can get a better picture of what's going on.
1. I got very, very distracted while working through the terrain shapes issue (#197). I should've ended that task as soon as I'd modified the simulation and gotten some comprehensible appearance going. But I ended up spending a huge amount of time trying to get the mesh to be smooth, after which I jumped off the rails entirely and spent several hours running through a tutorial that didn't matter to the work I was doing. I need to get better at defining a reasonable definition of done so that I don't spend a bunch of time trying to make big tasks (like map appearance) look perfect. Bumpmaps and smoothness were costly distractions.
1. My UI does not scale well, in ways I'd be more aware of if I was frequently building the project. In fact, I think I'm going to build the project before I initiate Sprint 8, just so I can get a sense of other things that are in need of fixing. Regardless of whether I begin the next sprint with a build, I need to enforce weekly builds. That has been illusive so far, and I seem prone to forget that necessity. Maybe I should add that as an event to my weekly schedule?
1. I addressed very few of the goals I established during the sprint. This implies that I took far too large a chunk of tasks to complete, spread across too many unrelated areas. Since Sprint 8 will likely be an extension of Sprint 7, I should narrow the tasks I'm attending to considerably, probably by focusing on the content I'm trying to add to the game's simulation. Diplomacy, victory conditions, maps, and art assets can wait, as can the gradual movement of units.