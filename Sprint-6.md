# Goals
1. The Map
   * Implement line-of-sight and fog of war.
1. Aesthetics
   * Add terrain textures to the game.
1. Cities
   * Add happiness, which modifies the number of productive workers available.
   * Add health, which modifies the amount of food generated.
1. Resources
   * Add bonus resources that increase the yield of tiles, permit certain improvements, and provide health.
   * Add strategic resources that are required for the production and maintenance of certain units.
   * Add luxury resources that increase the yield of tiles, permit certain improvements, and provide happiness.
1. Improvements
   * Reintroduce gradual construction of improvements.
   * Add the construction of roads.
1. Diplomacy
   * Add resource trading, facilitated by roads.
   * Add the ability to trade cities and gold.
   * Add war and peace declarations.
1. General
   * Formalize the difference between civilizations (the player can only see and control units belonging to them, can only 
     attack units and cities belonging to civilizations they're at war with).
   * Add serialization and deserialization of maps.
   * Divide rounds into turns, where each turn lets a specific player take actions.

# Risks and Mitigations
1. Map serialization will have to change every time I add a new element to the game that needs to be recorded. If I'm not careful, that'll force me to redesign serialization every time I make a small change to the game, which would waste a lot of time.
1. Fully-featured diplomacy will require computer opponents to make decisions about what deals to make and accept. That'll require AI, which is something I'm not ready to develop.
1. I removed timed construction of improvements because my ability execution system was wonky. That hasn't changed, and if I try to build more complexity into that system it could lead to all sorts of problems.
1. I've not worked a lot with texture code before. Adding blended textures, therefore, might prove challenging to understand even with the guide I've been using.
1. Formalizing civilization differences and changing the structure of the turn will require major changes to systems absolutely core to the game. There's a good chance that it'll lead to enormous problems if my architecture has flaws and I'm not careful.
1. If I don't build carefully enough, I'll end up passing half-baked solutions into the next sprint, which'll either eat up development time or continue to propagate and keep causing problems.
1. A lot of the goals I've flagged involve small additions to a lot of subsystems. That might make it difficult to determine what effects something like, say, on-map resources has on the codebase, which could make such things difficult to reason about.
1. Line of sight and fog of war are things I've never implemented. Though I have a useful guide for both concepts, if I don't understand how they work I'll be left with a system I don't understand and cannot change.

# Review


# Retrospective
## What went well?

## What could be improved?