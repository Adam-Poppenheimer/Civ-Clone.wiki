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
1. Wonders are very mechanically complex objects. A lot of them add bonuses that the design cannot currently support. Trying to address all the specific needs of all the wonders could end up making the design incredibly messy.
1. The destruction of civilizations while the game is playing could introduce problems (particularly memory leak) that are hard to detect and diagnose.

# Review

# Retrospective

## What went well?

## What could be improved?