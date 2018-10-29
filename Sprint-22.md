# Goals
   * The notion of explored and unexplored cells, with the ability to suppress exploration for the map editor.
   * The ability to raze cities when capturing them.
   * The ability to fortify.
   * The ability to pillage.
   * Unit maintenance.
   * The destruction of civilizations that have no cities or settlers left.
   * The concept of world wonders.
   * The concept of national wonders.
   * All wonders up to the Medieval era.

# Risks and Mitigation
1. Adding world and national wonders will require me tinkering around in a very old subsystem. That subsystem might not be well-designed enough to facilitate the sorts of extensions I need.
   * A quick inspection of Cities.Buildings and Cities.Production reveals some perhaps poor design decisions. 
     BuildingProductionValidityLogic in particular has a fairly large method that ought to be split into pieces. Luckily 
     there's only two areas of complexity for wonders: whether they're valid, and what happens when a wonder is completed. 
     The former process is encapsulated entirely within BuildingProductionValidityLogic, so I should be able to implement 
     that without interfering with other parts of the codebase. The latter can be handled partially by production validity 
     and perhaps by continuously checking the validity of a production project every turn. Alternatively I can have events 
     that trigger when a wonder is completed to abort projects with the same building template as it. I'll need to 
     establish the notion of aborting a production project, in that case. If there ends up being more complexity I can 
     always re-organize specific pieces of the codebase as that reorganization becomes necessary.
1. Wonders are very mechanically complex objects. A lot of them add bonuses that the design cannot currently support. Trying to address all the specific needs of all the wonders could end up making the design incredibly messy.
   * There are a lot of wonders that I simply can't implement. Borobudur, for instance, can't exist because I don't have 
     religion in the game (and probably never will). The Hagia Sophia won't do much because I don't have great people. I 
     can't really complete world wonders task at the moment. What I can do is address each wonder and its mechanical needs 
     as its own issue. The specific implementation of wonders isn't particularly important to the wonder system itself (or 
     the wonder extension to buildings). It might be sensible to set wonder implementation as a low-priority task, since 
     it's likely to create ballooning complexity. The national wonders seem simpler, as well. It might be wise to work on 
     those first.
1. The destruction of civilizations while the game is playing could introduce problems (particularly memory leak) that are hard to detect and diagnose.
   * I've been creating and destroying civilizations for quite a while now whenever I enter and exit play mode. It's caused issues that I've mostly addressed. I don't know if it's leading to memory leak, but memory leak isn't a priority right now. I highly doubt this'll become much of a worry.

# Review

# Retrospective

## What went well?

## What could be improved?