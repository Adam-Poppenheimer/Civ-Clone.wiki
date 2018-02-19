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


# Retrospective

## What went well?


## What could be improved?