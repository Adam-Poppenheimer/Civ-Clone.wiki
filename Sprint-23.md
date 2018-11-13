# Goals
   * Great People generation.
   * All wonders up to the Medieval era.
   * The ability to spend culture on social policies.
   * All social policies up to the Medieval era.
   * The notion of a city being connected to its owner's capital, which can affect civics.
   * Golden ages.
   * More obvious and formal exchange of turns.
   * The ability to hover over values in the UI (like yield, happiness, etc) and get a breakdown of how they were 
     calculated.

# Risks and Mitigation
1. Social policies require a bunch of unusual modifiers that the game does not currently support, even more so than wonders. Adding all of those unusual modifiers in an ad-hoc fashion could cause code bloat and might make it difficult to extend things in the future.
   * It might be time to build a more rigorous solution for things like city yield and city happiness. Instead of 
     calculating yield by gathering together all of the disparate sources and processing them, I might consider inverting 
     the dependency. I could define a more generic CityYieldLogic class (for instance) that accepts the addition and 
     removal of various modifiers (percentage, base, additions, and whatnot) and then have my buildings, cells, policies, 
     and whatnot subscribe various modifiers to the appropriate cities. That way any element of the game could, without 
     much difficulty, be extended to change city yields without forcing CityYieldLogic itself to change. I could at least 
     look into that.
1. I have no way of implementing either the Patronage or Piety policy trees, since I have neither city states nor religion (and have no plans to add either of these features to the game).
   * Losing those policy trees, while unfortunate, is not the end of the world. I'll probably be developing these policy 
     trees one at a time, so I can start by creating the ones I know I'll include. Patronage and Piety replacements can be 
     stretch goal later in development.
1. None of my calculation classes provide their consumers with information about how the value was calculated. Since I don't want normal calculations to incur the overhead of introspection, I'll have to create parallel methods for all the calculations I want to provide breakdowns for. That could cause unpleasant code duplication that could lead to inconsistencies and all sorts of annoying bugs.
   * I might be able to resolve this by subdividing my logic classes into smaller private methods that my big public 
     calculations call into. Then I can add "Summary" methods that call into the same private methods but provide 
     different sorts of information. I might also be overestimating the importance of performance here. It's entirely 
     possible that eagerly calculating a summary when only a value is needed is fine.


# Review


# Retrospective

## What went well?
1.

## What could be improved?
1.