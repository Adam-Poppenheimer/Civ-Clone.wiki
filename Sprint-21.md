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
1. Map generation is a fairly delicate affair relying on a bunch of configuration variable carefully balanced against each-other. If I give players the ability to manipulate those configuration variables in order to customize their experience, it's very likely to generate poor results.
1. The nature of hills makes farmland tricky to implement. It's entirely possible that my existing triangulation strategies won't be of use getting farmland to appear on hills.
1. It's not entirely clear to me how I'll visually represent cities. Vaguely building-looking blocks might be sufficient from a distance, but it's not clear how I'll assemble those blocks in a visually pleasing way.
1. I've never handled terrain discovery in a game before. That might make it difficult to reason about possible solutions.

# Review

# Retrospective

## What went well?

## What could be improved?