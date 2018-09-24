# Goals
   * The ability to choose the map type you're playing on when starting a new game, plus configuration options for that 
     new game.
   * City name generation.
   * The ability to fortify.
   * The ability to pillage.
   * Unit maintenance.
   * Fog of war that can be suppressed in the map editor.
   * Some sensible way of displaying farms.
   * A visual indication of how big a city is, with higher-population cities having more buildings spread across a larger 
     area.
   * The notion of explored and unexplored cells, with the ability to suppress exploration for the map editor.

# Risks and Mitigation
1. I've had lots of problems with fog of war in the past, with visibility changing in unusual and unpleasant ways. It's possible that my implementation of vision is too buggy and ineffective to extend.
   * My vision and fog-of-war system is based on the Hex Map Guide. I could probably return to that to see what I got 
     wrong. I have some suspicions that my vision system is poorly organized, so I might spend some time correcting its 
     problems before I try to do anything new with it. 
1. Map generation is a fairly delicate affair relying on a bunch of configuration variable carefully balanced against each-other. If I give players the ability to manipulate those configuration variables in order to customize their experience, it's very likely to generate poor results.
   * Probably what I'd need to do is create a set of pre-defined higher-level player options and then back those options 
     up with more specific configuration data. So I might have a "Resources" category with "Low," "Medium," and "High" as 
     options. Each of these would then represent a YieldAndResourcesTemplate configured at design time. The key is not to 
     give the players direct control over the configuration variables, but rather a set number of preconfigured options.
1. The nature of hills makes farmland tricky to implement. It's entirely possible that my existing triangulation strategies won't be of use getting farmland to appear on hills.
   * I don't think I can just swap out a farmland texture, even a very carefully-constructed one, and call it a day. 
     That'll make farm edges look awful, which is not a desirable state of affairs. I might need to re-engineer hills, 
     which will also force me to re-engineer roads. I can address the terracing issue possibly by getting rid of the 
     terraces around hills. Civ 5 doesn't have them, so maybe I shouldn't, either. And maybe I can come up with a 
     triangulation that works to create acceptable-looking hills and is more conducive to farmland solutions. 
     Alternatively I can spend some time searching for better solutions online. There might be helpful advice or useful 
     techniques I can repurpose to my own problem.
1. It's not entirely clear to me how I'll visually represent cities. Vaguely building-looking blocks might be sufficient from a distance, but it's not clear how I'll assemble those blocks in a visually pleasing way.
   * I have some idea of how Civ 5 did cities. Apparently they arranged buildings in the center on a grid, and then 
     arranged buildings on the outskirts radially. I could probably do something like that. I might have to deviate from 
     my feature placement system a bit, or else repurpose it considerably, but that's not much of a loss. Feature 
     placement isn't a very sophisticated part of the codebase and could probably use some improvements anyways.
1. I've never handled terrain discovery in a game before. That might make it difficult to reason about possible solutions.
   * The Hex Map Guide has a section on terrain exploration. I don't know how well I'll be able to apply its lessons to my 
     codebase (especially given how much mine has changed) but it should help. At the least it'll give me some shaders I 
     can make use of.

# Review

# Retrospective

## What went well?

## What could be improved?